# Account-to-SDR Routing for a Weekly Outbound Queue

## Executive Summary

An outbound team needs to turn a valued account list into a workable SDR queue. Regional coverage, weekly capacity, experience, language, and time-zone fit all affect who can take an account. A simple round-robin assignment would miss those constraints and leave little explanation for the result.

This project routes eligible accounts for **Week A** and records a decision for every account. It fills regional SDR capacity first, considers qualified cross-region overflow only after regional assignments, and flags assignments that may need review. The output is a CSV that can be inspected account by account.

## Objective

Assign the highest-value eligible accounts to SDRs without exceeding their Week A capacity, while making exclusions, unassigned accounts, and potential time-zone or language mismatches visible.

## Routing Design

1. Exclude accounts outside the three eligible CRM stages: `Contacted`, `Closed lost`, and `Never contacted`.
2. Normalize the existing North America region labels. Keep accounts with a missing region or no regional SDR unassigned with a specific reason.
3. Allocate regional slots to higher-value accounts first. Where a region has SDRs at different experience levels, prioritize seniority; where experience is equal, use time-zone proximity.
4. After regional assignments, allow overflow to another region only when the SDR has capacity, speaks the account's language, and is within one hour of the account's UTC offset.
5. Record a separate warning if an assigned SDR is more than two UTC hours away or does not speak the account's language. Warnings do not silently change the assignment.

The routing rule tree defines the full decision order and tie handling. The implementation uses the supplied account UTC offsets rather than recalculating them.

## Week A Results

The supplied run contains **500 accounts** and **4 SDRs** with **80 total Week A slots**. All 80 slots were filled without exceeding an SDR's capacity.

| Outcome | Accounts |
| --- | ---: |
| Assigned to a regional SDR | 80 |
| Excluded by CRM stage | 75 |
| No SDR in the account's region | 43 |
| No suitable slot after routing | 302 |
| **Total** | **500** |

Of the 80 assignments, 35 used the seniority rule and 45 used the single-SDR regional rule. This run made no cross-region overflow assignments. **31 assigned accounts** received a review warning: 13 for time-zone mismatch, 17 for language mismatch, and 1 for both.

## Implementation and Output

The Python routing script reads an enriched account CSV and an SDR roster, validates required fields and capacity values, then writes `accounts_routed_week_A.csv`. It preserves the account input columns and adds `assigned_sdr_id`, `routing_decision`, a UTC decision timestamp, and `routing_warning`. Unassigned accounts retain an empty SDR ID and an explicit decision reason.

The accompanying rule tree documents the business logic, and unit tests cover regional priority, overflow eligibility, tie handling, terminal decisions, and post-routing warnings. Equal-priority ties are randomized, so rerunning the script can change which equally ranked account or SDR receives a slot.

## What This Demonstrates

The case shows how a GTM routing policy can become an auditable operational process: capacity is enforced, assignment priorities are explicit, and exceptions remain visible for review. The counts above describe this Week A routing output; they do not measure downstream sales performance.
