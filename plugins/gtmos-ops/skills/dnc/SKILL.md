---
name: dnc
description: Check, export, add, import or remove Do Not Contact (DNC) records for a TTT client in GTMOS through the gtmos MCP server — people, domains, or a whole school/district by NCES ID or Starbridge buyer ID. Use when someone asks "is this list safe to load", "check these emails against Globex's DNC", "add acme.com to Acme's DNC", "block this district for Acme", "import this opt-out CSV", "why was this lead push held", or "does this client even have DNC data". Always batch checks; never loop dnc_check.
argument-hint: "[client]"
---

# DNC in GTMOS

DNC is per client: `jane@acme.com` can be blocked for one client and fine for another. Every
question starts with **which client**. An answer without a client named means nothing.

GTMOS's DNC gates the two things GTMOS owns: **lead push to the CRM** and **call-queue task
creation**. Getting contacts out of PhoneBurner or EmailBison is a separate, superadmin-owned
process. Load the list, report what landed, stop there; don't promise dialer removal.

## Check a list: `dnc_check_batch`, always

Up to **1,000 contacts per call**, ~0.75s. One `dnc_check` per row costs ~1.2s each. That loop
was 136,000 calls in 30 days. Use `dnc_check` only for a single ad-hoc lookup.

`dnc_check_batch { client_id, contacts: [{ email?, phone?, domain? }, …] }`. A check matches on any
identifier plus the domain derived from an email, so an email-only check still catches a
company-wide block.

`contactable` has **three** values. Treat it that way:

| `status` | `contactable` | Meaning |
|---|---|---|
| `do_not_contact` | `false` | Matched. `matched_on: "domain"` means the whole company; `matched_on: "account"` means the contact's school/district is blocked (`account_match` names the entry; `derived_entry` is present when the person's own row came from that block). |
| `ok` | `true` | Checked against ≥1 real source, no match. |
| `no_dnc_data` | `null` | The client has **zero DNC sources**. Nothing was checked. Not a pass: the list is **HELD** (below). |
| `invalid_identifier` | `null` | The row had no email, phone or domain. |

Never report `null` as safe. Report the counters (`checked`, `suppressed`, `contactable`,
`unknown`, `invalid`) and **always** the envelope's `dnc_last_synced_at` / `dnc_data_age_days`.
A large entry count on a list last synced weeks ago is not protection. Clients have been dialled
against lists 21–44 days stale while every check said they were fine. Over ~7 days old, say so.

## No DNC data: the list is HELD (D-046, 2026-10-14)

When a check returns `no_dnc_data` for any row (the client has zero DNC sources), or the check cannot
run at all, **the list is held, not handed over.** Do not give the engineer a "cleared" list, a
dial-ready export or a load, and do not let them decide alone. Warning and proceeding is no longer
allowed.

It is released only by an **explicit yes to "no DNC check" in the request's Slack thread from Kai or
Javier.** Nobody else can approve it, including the requester (unless the requester is Kai or
Javier). A thumbs-up, "looks fine", or a yes in a DM or another thread does not count. Ask for it
in so many words: *"No DNC source for {client}; N rows unchecked. Kai or Javier: approve no DNC
check?"*

When the yes is there, record it in your answer as the audit line, before anything else:

`NO DNC CHECK APPROVED: by=<kai|javier> link=<slack thread URL> at=<UTC timestamp> client=<slug> list=<file or description> rows=<N>`

and keep those rows marked UNVERIFIED (released by approval), never "cleared". The better fix is
always a source: a HubSpot DNC list, or a client CSV loaded with `admin_import_dnc_entries`.

This hold is for lists going to a dialer or a sender. A GTMOS lead push to a zero-source client is
already held server-side (`no_dnc_data`) and an approval does **not** release it: load a source,
then backfill.

## Audit a client's DNC

- `list_dnc_sources { client_id }`: every source with type (`hubspot_list`, `csv`, `manual`),
  level, entry count and sync health. A source not in `ok` state is frozen at its last good read.
  `csv` sources never re-sync on their own. Zero sources means nothing suppresses this client
  anywhere. Hand that over as a finding.
