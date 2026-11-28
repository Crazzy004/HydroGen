# HydroGen development tracker

Updated: 2026-11-29. Repository: Crazzy004/HydroGen.

## Workflow
Keep main and blob-development. Use temporary branches for risky changes; verify exact tested commits, fast-forward without force, then remove merged branches only after checking they have no unique commits. Never commit credentials or temporary reports. Update this tracker at each checkpoint. Before database-dependent work, identify schema/index changes, migration needs, test environment and backup requirements. Never modify production data for testing.

## Roadmap
- [x] Stages 1–3 (Stage 3: TDS integration and legacy cleanup).
- [x] 4.1 Float switch representation: normal, low, unknown.
- [x] 4.2 Reading schema.
- [x] 4.3 Telemetry ingestion and retrieval.
- [x] 4.4 Low-water alerts.
- [x] 4.5 Simulation.
- [x] 4.6 Dashboard (automated checks passed; browser verification pending).
- [x] Database verification gate before 4.7 (DB-01–05 passed; both isolated test databases disposed after approval).
- [ ] 4.7 Categorical alerts UI — implemented on feature/stage4-completion; integrated verification pending.
- [ ] 4.8 Automated testing — 25 standalone tests passed independently; full local suite, build and live worker regression pending.
- [ ] 4.9 Functional website testing — isolated launcher, fixtures and FT-01–20 checklist prepared; user execution pending.
- [ ] 4.10 Final review and integration — source review completed; tested commit integration and cleanup pending.
- [ ] Stage 5 Dashboard improvements.
- [ ] Stage 6 Alert improvements.
- [ ] Stage 7 Device reliability.
- [ ] Stage 8 Software testing.
- [ ] Stage 9 Deployment.
- [ ] Stage 10 Hardware integration.

## Verified checkpoint
Dashboard commit 39159fe: user-reported 65 backend tests, 4 frontend tests, successful Vite build. Integrated into blob-development. Three of ten stages complete; six of ten Stage 4 implementation steps complete. Existing ten readings were retained at Stage 3; live count independently verified as ten on 2026-11-29 (individual contents not checked). Remote branch cleanup verified: only main and blob-development remain. Hardware polarity, calibration, wiring, firmware and telemetry deferred.

## Database gate (completed at baseline; worker regression recheck pending for Stage 4 candidate)
| ID | Task | Acceptance criteria |
| --- | --- | --- |
| DB-01 | Reading persistence — passed | Actual ingestion, live retrieval controller, all three categorical states and missing/invalid legacy normalization verified |
| DB-02 | Alert lifecycle — passed | First low creates, repeat updates, unknown preserves, normal resolves, later low opens new episode; verified through actual ingestion |
| DB-03 | Concurrency and transactions — passed | Six simultaneous low submissions stored six readings, one active alert and four states; forced failure rolled back all writes; subsequent submission succeeded |
| DB-04 | Simulation worker — passed | Actual intermittent, low and recovery workers persisted expected sequences, completed sample counts and drove alert lifecycle |
| DB-05 | Indexes and isolation — passed | Actual unique indexes, exact partial filter, real/simulation/session/owner isolation and application-scoped simulation deletion verified |

Schema additions: Reading.waterLevel; Alert.observedState, categorical parameter/direction/reason; AlertEvaluationState.parameter supports waterLevel; SimulationSession.waterLevelMode. No migration currently identified; existing compound indexes cover categorical scope in code, but live critical index definitions and transaction support verified by concurrency check. Use a separate test database for writes, never the existing dataset. Do not share connection strings. Record actual evidence and any required migration/backup before closing each item.

