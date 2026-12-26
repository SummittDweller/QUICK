# Working in QUICK

QUICK is a workspace for small scripts, automations, and reusable utilities. Keep each utility easy to find, run, and verify from the terminal.

## Adding or changing a utility

- Follow existing conventions. Prefer the simplest implementation that fits the job, and avoid unrelated changes.
- Document how to run the utility, its inputs and outputs, and any prerequisites. Include a concrete command-line example when useful.
- Verify the behavior you changed with a focused test or a representative command. For utilities that modify files or data, test against disposable inputs.

## Keeping the record current

- When you add, rename, or remove a utility, update the utility index in [HUMANS.md](HUMANS.md).
- Add a dated entry to the top of the change log in [HUMANS.md](HUMANS.md) for notable additions and behavior changes. Say what changed and why, link to the relevant utility or documentation, and record how you verified it when applicable. Skip routine edits that don't affect users.
