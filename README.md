# zero-downtime-migrations (zdm)

A PostgreSQL migration safety linter for Django, Alembic, and Aerich/Tortoise.

## Why

Deploying database migrations without downtime requires careful attention to how PostgreSQL acquires locks. Operations like adding an index, altering a column to NOT NULL, or adding a foreign key can lock tables for extended periods on large datasets, blocking reads and writes and causing outages. zdm statically analyzes Django migrations and supported Alembic and Aerich revisions to catch these unsafe patterns before they reach production, helping teams ship schema changes safely during normal deployments.

## What

A standalone Rust CLI tool that statically analyzes Django, Alembic, and Aerich migration files to catch unsafe patterns that cause table locks, outages, and data loss on large PostgreSQL databases. Distributed like ruff/uv — a single fast binary, installable via `pip`, `uvx`, or standalone download.

**Supports Django 3.2+** — zdm parses migration files directly without importing Django, so it works with any Django version and doesn't require Django to be installed.

### Alembic support

zdm also discovers Alembic revision scripts directly under `alembic/versions/*.py`. It statically supports direct `op.*` calls in `upgrade()` and `downgrade()`:

- `create_table`, `create_index`, `drop_index`
- `create_foreign_key` and `create_check_constraint` (including `postgresql_not_valid=True`), plus `create_exclude_constraint`
- `alter_column(nullable=False)` and `alter_column(new_column_name=...)`
- `drop_column` and `execute("<static SQL>")`

Use `postgresql_concurrently=True` only inside the canonical boundary:

```python
with op.get_context().autocommit_block():
    op.create_index("jobs_state_idx", "jobs", ["state"], postgresql_concurrently=True)
```

The Alembic path is intentionally static: zdm does not import or execute revision scripts, connect to a database, inspect SQLAlchemy models, resolve aliases/custom operations, or evaluate dynamic SQL. `op.execute` is inspected only when its first positional argument or `sqltext` keyword is a string literal; use explicit SQL when you want it checked. Literal `ALTER TABLE ... ADD CONSTRAINT ... CHECK` and validation before its `NOT VALID` addition commits are checked by R017. Separate revisions need separate transactions if applied together.

For custom Alembic revision directories, configure their literal paths relative
to the repository root (or the current directory outside Git):

```toml
[tool.zdm]
alembic-version-locations = ["migrations/versions", "migrations/beta_versions"]
```

Use `alembic-version-locations = [...]` at the top level in
`zero-downtime-migrations.toml`. Only direct `.py` children, excluding
`__init__.py`, are revisions. Explicit locations override the default framework
layout heuristics in scans, diff/staged selection, parsing, and changeset rules.
Default Django, Alembic, and Aerich layouts remain recognized. Locations must
stay inside the repository; globs and parent traversal are rejected.

### Aerich/Tortoise support

zdm discovers Aerich revisions under `migrations/<app>/<number>_*.py`. Aerich's documented migration contract is a SQL string returned by `upgrade()`; zdm also supports the local-helper `execute_statement(connection, sql)` convention, including callbacks such as `run_with_lock_timeout(db, _upgrade_attempt)`. It maps PostgreSQL `CREATE/DROP INDEX`, `CREATE TABLE`, and `ALTER TABLE` column and constraint statements to the same safety rules used for Django and Alembic.

The Aerich path is static: zdm does not import Tortoise, execute migrations, connect to a database, resolve imports, or evaluate variables and f-strings. Direct `db.execute_script()` and `db.execute_query()` calls, qualified helpers, keyword arguments, and dynamically assembled SQL are not checked. Generated modern revisions with `MODELS_STATE` may exempt their `CREATE TABLE IF NOT EXISTS` tables, including later newly-created models; hand-written files do not receive that exemption. R004 accepts `RUN_IN_TRANSACTION = False` only in that generated format, and concurrent SQL must be its script's only statement. Tortoise's built-in migration file layout is detected, but Tortoise 1.x projects are unsupported.

### Table drops after an earlier model removal (R019)

In diff modes, Alembic and Aerich table drops can use native historical evidence.
Establish `model-sources` and `model-retirement-ref` in the repository-root
configuration in an earlier PR. The latter must be a full 40-character commit
SHA strictly ancestral to the migration's actual merge-base. That exact commit
must contain a completely resolved mapping for the physical table in the
migration's ORM. The merge-base and checked HEAD/index must both have complete
coverage and no possibly overlapping mapping or retained foreign-key reference.

```toml
# In zero-downtime-migrations.toml, alongside the audited model-sources inventory:
model-retirement-ref = "<full ancestral commit SHA containing the old mappings>"
```

