# Prioritized Account Routing for a Weekly Outbound Queue

## Objective

Assign the highest-value eligible accounts to SDRs based on the service region without exceeding their weekly capacity, while making the decisions, exclusions, and potential mismatches visible.

## Executive Summary

A global outbound team needs to turn a prioritized CRM account list into a workable SDR queue. The distribution has to assign the eligible highest potential value accounts to SDRs observing their regional coverage and weekly capacity. Time-zone affinity and SDR experience are additional variables that affect who takes an account. Operational workflow documents every routing decision and can issue warnings to make the distribution fully auditable. A simple round-robin assignment would miss all those constraints and leave no reasoning for the result.  


## Routing Design

The routing logics is recorded as separate the rule tree that defines the full decision order and tie handling. The basic rules are the following:

- Route only `Contacted`, `Closed lost`, and `Never contacted` accounts. Missing or unserved regions receive explicit unassigned decisions; unserved regions do not enter overflow.
- Fill regional slots by account valuation, subject to each SDR's Weekly capacity across all assignments.
- With multiple SDRs in a region, use the smallest absolute UTC offset difference, then seniority on distance ties. Randomize remaining ties.
- Consider cross-region overflow only after regional allocation. Require an open slot and an offset difference of at most one hour; rank by valuation, then proximity.
- Check language only after assignment. Warn on an unsupported language or an offset gap greater than one hour, including the timezone difference.

The current assignment logic prioritizes time zone alignment over SDR seniority when assigning high-value accounts in regions with multiple time zones and SDRs, such as North America. This approach supports better SDR enablement, and leadership can easily adjust it by updating the rule tree document.

## Implementation notes

The workflow is implemented as prototype Python script that reads an enriched account file and an SDR roster, validates required fields and performs account routing. A separate rule tree documents the routing logic, and unit tests cover regional priority, overflow eligibility, tie handling, routing decisions, and post-routing warnings. The routing is fully auditable and deterministic except where the equal-priority ties are randomized.

## Next steps
1. Define routing metrics and run automated testing covering various edge-cases
2. Code review
