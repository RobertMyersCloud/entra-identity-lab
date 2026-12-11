# Phase 12 - Hybrid Identity Baseline Inventory

## Purpose

Capture tenant, user, group, device, and pilot identity baseline evidence before enabling any hybrid identity synchronization.

## Baseline Findings

| Area | Finding |
|---|---|
| Tenant on-premises sync enabled | Blank / not enabled |
| Tenant last sync time | Blank |
| Verified domains | 1 |
| User source | Cloud-only baseline |
| Group source | Cloud-only baseline |
| Device state | Workplace registered, managed, compliant |
| Pilot users | Cloud-only |
| Break-glass accounts | Cloud-only and protected |

## Baseline Areas

| Area | Purpose |
|---|---|
| Organization sync status | Identify whether tenant-level directory sync is enabled |
| User hybrid attributes | Identify cloud-only versus synced users |
| Group hybrid attributes | Identify cloud-only versus synced groups |
| Device hybrid attributes | Identify device join and hybrid join state |
| Pilot identity readiness | Identify safe pilot users and protected cloud-only admins |

## Key Observations

- No tenant-level on-premises sync state is currently enabled.
- No last on-premises sync time is currently present.
- Pilot users are currently cloud-only.
- Break-glass accounts are cloud-only and should remain cloud-only.
- The current Windows device is managed and compliant but not hybrid joined.
- This was inventory only.

## Evidence Files

- exports/phase-12-hybrid-identity-ad-sync/organization-hybrid-sync-baseline.json
- exports/phase-12-hybrid-identity-ad-sync/organization-hybrid-sync-baseline-summary.csv
- exports/phase-12-hybrid-identity-ad-sync/users-hybrid-attributes-baseline.json
- exports/phase-12-hybrid-identity-ad-sync/users-hybrid-attributes-baseline-summary.csv
- exports/phase-12-hybrid-identity-ad-sync/groups-hybrid-attributes-baseline.json
- exports/phase-12-hybrid-identity-ad-sync/groups-hybrid-attributes-baseline-summary.csv
- exports/phase-12-hybrid-identity-ad-sync/devices-hybrid-join-baseline.json
- exports/phase-12-hybrid-identity-ad-sync/devices-hybrid-join-baseline-summary.csv
- exports/phase-12-hybrid-identity-ad-sync/phase-12-pilot-hybrid-readiness.csv

## Safety Notes

- No sync agent was installed.
- No sync configuration was created.
- No user was converted from cloud-only to synced.
- No hard match was attempted.
- No ImmutableId was changed.
- No admin account was modified.
- No break-glass account was modified.
- No source-of-authority change was made.

## Result

Hybrid identity and AD sync baseline inventory was captured safely.