- `list_dnc_entries { client_id, search?, identifier_type?, source_id?, added_after?, derived? }`: page
  with `next_cursor` until it's null. `identifier_type: "account"` lists organisation entries (each
  with `derived_count`); `derived: "exclude"` hides rows derived from domain lists and account entries. A DNC export is suppression PII: don't write it into the
  repo or a client folder.

## Add or import (needs a GTM-write token)

- One person or domain: `admin_add_dnc_entry`. Re-adding the same identifier returns the existing
  entry with `created: false`. `Idempotency-Key` is **not** enforced here, so don't rely on it.
- A list: `admin_import_dnc_entries { client_id, source_label, entries | csv, mode, dry_run }` into a **named source**. Copy `source_label` exactly from
  `list_dnc_sources`. A near-miss label silently plans a new source (`source_id: null` in the
  dry run).
  - `mode: "append"` adds. `mode: "replace"` **deletes every entry of that source not in your
    payload**. Never `replace` a source you didn't create.
  - Run with `dry_run: true`, show the diff and sample, confirm, then `dry_run: false`.
- **Never suppress a consumer domain** (`gmail.com`, `outlook.com`, …). It would block every
  contact on it for that client. GTMOS drops these server-side and counts them as skipped.

## Block a whole school or district (account entries)

Use this instead of a domain block in the statewide-domain states (WV `k12.wv.us`, HI `k12.hi.us`,
SD `k12.sd.us`, ND `k12.nd.us`): there a domain block blocks the entire state for that client.

`admin_add_dnc_entry { client_id, nces_id | starbridge_buyer_id | org_name + org_state, reason?, dry_run }`

1. **Always `dry_run: true` first.** It writes nothing and returns `account` (the bound school or
   district: name, state, level, district, number of schools, linked leads — or `bound: false` with
   `unbound` / `ambiguous`), `enforced`, and `will_remove { leads, pb_contacts, eb_emails }` plus a
   one-line `summary`. Show that line to the human and get a yes. `dry_run` defaults to **false**,
   so omitting it writes.
2. Then the same call without `dry_run`.

Say plainly whether the client **enforces** account DNC (`enforced`):

- `enforced: true` — the add removes everyone linked to that account: each person gets their own DNC
  row now, and the PhoneBurner purge and EmailBison suppression remove them on their next runs. A
  district entry covers its schools; a **school** entry covers that school only.
- `enforced: false` (every client today) — the entry is stored and **blocks nobody**. `dnc_check`
  reports it as an informational `account_match`. Turning enforcement on is a superadmin decision
  (`admin_dnc_account_impact` first, then `admin_update_client_settings`); never promise removal.

Caveats to state: only leads **linked to an account** are removed (about 71% of live leads are).
An NCES or Starbridge ID no account carries yet is kept `unbound` and binds once the account data
has it. Starbridge IDs bind only to the confirmed ID, never a hint. Bulk: an
`admin_import_dnc_entries` CSV with an `nces_id` / `starbridge_buyer_id` column; its dry run
reports bound / unbound / ambiguous and the total `will_remove`.

## Remove

Removing an **account** entry also removes the per-person rows it created, and says how many. It
does **not** put anyone back into PhoneBurner (the purge already deleted them). A per-person row
created by an account entry cannot be removed alone; remove the account entry.

`admin_remove_dnc_entry { id }` only deletes entries owned by a **`manual`** source. A row inside
a `csv` or `hubspot_list` source returns 409: re-import that source without the row, or have ops
remove it from the HubSpot list. Confirm before un-suppressing anyone. Un-blocking a genuine
opt-out is the worse error.

## "Why was this lead push held?"

| Outcome | Meaning | Fix |
|---|---|---|
| `do_not_contact` | A real match. | Expected. Report what matched. |
| `dnc_check_error` | The lookup failed. Not a match. | Transient; replay with `admin_leads_backfill`. |
| `no_dnc_data` | The client has no DNC sources. | Load a source, then backfill. Not retryable before that. |

A client with no HubSpot portal has no list to sync. Its suppression has to arrive as a client
CSV, which is ops' job.
