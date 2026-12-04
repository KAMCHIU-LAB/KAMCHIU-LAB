# Agent Project Execution and Verification

**English** · [简体中文](agent-handoff.md)

Use this workflow to hand a well-defined engineering change to an agent. Keep the task description, execution evidence, and independent review in the same [handoff template](../templates/agent-task.en.md).

1. **Define the change.** Describe current behavior, the expected result, acceptance examples, and relevant contracts. Flag API, data, metric, or release changes that require a decision from the owner.
2. **Scope the task context.** Identify relevant repository rules, interfaces and use cases to read, writable paths, task dependencies, and verification commands. Assign clear ownership of shared files.
3. **Implement and submit evidence.** The implementer confirms the contracts, makes the change, and runs the agreed checks. Record actual outputs, the diff, unverified cases, and the version handed off.
4. **Verify independently.** The reviewer repeats or replays key checks against the task and the actual diff. Return the change with a concrete counterexample if it exceeds the scope, violates a contract, or lacks sufficient evidence.
5. **Integrate.** The owner checks interfaces across tasks and reviews the integration checks. Record implementation, verification, and release status separately.

## Completed Example

| Item | Details |
| --- | --- |
| Goal | Return a clear validation error when a CSV import receives an empty file. |
| Implementer | Import module owner |
| Writable paths | `src/import_csv.py` and `tests/test_import_csv.py` |
| Acceptance | An empty file returns the agreed error. Header-only files and files with valid data retain the current interface behavior. |
| Decision boundaries | Follow the contract for the HTTP status code, error structure, and batch processing policy. Refer contract conflicts to the interface owner for a decision. |
| Handoff evidence | Provide the actual diff, check results for all three input types, and the locations of key changes. |
| Independent verification | Reproduce the error with an empty file, then check both compatibility cases and confirm that edits are within the allowed paths. |
