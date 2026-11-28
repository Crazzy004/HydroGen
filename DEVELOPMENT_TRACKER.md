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
Dashboard commit 39159fe: user-reported 65 backend tests, 4 frontend tests, successful Vite build. Integrated into blob-development. Three of ten stages complete; six of ten Stage 4 implementation steps complete. Existing ten TDS records were retained at Stage 3; current live count not verified. Hardware polarity, calibration, wiring, firmware and telemetry deferred.

## Database gate (all pending live verification)
| ID | Task | Acceptance criteria |
| --- | --- | --- |
| DB-01 | Reading persistence | normal/low/unknown stored and retrieved; legacy missing maps to unknown |
| DB-02 | Alert lifecycle | first low creates, repeat updates, unknown preserves, normal resolves, later low opens new episode |
| DB-03 | Concurrency and transactions | simultaneous submissions deduplicate; failed transaction rolls back reading/state/alert |
| DB-04 | Simulation worker | actual worker persists sequence and drives alerts through shared ingestion |
| DB-05 | Indexes and isolation | verify actual unique indexes and partial filter; real and simulation/session/owner separation; cleanup scoped |

Schema additions: Reading.waterLevel; Alert.observedState, categorical parameter/direction/reason; AlertEvaluationState.parameter supports waterLevel; SimulationSession.waterLevelMode. No migration currently identified; existing compound indexes cover categorical scope in code, but live index definitions and transaction support must be inspected. Use a separate test database for writes, never the existing dataset. Do not share connection strings. Record actual evidence and any required migration/backup before closing each item.

## Next actions
1. Clean up integrated feature branch references after ancestry checks (local and remote as appropriate).
2. Inspect database configuration and indexes read-only, then prepare isolated integration tests.
3. Complete DB-01–05 before proceeding to 4.7, or explicitly record any blocker and agreed deferral.
4. Browser rendering and end-to-end website testing remain pending.
