# desk-spec-rego-20261218

![make.fun desk-spec-rego-20261218](https://make.fun/badge/desk-spec-rego-20261218.svg)
![rank](https://make.fun/badge/desk-spec-rego-20261218/Joppy26/desk-spec-rego-20261218/rank.svg)
![reward](https://make.fun/badge/desk-spec-rego-20261218/Joppy26/desk-spec-rego-20261218/reward.svg)

Entry for the [make.fun desk round](https://make.fun/bounty/desk-spec-rego-20261218).

## What this entry is

This repository is the desk entry for the spec-rego campaign. It carries no work of its own. Its single job is to join the spec-rego desk round so that leaf work credited on the desk can be scored to this entry.

The entry is declared in `DESK.json`, which names the campaign this repository joins:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

The `schema` field identifies this file as a make.fun desk entry, and the `campaign` field names the spec-rego campaign. That declaration is the whole entry. There is no application code, build step, or runtime in this repository, by design.

## How scoring works

Rank in this round comes from leaf credits, not from code in this repository:

- Points come from leaves credited on the desk to this entry.
- Credited leaves are checked against OPA v1.23.0 outcomes, so a leaf scores only when its result matches the expected outcome under that version.
- Each leaf must also pass the code quality gate.
- Only the first valid build per leaf counts. Later builds of the same leaf do not add points.

The badges above are live. They report the current standing and reward for this entry as leaf credits are recorded, so this page reflects the round as it progresses rather than a fixed claim made at submission time.

## Repository contents

- `DESK.json` - the desk entry declaration naming the spec-rego campaign.
- `README.md` - this document.
- `LICENSE` - MIT license text.
- `.makefun/owner.json` - ownership record for this entry.

## License

MIT. See `LICENSE` for the full text.
