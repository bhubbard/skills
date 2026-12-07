---
name: pi-lead-ev-attribution
description: >-
  Applies Moneyball Expected Value (EV) and incrementality testing to personal
  injury (PI) marketing. Use when auditing ad spend, replacing vanity metrics
  (CPC, raw lead volume) with Cost Per Signed Qualified Case, designing CRM-to-ad
  offline conversion loops, or setting up geo-holdout experiments for OOH/brand media.
---

# PI Lead Expected Value & Attribution

Replaces "batting average" vanity metrics (impressions, clicks, raw call volume)
with Moneyball "On-Base Percentage" metrics: **Expected Case Value (EV) per
dollar spent** and **Cost Per Signed, Qualified Case**.

## Workflow

1. **Audit Current Metrics vs. Signed Outcomes**
   - Inventory all active lead sources (PPC, LSA, OOH/billboards, TV/radio,
     social, referrals).
   - Map each channel's spend against **qualified intake rate**, **signed
     retainer rate**, and **historical or estimated fee value**—not just raw
     leads or cost-per-click (CPC).
   - Flag "high-volume, high-out" channels that generate cheap leads that fail
     qualification (e.g., property-damage-only, uninsured, wrong jurisdiction).

2. **Define the Value Hierarchy (OBP Equivalents)**
   Score every lead stage in the CRM so marketing and intake share one source
   of truth:
   1. **Signed High-EV Case** (commercial policy, severe injury, clear liability).
   2. **Signed Standard Case** (verified insurance, clear liability).
   3. **Qualified / Pending Retainer**.
   4. **Monetizable Referral** (valid claim outside core practice/geo).
   5. **Unqualified ("Out")** — track reason code (no injury, at-fault, no coverage).

3. **Design the Offline Conversion Feedback Loop**
   - Capture click/call identifiers (`gclid`, `wbraid`/`gbraid`, `fbclid`,
     call-tracking DNI session ID) at first touch and persist them on the CRM
     lead record.
   - Push milestone events back to ad platforms (`Qualified_Lead`,
     `Retainer_Signed`, and weighted `Estimated_Case_Value`) so automated
     bidding optimizes for signed EV rather than raw form fills.

4. **Replace "Scout Intuition" with Geo-Holdout Experiments**
   - For hard-to-attribute brand/OOH channels (billboards, radio, TV), pair
     placements with corridor-specific vanity numbers, short URLs, or QR codes.
   - Run **4-to-6-week geo-holdout tests**: pause or shift spend in one
     comparable sub-market while holding control markets steady, then measure
     **incremental lift in signed cases** (controlling for branded search
     cannibalization).

## Guardrails

- Never optimize ad algorithms purely on raw phone calls under 60 seconds or
  unverified web submissions.
- Always separate **branded search** (`"Call [Firm]"`) from **non-branded
  intent** when evaluating OOH/TV lift.
- Respect privacy and platform policies when hashing/uploading offline
  conversion data (e.g., SHA-256 hashed PII for Enhanced Conversions / CAPI).

## Output Structure

- **Channel EV Scorecard**: Spend, Raw Leads, Qualified %, Signed %, Est. EV,
  and EV/Spend ratio per channel.
- **Offline Conversion Spec**: Exact CRM fields, trigger events, and value
  weights to sync back to ad platforms.
- **Experiment Plan**: Hypothesis, test vs. control geos, duration, and
  success threshold for any holdout test.