## Database evidence — 2026-11-29
Atlas Cluster0 / test: all seven collections present; counts readings 10, alerts 3, evaluation states 10, simulation sessions 2, devices 1, users 1, water bodies 1. Direct index retrieval confirmed all eight alerts keys and both evaluation state keys match models. User screenshots confirm unique/partial properties; native driver script subsequently verified exact partial filter and unique options. No writes to existing database by the test script. Concurrency and rollback test script (93d66e6, fixes through 8f940ae) executed locally successfully on 2026-11-29 at repository checkpoint b8e5489. All six checks passed. Independent Atlas queries on hydrogen_it_57782bfdf151e3a2 confirmed 11 readings (9 low, 1 normal, 1 unknown), 3 alerts (2 active, 1 resolved with water_level_normal), 8 states (4 per test water body). Per-body counts: 10 and 1 readings; exactly one active alert each; one resolved alert in original scope. Existing test database still has same 28 documents by collection count; individual record contents not compared. DB-02 and DB-03 passed; DB-01 and DB-05 partial; DB-04 pending. Test databases should be cleaned only after evidence review and exact-name approval.

## Next actions
1. Branch cleanup complete; direct MongoDB Atlas connection verified.
2. Concurrency check passed; isolated database hydrogen_it_57782bfdf151e3a2 deleted after explicit exact-name approval, with original test database preserved (all seven collection counts unchanged). Next prepare DB-04 simulation worker and remaining DB-01/05 application retrieval, legacy mapping and source isolation checks.
3. Complete DB-01–05 before proceeding to 4.7, or explicitly record any blocker and agreed deferral.
4. Browser rendering and end-to-end website testing remain pending.

Concurrency execution attempts: first blocked by malformed regex (fixed in 313b23c), second blocked by Atlas database name length (prefix shortened to hydrogen_it_). Neither reached test writes; third attempt passed all six live checks.

Cleanup evidence (2026-11-29): user explicitly approved deletion of only hydrogen_it_57782bfdf151e3a2. Reverified 3 collections and 22 synthetic documents (11 readings, 3 alerts, 8 states), dropped that database, confirmed absence in Atlas database list and verified all 28 original application documents by collection count. No operations modifying test were performed. DB-03 complete; isolated concurrency cleanup complete. DB-04 and remaining DB-01/05 checks still pending.

DB-04 / remaining DB-01 and DB-05 integration probe: server/scripts/checkSimulationWorker.js (e5a71d1). Uses fresh hydrogen_it_<hex> database, real simulation timers, three sessions across two synthetic owners, live reading and alert controller queries, legacy missing/invalid fixtures, and application-scoped deletion of one simulation session. Expected retained evidence: 14 readings, 5 alerts, 16 states, 2 sessions, 2 devices, 2 water bodies. Run locally from server with node --check scripts/checkSimulationWorker.js then node scripts/checkSimulationWorker.js. No writes to application test database; execution pending. Controller calls exercise database queries and ownership but not HTTP authentication middleware or browser rendering. Cleanup only after exact-name approval.

Simulation integration evidence (2026-11-29): local run at 21ed1b2 passed all six checks. Independently queried hydrogen_it_ef5b30276aa9b50c: 14 readings (7 simulation, 6 real, 1 legacy), 5 waterLevel alerts (3 active, 2 resolved with water_level_normal), 16 evaluation states (2 per parameter per source), 2 completed sessions (low 3/3, recovery 4/4, no errors), 2 devices, 2 water bodies; total 41 documents. Intermittent session deleted through application service as asserted by test. Original test collection counts unchanged at 28; no writes directed there. DB-01–05 verification complete. HTTP authentication middleware, browser rendering, higher-volume stress and hardware remain later-stage work. Next: proceed to Step 4.7; hydrogen_it_ef5b30276aa9b50c cleanup completed after exact-name approval; no new branch created for probes. Historical pending statements above describe earlier checkpoints and are superseded by this result.

Simulation database cleanup (2026-11-29): user explicitly approved deletion of only hydrogen_it_ef5b30276aa9b50c. Reverified six collections and 41 synthetic documents, dropped only that database, confirmed its absence in Atlas and verified all seven original test collection counts unchanged (28 documents total). No writes or deletions directed at test; individual original document contents not compared. Both isolated integration databases have now been removed. DB-01–05 verification gate and temporary database cleanup complete; next implementation is 4.7. Later HTTP/browser, higher-volume stress and hardware verification remain outstanding.

