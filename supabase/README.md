# Supabase database assets

This directory is for version-controlled SQL definitions for the hosted Supabase
PostgreSQL project. It does not configure or install a local PostgreSQL server.

## Contents

- `migrations/`: ordered schema migration scaffolds; review before implementation.
- `seed.sql`: reserved for clearly identified demo-only records.

No migration has been applied to a live project. Never put service-role keys or
other credentials in SQL files or source control. Plan RLS policies and indexes
alongside the eventual schema before applying migrations.
