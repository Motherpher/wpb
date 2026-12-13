# Supabase persistence — domain applicability

**Status:** documentation / candidate; no runtime connection or authority granted. **Date:** 2026-12-13.

## Intended use

Independent portfolio and career-workspace metadata; preserve separation of portfolio and personal records and owner consent.

A PostgreSQL backend such as Supabase is optional and requires separate owner approval; no particular backend deployment or hosting environment is asserted. Domain source authority and existing publication gates remain unchanged.

## Boundaries and acceptance

No automatic data import, private data publication, browser privileged key, cross-domain writes or new runtime permissions. Require explicit owner approval, scoped roles and RLS, migration tests, capacity and restore review, source traceability and applicable governance before live access. Existing holds remain. Full source/evidence acceptance is separate. This documentation does not alter website or application code.
