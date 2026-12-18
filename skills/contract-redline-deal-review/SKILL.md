---
name: contract-redline-deal-review
description: >-
  Reviews contracts and deal terms, identifies commercial and legal risks, and
  produces surgical redlines with fallback positions. Use when asked to review an
  agreement, mark up a contract, evaluate deal terms, or draft clause revisions.
---

# Contract Redline & Deal Review

Evaluates commercial agreements from the client's specified posture, producing
risk-ranked issue lists, exact redline language, and negotiation fallbacks.

## Workflow

1. **Confirm Client Posture & Deal Context**
   - Identify the client's role (e.g., buyer/seller, licensor/licensee,
     borrower/lender, customer/vendor), transaction value/leverage, and
     governing law.
   - If a playbook or precedent agreement is provided in the workspace, read it
     first and align all positions to it.

2. **Audit High-Impact Risk Clauses**
   Systematically inspect:
   - Scope of rights/services, deliverables, and acceptance criteria.
   - Payment, pricing adjustments, taxes, and set-off rights.
   - Term, termination for convenience/cause, cure periods, and survival.
   - Representations, warranties, and disclaimers.
   - Indemnification (triggers, defense control, carve-outs, sole-remedy).
   - Limitation of liability (caps, super-caps, excluded damages, carve-outs).
   - Intellectual property ownership, background IP, and license grants.
   - Confidentiality, data protection/security, and AI/data usage rights.
   - Governing law, venue/arbitration, assignment/change-of-control, and force
     majeure.

3. **Draft Surgical Redlines**
   - Quote the **Original Clause** verbatim (with section number).
   - Provide **Proposed Redline** using clear inline diff notation (`~~deleted~~`
     and `**added**`) or clean replacement text alongside the diff.
   - Keep edits minimal and targeted—preserve neutral existing drafting where
     possible to reduce friction in counterparty review.

4. **Provide Rationale & Fallback Positions**
   For each material issue, specify:
   - **Risk Severity**: `Critical (Deal-Breaker)` | `High` | `Medium` | `Low / Cleanup`.
   - **Commercial/Legal Rationale**: Concrete exposure if left unedited.
   - **Fallback Position**: A pre-vetted compromise position if the counterparty
     rejects the primary redline.

## Validation Checklist

Before finalizing:
- [ ] Defined terms used in proposed redlines match the agreement's existing
      defined terms (check capitalization and cross-references).
- [ ] Cross-referenced section numbers remain accurate after edits.
- [ ] Liability cap, indemnity carve-outs, and termination rights do not
      conflict with each other.
- [ ] Every `Critical` or `High` issue includes both a primary redline and a
      fallback.

## Output Structure

```markdown
## 1. Executive Summary & Deal Posture
## 2. Risk & Issue Matrix
| Section | Topic | Severity | Current Exposure | Proposed Fix | Fallback |
## 3. Clause-by-Clause Redlines
### [Section X.Y — Title] (Severity)
- **Original:** ...
- **Redline:** ...
- **Rationale:** ...
- **Fallback:** ...
```