The same merge-base source inventory is applied to all three snapshots. Audit
that inventory for historical and current consumers, including other ORM providers,
bases, aliases and mixins; the witness need not itself contain the configuration.
A source path missing from any snapshot is unknown: use a containing directory
when a retirement deletes an entire model file. Unresolved mappings, dynamic
foreign-key targets, unsupported relationship targets and incomplete Git history
remain errors. New configuration in the contraction PR cannot authorize its drop.
This evidence does not authorize renames or standalone scans and does not change
R005's column-retirement contract.

Static ORM evidence does not prove deployment completion, reader absence outside
the audited inventory, or retirement of rollback images. Verify those separately
before the later migration-only PR is merged. In particular, retaining unsupported
custom mapping hooks or metadata in the historical model remains blocking; do not
suppress R019 to bypass missing proof.

### Column drops after an earlier model removal (R005)

Alembic and Aerich can drop a column after a separate change has removed it from
the application models. ZDM checks the ORM mappings in the Git merge-base and
in the checked revision. Both must resolve the table completely and exclude the
exact database column. Removing a mapping and dropping the column in the same
PR remains an error. A missing table/model is unknown, not evidence of absence.

First establish ORM source coverage in the repository-root configuration in an
earlier PR. For `pyproject.toml`:

```toml
[[tool.zdm.model-sources]]
orm = "sqlalchemy"
paths = ["app"]
```

For Aerich use `orm = "tortoise"`. Multiple source entries are supported; consumers
from all configured providers must agree that a physical column is absent.
`paths` are literal repository-relative Python source files or directories and
must cover all relevant model definitions, bases, and mixins. No paths outside
the repository, globs, application imports, or database access are used. With
`zero-downtime-migrations.toml`, use `[[model-sources]]` instead. Only source
coverage already configured at the merge-base is used, for both snapshots;
changing coverage in the contraction PR cannot grant permission to drop a column.
Model-source settings are read from the repository root, not nested configs.

SQLAlchemy `ClassVar` metadata supports literals, containers and statically
resolved `NamedTuple` records. Required declarations and package bindings are
read from the same immutable snapshot. Reserved ORM names remain mapping inputs,
including Tortoise `Meta`. A zero-parameter lambda is supported only as `default=`
on a supported SQLAlchemy column constructor; its body is deferred until DML.

The native guarantee covers supported static mappings and references in the
explicitly audited inventory, which must include every model, mixin, reference and
mapping registration location relevant to the checked tables. Ordinary function bodies and their decorators, logging,
translation and unrelated initializer calls are not certified for runtime effects.
Unsupported explicit ORM declarations and mapping/namespace mutations remain
blocking, including inside deferred bodies. The audit assumes the documented
behavior of supported external libraries and that import hooks, external code and
hidden helper effects preserve the statically resolved module, class and field
bindings and do not inject mappings. ZDM does not establish those runtime
assumptions or prove arbitrary Python execution safe. Supporting definition reads
do not expand audited mapping coverage. Unknown relevant declarations, ambiguous
modules and unresolved package bindings remain blocking.

Resolution and proof share one fixed 4096-step budget per snapshot; exhaustion
blocks both column and table retirement, even for otherwise simple large sources.

Table-reference evidence also resolves validated registry type maps, concrete
PostgreSQL JSONB types and static scalar column options. Inferred
`Mapped[list[Concrete]]` relationships require unique audited target/secondary
mappings and, when present, literal `lazy="raise"`, `viewonly=True` and a mapped
ordering column on that same target. Dynamic or unsupported options remain unknown.

Then remove the ORM field and its application usage in a compatibility PR, leaving
the database column in place. In a later migration-only PR, use the ordinary drop:

```python
# Alembic
from alembic import op


def upgrade():
    op.drop_column("jobs", "signed_manifest")
```

```python
# Aerich
async def upgrade(db):
    return 'ALTER TABLE "jobs" DROP COLUMN "signed_manifest";'
```

Run `zdm --diff origin/main` or `zdm --diff-staged origin/main`. The earlier model
removal must be included in the branch's merge-base. HEAD mode reads committed
models; staged mode reads index models. Unstaged/worktree edits do not supply
evidence. Migration path filters and `exclude` do not filter the model inventory.
A standalone migration scan or library call without historical evidence retains
R005; there is no source annotation or per-column exemption configuration.

