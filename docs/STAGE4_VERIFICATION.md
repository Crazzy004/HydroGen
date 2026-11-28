# Stage 4 final verification

Status: prepared; local execution and final merge pending. Run from the tested feature branch. Do not use the ordinary backend or existing application database for synthetic browser tests. Never paste secrets, .env contents, Google profile details, JWTs or device keys into reports.

## A. Automated checks (PowerShell)

From the repository root, stop any running HydroGen servers, then:

~~~powershell
git fetch origin
git switch blob-development
git pull --ff-only origin blob-development
git switch --track origin/feature/stage4-completion
git status --short
git log -1 --oneline
cd server
node --check scripts/checkSimulationWorker.js
node --check scripts/stage4BrowserTest.js
npm test
node scripts/checkSimulationWorker.js
cd ../client
node --test
npm run lint
npm run build
~~~

If the feature branch already exists locally, use git switch feature/stage4-completion then git pull --ff-only origin feature/stage4-completion instead. Do not stage the two untracked report files. If any test fails, report it before starting browser tests. Expected: 71 server tests and 21 client tests (92 total); 7 live worker checks. Previous 6 concurrency checks passed on unchanged ingestion code. Lint output may expose existing baseline issues; report all findings. Record the generated isolated worker database name; leave it for independent review and exact-name cleanup approval.

## B. Isolated authenticated website setup

Use separate PowerShell terminals, starting from repository root. Stop any normal backend/client before beginning. No .env edit is required.

Terminal 1:

~~~powershell
cd server
node scripts/stage4BrowserTest.js start
~~~

Record the printed ISOLATED BROWSER DATABASE name, then verify both MongoDB connected and HydroGen server running on port 5000. If either fails, stop and report; do not run the ordinary server. The launcher prechecks port 5000, creates a randomly named database with a test marker, switches only this process's MongoDB URI and uses a fresh JWT secret. The test uses the existing Google OAuth configuration and writes your login profile into the temporary database only.

Terminal 2:

~~~powershell
cd client
$env:VITE_API_URL = 'http://localhost:5000/api'
npm run dev -- --host localhost --port 5173 --strictPort
~~~

Open a private browser window. Before login, directly visiting http://localhost:5000/api/alerts should return 401. Then open http://localhost:5173 and sign in normally with Google. Confirm that My Water Bodies shows no registered water bodies. If existing ponds appear, STOP: do not seed or submit data. Keep this private browser window for test work only.

Terminal 3, after successful login:

~~~powershell
cd server
node scripts/stage4BrowserTest.js seed <EXACT_ISOLATED_BROWSER_DATABASE_NAME>
~~~

Replace the placeholder with the name printed in Terminal 1 (without angle brackets). Run once only. It refuses databases without the marker and nonempty water body sets. It seeds Stage 4 Test Pond (numeric limits: temp 20–30 °C, pH 6–8, TDS 200–500 ppm), Stage 4 Empty Pond, one legacy reading, a unique synthetic device and 21 resolved history-only water alerts. The synthetic device key is displayed once: keep it local, never share it. Refresh browser after seeding.

## C. Website checklist

Run in order, record PASS/FAIL and evidence. All activity must use the isolated server. Simulation sessions are independent; normal in another simulation session does not resolve a low alert from an earlier session.

