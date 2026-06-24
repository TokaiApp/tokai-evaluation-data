# Supabase Aggregate Analytics

**Status: Pending** — Data will be collected on or after June 30, 2026, following disclosure to testers that anonymized aggregate usage data may be used for research purposes.

## Planned Metrics

The following aggregate counts will be reported once collected. No individual user content (task text, journal entries, medication names) will be included — only counts.

- Total tasks created across all tester accounts
- Total tasks completed
- Total journal entries written
- Total medication log entries
- Total timer sessions started
- Total TokAgent queries sent
- Mean tasks created per user
- Mean TokAgent queries per user
- Mean timer sessions per user

## Notes

- Data will be exported from Supabase database tables
- All figures are aggregate counts only
- No personally identifiable information or content will be included
- Tester accounts will be identified only by the same anonymous T01–T20 IDs used in `user-feedback/responses-anonymized.csv`
