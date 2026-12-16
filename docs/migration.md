# Migration guide

Musterboard is meant to replace an existing system without losing history. This guide describes the approach; the migration toolkit itself is a Phase 1 milestone.

## Principles

- **Never change the legacy system.** Migration reads from a database export or a read-only extract only.
- **Repeatable.** The import can be run again from scratch at any time until cut-over.
- **Reconciled.** Each run produces a reconciliation report that academy staff sign off before going live.
- **Private.** Real exports never go into this repository, issues, or shared drives that contributors can see. Develop and test the toolkit with [sample-data/](../sample-data/) only.

## Process

1. **Get the data.** Ask IT for a database export or schema under a data-sharing agreement. [Q62]
2. **Load to staging.** Load the export into a private staging database.
3. **Map.** Fill in a mapping file (YAML) that maps legacy tables and lookup values to Musterboard entities. See the table in [domain-model.md](domain-model.md#how-a-typical-legacy-academy-system-maps-to-this-model).
4. **Group course editions.** Review a generated list of likely course families (for example every "Firefighter I" edition) and confirm which become versions of one course.
5. **Clean up.** Review a generated clean-up list: duplicates, placeholder records, uncategorized courses, sessions with no course. [Q61]
6. **Import.** Run the importer into a Musterboard staging environment.
7. **Reconcile.** Compare counts per entity and totals of hours and certifications per year between legacy and new. [Q60]
8. **Sign off and cut over.** Freeze the legacy system, run a final import, switch users over, and keep the legacy export archived.

## Importer design (planned)

- Source adapters per legacy system (SQL export, CSV, or API extract), each converting to a common intermediate format.
- One importer from the intermediate format into Musterboard, using the public API or a bulk path with the same validation.
- Every imported record keeps a `legacy_id` and `source` so it can be traced back.
- Migrated Earned Certifications use source "migrated"; migrated attendance gets a synthetic Enrollment and Offering per course run.

Adapters for specific legacy products are welcome as contributions, provided they contain no real data and no proprietary code.