| ID | Steps | Expected |
|---|---|---|
| FT-01 | Dashboard, Test Pond, Device readings, last 7 days | Legacy Water Level Unknown; numeric readings 24 °C, pH 7, 350 ppm; categorical history has one Unknown sample |
| FT-02 | Select Empty Pond | No stored reading and no fabricated Normal |
| FT-03 | Alerts, Device readings, Water Level, Resolved, Test Pond | 21 matching alerts, 20 on page 1, 1 on page 2; Next/Previous work, correct range and page count |
| FT-04 | From page 2 change status to Active; then select Empty Pond | Page resets, no matching alerts, no stale rows |
| FT-05 | On Test Pond, run numerical Normal + water Normal, 3 samples, 3000 ms; select Simulation | Latest Normal, categorical chart shows normal samples, no water alert in that session |
| FT-06 | Run numerical Normal + water Low, 3 samples, 3000 ms | Latest Low; exactly one active water alert in the session; no numeric range or unit on water alert |
| FT-07 | Run numerical Normal + water Unknown, 3 samples, 3000 ms | Latest Unknown; no new water alert for that session; previous Low session alert remains active |
| FT-08 | Run numerical Normal + water Intermittent, 4 samples, 5000 ms | Low/Unknown/Low/Normal discrete samples, one resolved alert for this session, correct recovery reason |
| FT-09 | Run numerical Normal + water Recovery, 4 samples, 3000 ms | Low/Low/Normal/Normal; one resolved alert for this session |
| FT-10 | Run numerical Above configured maximum + water Normal, 2 samples, 3000 ms | Temperature, pH and TDS alert cards preserve numeric values, units, ranges and above-max directions; no water alert in this session |
| FT-11 | Run Invalid pH + water Low, 2 samples, 3000 ms | Completed session with 0/2 accepted; no readings or alerts for the session |
| FT-12 | Alerts filters: source Simulation, Water Level, active/resolved, Test Pond | Correct rows and session references; resolved water alerts show last confirmed Low and recovery reason |
| FT-13 | Switch source Device readings | Simulation alerts absent; original 21 seeded historical alerts visible until device test adds episodes |
| FT-14 | Delete only intermittent simulation through UI | Its generated samples/alerts disappear, other sessions and device history remain |
| FT-15 | Use the real-device HTTP test below | Low/unknown/normal lifecycle, new episode, correct actual source |
| FT-16 | Switch between Test Pond and Empty Pond while viewing simulations | No sessions from previous selection are shown; correct device and dashboard context |
| FT-17 | Dashboard date range Last 24 hours / 7 days; hover chart points | Discrete Normal/Low/Unknown labels, timestamps, source/session tooltip; no inferred depth or connecting line |
| FT-18 | Alerts page, switch browser network offline in DevTools, Refresh alerts, restore network and Refresh alerts again | Clear loading/error state, no stale alerts on error, data restored after refresh |
| FT-19 | Use browser responsive mode (e.g. 390px wide); navigate Dashboard and Alerts | Filters, cards, chart labels and pagination usable; no significant horizontal overflow |
| FT-20 | Inspect browser console; log out and open Alerts directly | No relevant app errors; unauthenticated access redirected or rejected |

For simulations: use the Dashboard Simulation mode form, keep the specified numeric scenario and choose the water mode separately. Numeric limits are seeded so no seeds need entering. Wait for the session to show completed before running the next unless intentionally observing live behaviour. To see Alerts after starting a session, navigate to Alerts, select Simulation and use Refresh alerts. Dashboard history combines sessions by source; identify the session using tooltip or alert session ID.

### FT-15 real-device HTTP telemetry test

Run in Terminal 3 while isolated server is active. The unique test device ID and key were printed by the seed script. These are disposable, not the existing physical device credentials.

~~~powershell
$deviceId = Read-Host "Synthetic device ID"
$deviceKey = Read-Host "Synthetic device key"
$headers = @{'x-device-id'=$deviceId; 'x-device-key'=$deviceKey}
function Send-TestLevel($level) {
  $payload = @{temperature=24; pH=7; tds=350; waterLevel=$level} | ConvertTo-Json
  Invoke-RestMethod -Uri 'http://localhost:5000/api/device/telemetry' -Method Post -Headers $headers -ContentType 'application/json' -Body $payload
}
Send-TestLevel low
Send-TestLevel low
Send-TestLevel unknown
~~~

After these three requests, refresh Dashboard with Device readings and Alerts with Device readings, Water Level, Active. Latest Unknown; exactly one active low-water alert, last confirmed Low. Unknown must not resolve it. Then:

~~~powershell
Send-TestLevel normal
~~~

Refresh Alerts; the new episode is resolved with water level returned to normal; no active real water alert. Then:

~~~powershell
Send-TestLevel low
Remove-Variable deviceKey,headers
~~~

Refresh; one new active alert and one newly resolved episode alongside seeded history. HTTP calls should return success and correct categorical states. Never paste the key or full authorization headers in chat.

## D. Report and cleanup

Stop test backend and frontend with Ctrl+C, close private browser, and remove the temporary VITE_API_URL override in its terminal if appropriate. Do not run any drop/delete command on the original application database. Report exact branch/commit, server/client results, lint/build output, worker probe result, FT-01–20 PASS/FAIL list, both isolated database names, relevant screenshots with credentials/profile hidden. The assistant independently verifies retained synthetic data and obtains exact-name deletion approval. Restore ordinary backend with npm run dev in server only after finishing tests, and ordinary client with npm run dev in client; .env was never edited. Do not merge until the tested head is verified.

## E. Closure gates

4.7 implementation complete pending verification; 4.8 automated checks pending local execution; 4.9 functional tests pending; 4.10 final review prepared, integration and cleanup pending. No hardware wiring/polarity/calibration or production deployment included. Higher-volume stress testing remains Stage 8. 
