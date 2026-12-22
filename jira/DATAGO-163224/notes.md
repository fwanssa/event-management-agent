# DATAGO-163224 — Functional test driver for the FIPS RC environment ("Basecamp for FIPS")

> **Note:** No GitHub repository was referenced in this Jira ticket. This placeholder file
> was created so the issue can be tracked in version control until an implementation
> target repository is identified.

---

## Issue Key

`DATAGO-163224`

## Summary

Functional test driver for the FIPS RC environment ("Basecamp for FIPS")

## Description

The FIPS RC pipeline's acceptance checks (DATAGO-160023) prove boot and transport only:
12/12 services started, no TLS errors, FIPS probes, broker connections on TLS 1.3.
Nothing exercises **product flows** (orgs, datacenter onboarding, service creation) in FIPS
mode the way Basecamp does for the regular RC environment (`shc-rc-dev`).
Without this, a green FIPS run means "boots clean", not "works".

Candidate pipeline **v4** (after v2 published-image/EMA leg and v3 customer-install rehearsal).

### Scope

- Reuse/point the existing Basecamp provisioning + stability/EP test flows at `shc-fips-rc-dev`,
  or a minimal subset that exercises the main product flows.
- Run after the FIPS acceptance checks in the morning run; failures reported in the same Slack thread.

### Out of scope

New test content — reuse what the regular pipeline runs.

### Related issues

- **DATAGO-160023** — FIPS RC pipeline acceptance checks (boot & transport)
- **DATAGO-163221** — Mechanical FIPS release gate (this story upgrades that gate from
  "boots clean" to "works")

---

## Action required

Identify the target repository that owns the Basecamp / FIPS RC pipeline configuration
and move implementation work there. Update this placeholder (or close it) once a home
is established.
