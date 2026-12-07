# Persistent data and migrations

Activate `cloudflare-platform-data-storage` and declare the required binding before implementing persistence. Its `references/d1-records.md` has the D1 manifest, migration and HTTP handlers for ordinary shared records; sharing alone does not need WebSockets. Use real server-side storage for shared state; localStorage is only for disposable browser preferences. D1 bindings include root-relative `migrations` paths; numeric SQL prefixes are applied in order.

## D1 migrations

A migration file may contain any SQL the database accepts: create, alter, rename
and drop tables and columns, rewrite records, rebuild a table, indexes of any
kind, triggers, views, `CHECK` constraints, `INSERT OR IGNORE`. Firecloud runs
the files; it does not judge their SQL or inspect the App's code. For example:

```sql
ALTER TABLE notes RENAME COLUMN body TO content;
UPDATE notes SET content = trim(content);
CREATE TABLE tags (id TEXT PRIMARY KEY, name TEXT NOT NULL UNIQUE);
DROP TABLE drafts;
```

How files are applied:

- Each file runs once, in order, and is recorded. A file and its record commit
  together or not at all: when a file fails, the build or publish stops with the
  database's own error and nothing is changed. Correct the file and try again.
- A file that already ran stays as it is. Never edit or remove it; put the
  change in a new numbered file. Every new database replays the whole history.
- Keep the binding name of a database. Removing or renaming a database binding
  is refused.
- Leave the table `__firecloud_d1_migrations` alone: it is Firecloud's record of
  the files that ran.
- Do not write `BEGIN`, `COMMIT` or `SAVEPOINT`: the file already runs
  atomically. To rebuild a table other tables point to, start the file with
  `PRAGMA defer_foreign_keys = ON`.

Nothing protects an App from its own migration. A file that drops or rewrites
records does so on the preview first, on a copy of the previous build's records,
and then on the live records at publish. Check the preview before publishing a
change that removes or rewrites data. The previous version's code is not kept
compatible for you: once a file ran, older code may no longer fit the database.

## Durable Object table changes

A Durable Object that keeps records in its own SQLite tables changes them through
numbered files too. Name a folder in its binding's `migrations`; the files there
run in number order, in every object of that class, the first time it wakes on
a version that has files it has not run:

```json
{
  "type": "durable_object_namespace",
  "name": "SPACES",
  "className": "Space",
  "migrations": ["space-migrations"]
}
```

```sql
-- space-migrations/0001_pages.sql
CREATE TABLE pages (id TEXT PRIMARY KEY, title TEXT NOT NULL);
-- space-migrations/0002_page_words.sql
ALTER TABLE pages ADD COLUMN words INTEGER NOT NULL DEFAULT 0;
```

The rules are those of D1 migrations: each file runs once, with its record, in
one transaction; a file that ran stays exactly as it is, so put a change in a
new numbered file; do not write `BEGIN` or `COMMIT`. Publishing refuses a version
that edits, renames or removes a file the live version shipped. An object a
newer version changed refuses older code. Leave the table
`__firecloud_object_migrations` alone, and do not create the same tables again
in the class's constructor: they exist before it runs.

A file runs separately in every object, on that object's own records, and a
shipped file can never be changed. When a file fails in an object, that object
stays at the file before it and refuses every request. So write each file so it
cannot fail on any records an earlier version could have written. Preview tries
it only on the preview's records, not on every object.

Change tables in two versions, expand then contract:

1. **Expand.** Add what the new code needs in a form every existing record
   already meets: a new table, a nullable column, or a column with a default.
   Ship code that writes the new shape and never writes records the next rule
   would refuse.
2. **Contract.** In a later version, first clean up records the old code may
   have left, then add the rule, in the same file or the file before it.

For example, to make page titles unique:

```sql
-- space-migrations/0003_unique_titles.sql
-- Rename duplicates first, so the rule cannot fail on any object.
UPDATE pages SET title = title || ' (' || id || ')'
WHERE rowid NOT IN (SELECT min(rowid) FROM pages GROUP BY title);
CREATE UNIQUE INDEX pages_by_title ON pages (title);
```

Ship the code that refuses a duplicate title before or with this file. The same
care applies to `NOT NULL` without a default, `CHECK`, foreign keys, changing
a column's type, and dropping or renaming what older records still use.

## Sample data for Try it

A partner's store shows **Try it** only for an App that brings sample data:
rows that show the App in use to someone who has not bought it. Give the D1
binding a `sample` file outside the migrations folder:

```json
{
  "type": "d1",
  "name": "DB",
  "migrations": ["migrations"],
  "sample": "samples/sample.sql"
}
```

Write `INSERT` rows into tables the migrations create, enough to fill each
screen (a few dozen rows, under 2 MB).
Use made-up people and companies. A trial starts from the migrations and these
rows, so they must apply on top of the current migrations. Nothing checks them
before a trial opens: rows the database refuses leave the trial without working
data, so run them with `prepare_migration_test` first. The rows are never
applied to a deployment, unlike `seed`, which runs everywhere. In a trial, paid
or connected parts such as AI, email and payments are off and say so, so the
App's main screens should work from its own data alone.

## Checking a risky change before it ships

A migration that removes or rewrites records cannot be undone by Firecloud. Two
habits keep a change recoverable when that matters for the App:

- **Expand, then contract.** When the previous version must keep working during
  a change, add the new table or column first, fill it, and drop the old shape
  in a later version once nothing reads it. This is a choice, not a rule: a
  direct rename or drop is fine when the App does not need the old shape.
- **A reverse file.** A sibling `.down.sql` file next to a forward one
  (`migrations/0002_add_views.sql` and `migrations/0002_add_views.down.sql`)
  records how to restore the prior shape. It is recorded with the version and is
  never applied forward. Omit it when a change cannot be reversed.

The migration test tries a change on a throwaway database before it touches any
records. In Firecloud chat these are host calls under `tools.*` inside
`execute`. External Platform MCP clients use `prepare_app_migration_test` /
`run_app_migration_test` with `agentName`. For an initial empty database, set
`baseSchemaSql: ""` and `sampleDataSql: ""`; the D1 records reference linked
above shows the call shapes.

1. Call `prepare_migration_test` with `baseSchemaSql` (the schema the database has _before_
   this change) and `sampleDataSql` (a small, representative seed — cap it at roughly
   100–1000 rows per table; the test runs synchronously in an isolated throwaway database).
2. Call `run_migration_test` with your `upSql` (forward migration) and `downSql` (reverse
   migration). It applies up, then down, and checks every table's rows still match the
   seeded baseline, then re-applies up.
3. Read the verdict. `"pass"` means the change applies and the reverse restores the
   data. `"fail"` means a migration errored or the reverse did not restore the data:
   correct it and run again. `"irreversible"` means you supplied no reverse, which
   is right when the change is meant to remove or rewrite data.

Use the test for a change that touches existing records. It does not decide
whether a migration may ship: the database does, when the file runs. The
platform records each version's reversibility from its migration files, so a
later rollback knows which versions have a tested reverse.

For R2 (object storage) structure changes such as moving or renaming folders/prefixes,
record the moves so they can be replayed in reverse (an inverse-move manifest), the same way
a down migration reverses a schema change.