The SQLAlchemy adapter supports a conservative subset of declarative mappings:
`Column`, `mapped_column`, bare `Mapped[...]` annotations, explicit database names,
and statically resolved local aliases, abstract bases, and mixins. Imported
`Annotated[T, mapped_column(...)]` aliases also work inside nullable `Mapped`
annotations (`Alias | None`, `Optional[Alias]`, or `Union[Alias, None]`). Explicit
`mapped_column` options override the alias template. Ambiguous metadata and
unresolved aliases keep the drop blocked. Tortoise checks
ordinary and inherited fields, `source_field`, implicit `id` primary keys, and
supported foreign-key/one-to-one backing columns. A differently named Python
attribute can therefore keep a database column in use. Quoted database names and
schema presence must match exactly; an unspecified schema does not imply `public`.

Module constants may use literal scalar addition, `len` of a resolved scalar,
and `string.ascii_letters`/`string.digits`. Local constant imports are resolved
independently of source file order. Unknown calls and operands remain unsupported;
this does not make scanning arbitrary application code equivalent to identifying
all ORM declarations. Configure an explicit inventory of the relevant mappings
and their bases/mixins when a broad source directory contains unsupported code.

Unresolved imports/bases, dynamically generated mappings, reflection, ambiguous
metadata, missing sources, and unsupported model syntax keep the drop blocked.
This is not a general Python interpreter. Treat a source-scope declaration as an
analysis boundary: ZDM cannot find consumers outside the configured coverage.
For Aerich, evidence can authorize only a fully understood, single-action
`ALTER TABLE [schema.]table DROP COLUMN column [CASCADE|RESTRICT]`. Compound
actions, `ONLY`, `IF EXISTS`, and escaped identifier quotes remain blocked.
Aerich still checks `upgrade()` only; Alembic checks both migration directions.

CI must run diff mode in a checkout with the intended committed HEAD and the
base history available. Copying only selected migrations to a temporary scan
directory discards the model evidence. Establish coverage/configuration before
the contraction PR, and use one owner for migration/application separation:
keep R008 enabled with explicit `allowed-file-patterns`, or retain an equivalent
required policy and configure that choice explicitly. Do not generate a modified
configuration during the check. See [the Gateway regression validation](VALIDATION.md)
for an actual-source example and its explicit coverage limits.

This check establishes earlier **ORM removal within configured source coverage**.
It does not prove absence of handwritten SQL, external consumers, or runtime
monkey-patching, and does not verify deployment or replica state. R008 still
checks migration/application separation; other rules are unchanged. Django keeps
its existing `SeparateDatabaseAndState` checks, without replaying model history.

## Installation

> **Breaking change:** the `zero-downtime-migrations` command alias has been removed. Use `zdm`. (`alias zero-downtime-migrations=zdm` in your shell is a one-line workaround if you depended on the old name.)

