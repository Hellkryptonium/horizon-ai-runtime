# Migration History

Source baseline: `main` at `de155d2a90432d377986c35f40eaa2a2db85c00f`.

## Scope

Migration files are under `apps/control-plane/drizzle/`; the journal records PostgreSQL dialect and ordering ([journal](../../apps/control-plane/drizzle/meta/_journal.json#L1)). Use the package scripts `db:generate` and `db:migrate` ([manifest](../../apps/control-plane/package.json#L16)).

## Sequence

| Index | Migration | Schema area |
|---:|---|---|
| 0000 | `0000_modern_boom_boom.sql` | Initial worker table and status enum |
| 0001 | `0001_bumpy_shockwave.sql` | Model catalog |
| 0002 | `0002_colorful_ultimo.sql` | Deployments and deployment status |
| 0003 | `0003_married_toxin.sql` | Model architecture field rename |
| 0004 | `0004_chief_thunderbolt_ross.sql` | Runtime model metadata |
| 0005 | `0005_add_users_sessions.sql` | Account/session tables |
| 0006 | `0006_thankful_jocasta.sql` | Worker enrollment and ownership relations |
| 0007 | `0007_plain_machine_man.sql` | Worker lifecycle schema extension; sensitive details omitted |
| 0008 | `0008_zippy_red_wolf.sql` | Deployment ownership relation |
| 0009 | `0009_careless_colleen_wing.sql` | Deployment display metadata |
| 0010 | `0010_narrow_wiccan.sql` | Worker lifecycle metadata |
| 0011 | `0011_loose_george_stacy.sql` | API-key feature schema; sensitive details omitted |
| 0012 | `0012_smart_magus.sql` | Replicas, inference requests/usage, worker capacity fields |
| 0013 | `0013_tricky_scorpion.sql` | Marketplace connection and deployment requests |

Each migration has a matching `meta/NNNN_snapshot.json`; `_journal.json` is the ordered registry. Sensitive access-control schema details are intentionally not described here.

## Workflow and Limitations

Generate migrations with the control-plane `db:generate` script and apply with `db:migrate`. This documentation does not assert that a particular hosted database has applied them. No migration CI workflow or schema-drift check is tracked. Related: [database index](README.md), [testing](../testing/README.md).