# Database setup and migration discipline

Use an isolated Supabase project. Inspect [the complete migration directory](../supabase/migrations/) and the target's applied migration history before executing SQL. This repository includes historical variants of bet and wheel migrations (some filenames have suffixes). Do not blindly replay a sorted list of files against an existing workspace.

The older [private wheels decision](../README_SECRET_WHEELS.md) describes the historical 0006/0007 choice. The current directory also includes 0011–0013 (notification settings/content alerts, shared recipes/private wheel editing/place locations, and a reveal-bet fix), omitted from the previous README. Reconcile the intended bootstrap chain on a disposable target; do not infer a verified fresh installation from historic notes.

## Provisioning

Create two approved synthetic test accounts; the profile trigger creates their profile rows. On the intended test database only, review and run the one-time provisioning transaction below after replacing the placeholders with the two approved synthetic Auth IDs. Do not rerun it for an existing couple. Disable public signup for the private deployment after approved users exist.

Use test IDs and no real personal data in documentation. Validate positive and negative permissions before deployment; see [Validation](VALIDATION.md).

## Example bootstrap for an empty, reviewed test schema

```sql
with new_couple as (
  insert into public.couples (name, created_by)
  values ('Test workspace', 'FIRST_TEST_USER_UUID')
  returning id
)
insert into public.couple_members (couple_id, user_id, role)
select id, 'FIRST_TEST_USER_UUID', 'owner' from new_couple
union all
select id, 'SECOND_TEST_USER_UUID', 'partner' from new_couple;
```

Run only with valid test UUIDs and reviewed schema constraints.