## Stage 4 completion candidate — 2026-11-29
Base 1d92b8d, one temporary branch feature/stage4-completion; main and blob-development remain unchanged pending local approval. Implementation: categorical Alerts page (filter, explicit Low/Unknown, float threshold, resolution reason, session ID), pagination and stale-request/error handling; backend safe pagination offset and deterministic sort; categorical dashboard timestamp/domain edge cases and simulation scope remount. Review found actual worker status bugs: expected invalid samples were treated as failures and a final failed sample could overwrite interrupted with completed; fixed using pure simulationOutcome helper. No dependency, schema, index or existing data changes required. Added tests: server 2 pagination + 4 outcome (expected full suite 71); client 15 alert + 2 dashboard (expected full suite 21). Exact GitHub blobs copied and hash-verified in assistant's Node 22 environment: all 21 frontend utility tests and all 4 standalone outcome tests passed; browser launcher syntax check passed. This is not a full app build, server suite or live run. New live worker probe includes invalid-scenario rejection (expected 7 checks, retains same 41 synthetic documents), prior 6 concurrency checks passed on unchanged ingestion code. Full local backend/client suite, lint/build and browser verification pending. Functional setup uses separate random marked database, existing Google OAuth with process-only JWT secret, unique synthetic device, legacy reading and 21 seeded history alerts; no .env edit. See docs/STAGE4_VERIFICATION.md for full procedure. Record local tested head, independently verify both new isolated databases, request exact-name cleanup approvals, then fast-forward only the tested candidate. No Stage 5 work or hardware/deployment changes. Existing baseline DB-01–05 evidence retained above; new worker regression must pass before final closure.

### Stage 4 local automated verification and approved cleanup
Candidate d80d7c4: user reported 71/71 backend and 21/21 frontend tests passed, 7/7 live worker checks passed, production build passed (1.80s), ESLint 0 errors and 1 warning (Dashboard.jsx:242 intentional refreshVersion dependency; defer correction to final review). Atlas independently verified hydrogen_it_68020efdd918abf6: 41 synthetic documents across six collections, two completed sessions, three active and two resolved water alerts. User explicitly approved deletion of only that database; drop succeeded and subsequent collection listing empty. Original test database remains at seven collections and 28 documents, all collection counts unchanged; individual contents not compared. No other database writes performed. Steps 4.7–4.8 verification gate passed; 4.9 browser acceptance and 4.10 final integration pending. Estimated stage 4 progress 80%, overall 38%. This tracker-only update does not change tested application code.

### Stage 4 browser acceptance and final review (2026-11-29)
User reported FT-01–20 passed, including corrective retests FT-12/14 after earlier sessions were removed. FT-11 verified completed, 2 attempted, 0 accepted, no readings or alerts. FT-15 initial 401 traced to mistyped synthetic device ID (stage04 vs stage4), corrected without credential changes. Independent Atlas checks confirmed scoped deletion and final browser counts: 15 readings (9 simulation, 5 real, 1 legacy), 28 alerts (23 real, 5 simulation), 16 evaluation states, 4 sessions, 2 water bodies, 1 device, 1 user, 1 marker; 68 documents total. User approved deletion of only hydrogen_it_8ac77de6bd802476; exact marker and counts verified, drop successful, collection listing empty. Original test database baseline changed before browser testing: two completed simulation sessions (10 above, 20 recovery samples, 01:48–01:50 IST); user considers probable earlier manual activity, exact origin unconfirmed. Original baseline now 55 documents (30 readings, 8 alerts, 12 evaluation states, 2 sessions, 1 device, 1 user, 1 water body), unchanged in count after cleanup; no writes targeted original during review, individual contents not compared. Water chart clustering is consistent with actual 3-second intervals spread across approximately 15 minutes; zoom/session history usability deferred to Stage 5. Application candidate d80d7c4 passed 92 automated, 7 live worker, 20 browser checks; prior 6 concurrency checks on unchanged ingestion code, combined 125 checks. Final lint correction 75349bf moves relative range calculation to each history request, retains refresh event and custom-range guards; local lint/build/tests and focused browser regression required before integration. Stage 4 90%, overall 39%; main and blob-development not merged in this checkpoint. No hardware or deployment verification.
