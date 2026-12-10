---
paths:
  - 'database/migrations/**'
---

# Migrations

## Never reference app classes

Do not reference enums, models, or other app classes in migrations — they change or disappear while old migrations must still run.

## Insert data with the query builder

When a migration inserts data, hardcode the values and write them with `DB::table(...)`, not Eloquent models.

## No `down()` method

Migrations are forward-only: write only `up()`. To undo a change, add a new migration. `stubs/` already generates migrations without `down()`, and `tests/Unit/ArchTest.php` fails on any migration that defines one.
