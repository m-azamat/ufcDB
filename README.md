# ufcDB

PostgreSQL schema for **FightScope**, a UFC analytics project that estimates fighter win probabilities.

## Tables

| Table | Purpose |
|---|---|
| `fighters` | Fighter profiles. `external_id` holds the UFCStats ID, `espn_id` holds the ESPN athlete ID |
| `events` | UFC events |
| `bouts` | Fights linked to events and fighters |
| `fighter_stats` | Striking and grappling metrics, one row per fighter |
| `predictions` | Win-probability estimates |

## `fighter_stats`

| Column | Type | Nullable |
|---|---|---|
| `id` | bigint | NO |
| `fighter_id` | bigint | NO |
| `significant_strikes_landed_per_min` | numeric | YES |
| `significant_strikes_absorbed_per_min` | numeric | YES |
| `striking_accuracy_pct` | numeric | YES |
| `striking_defense_pct` | numeric | YES |
| `takedowns_avg_per_15_min` | numeric | YES |
| `takedown_accuracy_pct` | numeric | YES |
| `takedown_defense_pct` | numeric | YES |
| `submission_avg_per_15_min` | numeric | YES |
| `updated_at` | timestamptz | NO |

**Indexes**

- `fighter_stats_pkey`: primary key on `id`
- `uq_fighter_stats`: unique on `fighter_id`, so each fighter has at most one stats row

Missing metrics are stored as `NULL`, never as `0`. A real zero is a valid value.
