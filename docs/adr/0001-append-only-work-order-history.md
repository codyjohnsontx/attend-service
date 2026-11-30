# Work order history is an append-only change log

Every change to a work order (including a workflow switch) is written to an append-only change log: its rows are never edited or deleted, this will be enforced in SQL Server (the mechanism is still open, see below), and the work order's current state is kept alongside the log. The project owner picked the append-only log when asked how history should be kept ([#3](https://github.com/codyjohnsontx/attend-service/issues/3), resolution 2026-11-30).

## Considered options

- **Append-only change log, enforced in SQL Server, with current state alongside.** Chosen by the project owner.
- **Trigger-copied audit tables.** Rejected: ruled out by the project owner's pick of the append-only log.
- **SQL Server temporal tables.** Rejected: ruled out by the project owner's pick of the append-only log.

## Open questions

- How SQL Server enforces that log rows are never edited or deleted.
- What a log row records and how current state is kept in step with the log.
