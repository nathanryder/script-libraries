---
title: Upgrading Postgres to a New Major Version
description: 
published: true
date: 2026-12-19T17:35:22.629Z
tags: 
editor: markdown
dateCreated: 2026-12-19T17:35:22.629Z
---

# Upgrading Postgres to a New Major Version

Postgres can't start a new major version (e.g. 16 -> 18) on a data directory created by an older one. Patch/minor bumps (18.3 -> 18.6) are fine to merge as normal. **Major bumps need a dump and restore.** Renovate PRs for Postgres majors should not be merged on their own.

## Before you start

- Check the app supports the new Postgres version (its docs or release notes). The database upgrade is pointless if the app can't use it.
- There are no backups yet, so the dump in step 1 **is** the backup. Copy it off the VM before deleting anything.
- Do one stack at a time.

## Current state (Dec 2026)

| Stack | Container | Version | Mount | Notes |
|---|---|---|---|---|
| Authentik | `authentik-postgresql` | 16-alpine | `/var/lib/postgresql/data` | Core VM. Everything behind SSO depends on it, so do it last and keep local logins handy (see Recovering from Authentik Outage) |
| Wiki.js | `wikijs-db` | 16-alpine | `/var/lib/postgresql/data` | Was bumped to 17 and rolled back to 16 in June 2026, which is what happens without a dump/restore |
| Mealie | `mealie-db` | 17-alpine | `/var/lib/postgresql/data` | |
| SparkyFitness | `sparkyfitness-db` | 18.3-alpine | `/var/lib/postgresql` | Already on the 18+ layout |
| Paperless | `paperless-db` | 18 | `/var/lib/postgresql` | Already on the 18+ layout |

## The 18+ mount change

From Postgres 18 the official image stores data in `/var/lib/postgresql/<major>/docker` and the volume must be mounted at **`/var/lib/postgresql`**. Keeping the old `/var/lib/postgresql/data` mount makes the container fail at start. Any stack moving from 16/17 to 18+ needs the compose mount changed as well as the image tag.

## Steps (dump and restore)

Run on the VM as `dockeruser` (rootless Docker). `<db>` is the container, `<user>` the `POSTGRES_USER` from the stack's env in Portainer.

1. **Dump everything** while the old version is still running:
   ```
   docker exec <db> pg_dumpall -U <user> > ~/pg-backups/<stack>-$(date +%F).sql
   ```
   Check the file isn't empty (`ls -lh`, `head`). Copy it somewhere off the VM.
2. **Stop the stack** in Portainer.
3. **Change the compose file in git**: new image tag (or merge the Renovate PR), and for 18+ the mount (`<volume>:/var/lib/postgresql`). Use a **new volume name** (e.g. `mealie_db_18`) so the old data stays untouched as a fallback. Commit and push.
4. **Redeploy the stack** in Portainer (pull and redeploy from git). The new database starts empty.
5. **Stop the app container straight away** (leave the db running) so it doesn't create a fresh empty schema.
6. **Restore**:
   ```
   docker exec -i <db> psql -U <user> -d postgres < ~/pg-backups/<stack>-<date>.sql
   ```
   Errors that the role or database "already exists" are expected and harmless.
7. **Start the app container** and check it: log in, data is there, logs are clean (Grafana/Loki or `docker logs`).
8. **After a few days of it working**, remove the old volume: `docker volume rm <old volume>`.

## If it goes wrong

Put the old image tag, mount and volume name back in git and redeploy. The old volume was never touched, so the app comes back as it was.

## Alternative

`pgautoupgrade/pgautoupgrade` or `tianon/postgres-upgrade` images can run `pg_upgrade` in place. They're faster for big databases, but these databases are small, so dump and restore is simpler and easier to undo.
