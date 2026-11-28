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
- [ ] Database verification gate before 4.7 (see below).
- [ ] 4.7 Categorical alerts UI.
- [ ] 4.8 Automated testing.
- [ ] 4.9 Functional website testing.
- [ ] 4.10 Final review and integration.
- [ ] Stage 5 Dashboard improvements.
- [ ] Stage 6 Alert improvements.
- [ ] Stage 7 Device reliability.
- [ ] Stage 8 Software testing.
- [ ] Stage 9 Deployment.
- [ ] Stage 10 Hardware integration.

## Verified checkpoint
Dashboard commit 39159fe: user-reported 65 backend tests, 4 frontend tests, successful Vite build. Integrated into blob-development. Three of ten stages complete; six of ten Stage 4 implementation steps complete. Existing ten readings were retained at Stage 3; live count independently verified as ten on 2026-11-29 (individual contents not checked). Remote branch cleanup verified: only main and blob-development remain. Hardware polarity, calibration, wiring, firmware and telemetry deferred.

## Database gate (live verification in progress)
| ID | Task | Acceptance criteria |
| --- | --- | --- |
| DB-01 | Reading persistence | normal/low/unknown stored and retrieved; legacy missing maps to unknown |
| DB-02 | Alert lifecycle | first low creates, repeat updates, unknown preserves, normal resolves, later low opens new episode |
| DB-03 | Concurrency and transactions | simultaneous submissions deduplicate; failed transaction rolls back reading/state/alert |
| DB-04 | Simulation worker | actual worker persists sequence and drives alerts through shared ingestion |
| DB-05 | Indexes and isolation | verify actual unique indexes and partial filter; real and simulation/session/owner separation; cleanup scoped |

Schema additions: Reading.waterLevel; Alert.observedState, categorical parameter/direction/reason; AlertEvaluationState.parameter supports waterLevel; SimulationSession.waterLevelMode. No migration currently identified; existing compound indexes cover categorical scope in code, but live index definitions and transaction support must be inspected. Use a separate test database for writes, never the existing dataset. Do not share connection strings. Record actual evidence and any required migration/backup before closing each item.

## Database evidence — 2026-11-29
Atlas Cluster0 / test: all seven collections present; counts readings 10, alerts 3, evaluation states 10, simulation sessions 2, devices 1, users 1, water bodies 1. Direct index retrieval confirmed all eight alerts keys and both evaluation state keys match models. User screenshots confirm unique/partial properties; exact partial filter is not returned by the connector. No changes to existing database. Concurrency and rollback test script committed as 93d66e6; execution and results pending because connector cannot execute application Node.js code or transactions. DB-03 is not closed. DB-01/02/04/05 remain pending except inventory/index keys. Test databases should be cleaned only after evidence review and exact-name approval.

## Next actions
1. Branch cleanup complete; direct MongoDB Atlas connection verified.
2. Run the committed concurrency check locally from server: node scripts/checkDatabaseConcurrency.js. Uses existing local MONGODB_URI, reads exact index metadata from application database test, writes only to a random hydrogen_it_<hex> database, and retains evidence. Do not change .env.
3. Complete DB-01–05 before proceeding to 4.7, or explicitly record any blocker and agreed deferral.
4. Browser rendering and end-to-end website testing remain pending.

Concurrency execution attempts: first blocked by malformed regex (fixed in 313b23c), second blocked by Atlas database name length (prefix shortened to hydrogen_it_). Neither reached test writes; live results pending.