The [zdm package is available on PyPI](https://pypi.org/project/zdm/).

```bash
# Install via pip
pip install zdm

# Or use uvx to run without installing
uvx --from zdm zdm .

# Or install with pipx
pipx install zdm
```

## Usage

```bash
# Lint a single migration
zdm app/migrations/0042_add_index.py
zdm alembic/versions/20260809_add_jobs.py
zdm migrations/models/1_20260823_add_jobs.py

# Lint all migrations in a directory
zdm app/migrations/

# Lint all migrations in the project
zdm .

# Diff mode: lint changed migrations in a PR
zdm --diff origin/main

# Staged diff mode: lint changes being committed by pre-commit
zdm --diff-staged origin/main

# Output formats
zdm --output-format json .
zdm --output-format compact .

# Select/ignore specific rules
zdm --select R001,R003 .
zdm --ignore R008 .

# Show explanation for a rule
zdm rule R001

# List every rule the binary recognises
zdm --list-rules

# Treat warnings as errors
zdm --warnings-as-errors .
```

`--diff` compares the merge base to `HEAD` and reads file contents from the
`HEAD` tree, giving deterministic PR/CI results even when the worktree is
dirty. `--diff-staged` compares the same merge base to the index and reads the
staged blobs.

### Exit Codes

- `0` — no issues found
- `1` — lint violations found (errors). Warnings alone do NOT cause exit code 1 unless `--warnings-as-errors` is set.
- `2` — tool error (bad arguments, config parse failure, invalid file path)

### JSON Output Schema

`zdm --output-format json` writes a single JSON object to stdout:

```json
{
  "diagnostics": [
    {
      "rule_id":   "R001",
      "rule_name": "non-concurrent-add-index",
      "severity":  "error",
      "message":   "Use AddIndexConcurrently instead of AddIndex …",
      "path":      "app/migrations/0001_bad.py",
      "line":      8,
      "column":    9,
      "help":      "Replace migrations.AddIndex with …"
    }
  ],
  "summary": { "total": 1, "errors": 1, "warnings": 0 }
}
```

`severity` is `"error"` or `"warning"`. `help` is `null` when the
rule has no help text. The schema is pinned by the integration
test suite — every field above is guaranteed on every diagnostic.

## Rules

| Rule | Name | Severity | Description |
|------|------|----------|-------------|
| R001 | non-concurrent-add-index | Error | Use `AddIndexConcurrently` instead of `AddIndex` |
| R002 | unique-constraint-without-index | Error | Unique constraints need a concurrent index; partial/expression indexes use state-only metadata |
| R003 | runsql-create-index | Error | Use `AddIndexConcurrently` instead of raw SQL `CREATE INDEX` |
| R004 | missing-atomic-false | Error | Non-atomic migrations require `atomic = False` |
| R005 | remove-field-without-separate | Error | Separate Django state removal, or verify earlier ORM removal in diff mode |
| R006 | add-field-foreign-key | Error | Adding FK creates index and validates constraint, except plain FKs that disable both |
| R008 | disallowed-file-changes | Error | Don't change app code alongside migrations |
| R009 | separate-db-state-same-pr | Error | Don't deploy both steps of `SeparateDatabaseAndState` together |
| R010 | add-field-not-null | Error | Adding NOT NULL field without a Python or database default rewrites table |
| R011 | rename-field | Error | Renaming fields can break running code |
| R012 | irreversible-run-python | Warning | `RunPython` should have a reverse function |
| R013 | irreversible-run-sql | Warning | `RunSQL` should have a reverse SQL |
| R014 | model-imports | Error | Don't import models in `RunPython` |
| R015 | alter-field-not-null | Warning | `AlterField` that sets NOT NULL may scan rows, and type changes may rewrite the table |
| R016 | non-concurrent-remove-index | Error | Use `RemoveIndexConcurrently` instead of `RemoveIndex` |
| R017 | non-concurrent-add-constraint | Error | CHECK constraint validates all rows; EXCLUDE constraint builds an index non-concurrently |
| R018 | implicit-django-index | Error | `AddField` and non-empty `AlterUniqueTogether`/`AlterIndexTogether` build indexes non-concurrently; `AlterField` warns |
| R019 | table-rename-or-drop | Error | Renaming or dropping an existing table breaks running application code |

For Alembic revisions, zdm evaluates R001-R005, R010-R011, and R015-R019 against direct `op.*` calls in `upgrade()` and `downgrade()` independently. For Aerich revisions, zdm evaluates R001-R006, R010-R011, and R015-R017 plus R019 against supported literal PostgreSQL DDL reachable from `upgrade()`; R004 applies to recognized generated-format transaction settings. R018 is Django-only. In diff modes, changeset rule R008 also applies. The Django API references in this table apply only to Django; Alembic and Aerich diagnostics name their equivalent operations.

### CreateModel Exemption

Several rules (R001, R002, R006, R010, R016-R019) automatically exempt operations that target models created in the same migration. This is because operations on newly created (empty) tables don't cause the locking issues these rules detect. The exemption is order-aware—a `CreateModel` that runs *after* the flagged op cannot retroactively exempt it—and follows `RenameModel` when the fresh table is renamed before a later operation.

> **Note:** R007 (`fk-without-concurrent-index`) was merged into R006 and retired. R006 now takes the conservative stance that a prebuilt concurrent index does not make a one-step `AddField(ForeignKey)` safe on an existing table. Split the rollout instead of relying on an index exemption.

For example, this migration will NOT trigger R001:

```python
class Migration(migrations.Migration):
    operations = [
        migrations.CreateModel(
            name='Order',
            fields=[('id', models.AutoField(primary_key=True))],
        ),
        migrations.AddIndex(  # Exempt: 'order' was just created above
            model_name='order',
            index=models.Index(fields=['created_at'], name='order_idx'),
        ),
    ]
```

### R015 Limitation

R015 (alter-field-not-null) cannot tell, from a single `AlterField` operation, whether the column was previously nullable. It flags any `AlterField` whose resulting field is NOT NULL, which catches a genuine nullable→NOT NULL transition (the dangerous case) alongside benign re-stipulations of an already-NOT-NULL column. Because static analysis has no schema history, the rule emits `Warning` rather than `Error` — surfaced for review without breaking CI. Add `# zdm: ignore R015` on operations you have verified are safe.

### Inline Suppression

You can silence specific rules on a per-operation basis with a comment:

```python
operations = [
    # zdm: ignore R001
    migrations.AddIndex(
        model_name='order',
        index=models.Index(fields=['created_at'], name='order_idx'),
    ),
    migrations.AlterField(  # zdm: ignore R015, R010
        model_name='product',
        name='sku',
        field=models.CharField(max_length=50),
    ),
]
```

The comment can sit on the line just above the operation or on the same line as any line in the operation's range. Multiple rule IDs may be listed, separated by commas.

## Configuration

Configure via `pyproject.toml` or `zero-downtime-migrations.toml`:

```toml
[tool.zdm]
select = ["R001", "R002"]
ignore = ["R008"]
warnings-as-errors = false
allowed-file-patterns = ["*.txt", "*.md", "models.py"]
exclude = ["**/test_migrations/**"]
```

### Configuration Precedence

Settings are applied in this order (highest to lowest priority):

1. **CLI flags** (`--select`, `--ignore`, `--warnings-as-errors`)
2. **`zero-downtime-migrations.toml`** found in the current directory or a trusted repo ancestor
3. **`pyproject.toml`** `[tool.zdm]` section in the same directory
4. **Default values**

The config search starts in the current working directory. On Unix, if zdm is running inside a trusted git repository, it walks upward within that repository and stops at the first directory that contains `zero-downtime-migrations.toml` or a `pyproject.toml` with `[tool.zdm]`. The nearest `.git` is always the boundary; an untrusted boundary never falls through to an outer repository. A pyproject for another tool is ignored, so running `zdm` from `repo/apps/myapp/migrations/` still picks up `repo/zero-downtime-migrations.toml`. Without a trusted `.git` ancestor—and on Windows, where zdm cannot yet validate repository ACL ownership—only the current directory is checked. Config inputs must be regular UTF-8 files no larger than 1 MiB.

CLI flags always override config file settings. If both `zero-downtime-migrations.toml` and `pyproject.toml` exist in the same directory, the standalone file takes precedence; multi-level merging is not performed.

## Pre-commit Integration

Install `zdm` in the environment where pre-commit runs, then call that installed
binary from your `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: local
    hooks:
      - id: zdm
        name: zdm
        entry: zdm
        language: system
        types: [python]
        files: (^|.*/)(migrations|alembic/versions)/.*\.py$
        exclude: __init__\.py$
```

Or use diff mode to only check changed migrations:

```yaml
repos:
  - repo: local
    hooks:
      - id: zdm-diff
        name: zdm diff
        entry: zdm --diff-staged origin/main
        language: system
        pass_filenames: false
        always_run: true
```

The `zdm-diff` hook uses `--diff-staged` so it checks the staged index that
pre-commit is validating, rather than the previous `HEAD` commit.

The repository also publishes source-based pre-commit hooks for users who prefer
`repo: https://github.com/Photoroom/zero-downtime-migrations` with
`rev: <latest release tag>`. Those hooks install the package from source, so
Rust must be available in the pre-commit environment.

## GitHub Actions

```yaml
- uses: actions/checkout@v4
  with:
    # --diff needs the base ref and enough history to compute a merge base.
    fetch-depth: 0

- name: Install zdm
  run: pip install zdm

- name: Lint migrations
  run: zdm --diff origin/main
```

## Rust library API

The Rust crate exposes a small programmatic API, but it remains experimental
while the project is in the 0.x series. Prefer `Migration::from_path` or
`Migration::from_source`, `Config`, and the built-in rule registries. Low-level
parser, extractor, diagnostic-construction, discovery, and git helpers may
change between minor 0.x releases.

## Comparison with Other Tools

| | zdm | django-migration-linter | Django's `makemigrations --check` |
|---|---|---|---|
| **Requires Django installed** | No | Yes | Yes |
| **Requires project setup** | No | Yes (settings.py) | Yes (full environment) |
| **Checks for missing migrations** | No | No | Yes |
| **Checks for unsafe operations** | Yes (16 active rules; `zdm --list-rules`) | Yes (~8 rules) | No |
| **Configurable via `pyproject.toml`** | Yes (walks up within trusted repos) | Yes | N/A |
| **Can run without database** | Yes | Yes | No |
| **Language** | Rust | Python | Python |

**When to use what:**
- Use `makemigrations --check` to ensure all model changes have migrations
- Use zdm or django-migration-linter to catch unsafe migration patterns
- zdm is useful when you want to run checks in CI without setting up Django, or when you need the additional rules (NOT NULL alterations, RenameField, irreversible migrations, RemoveIndex)

## License

MIT
