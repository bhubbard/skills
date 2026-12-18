---
name: legal-research-authority
description: >-
  Conducts structured legal research, issue spotting, and authority mapping from
  client facts. Use when asked to research legal questions, identify controlling
  statutes, regulations, court rules, or case law, distinguish binding from
  persuasive precedent, or trace legal propositions to exact primary passages.
---

# Legal Research & Authority Mapping

Structured workflow for isolating legal issues from complex facts, mapping
controlling and persuasive authorities, and enforcing strict citation grounding.

## Workflow

1. **Frame Jurisdiction & Procedural Posture**
   - Identify the governing jurisdiction(s) (federal circuit/district, state, or
     administrative agency), applicable choice-of-law rules, and procedural stage
     (e.g., motion to dismiss, summary judgment, regulatory inquiry, transaction).
   - State any missing jurisdictional facts as explicit assumptions before
     evaluating authorities.

2. **Decompose Fact Pattern into Legal Issues**
   - Extract material facts, dates, parties, and disputed obligations.
   - Break the problem into discrete legal questions ordered by threshold
     dispositive impact (e.g., jurisdiction/standing -> limitations -> elements
     of claim/defense -> remedies).

3. **Build the Authority Hierarchy**
   Evaluate authorities in strict order of precedence for the target forum:
   1. Constitutional provisions and controlling statutes.
   2. Binding regulations and formal agency rules.
   3. Controlling appellate precedent (U.S. Supreme Court, forum circuit or
      state highest court, then intermediate appellate courts).
   4. Local court rules and standing orders.
   5. Persuasive authority (sister circuits, out-of-state courts, administrative
      decisions, treatises) — **always label as persuasive, never binding**.

4. **Trace Each Proposition to Primary Text**
   - For every legal rule cited, record:
     - Exact citation (case name, reporter/docket, court, year; or code/CFR
       section).
     - **Binding Status**: `Binding` | `Persuasive` | `Superseded / Distinguished`.
     - **Holding / Rule & Matching Passage**: Quote or closely paraphrase the
       specific holding or statutory text and note how it applies to the client
       facts.
   - Use `search_web` or workspace primary-source files to verify exact
     citations and current validity when available.

5. **Surface Adverse Authority & Counter-Arguments**
   - Identify unfavorable precedent, statutory exceptions, circuit splits, or
     factual distinctions opposing counsel is likely to raise.
   - Note how controlling authority addresses or leaves open each counter-argument.

## Anti-Hallucination & Validation Rules

- **Never fabricate or guess** a case name, reporter volume/page, docket number,
  statute section, or quotation.
- If a source cannot be directly verified in workspace files or live search
  results during this session, mark it explicitly as `[UNVERIFIED — CHECK PRIMARY SOURCE]`
  and explain what needs confirmation.
- Confirm before finalizing:
  - Every legal conclusion maps to at least one identified authority or is
    explicitly flagged as an open question.
  - Binding vs. persuasive status is labeled for every case cited.
  - Adverse authorities and threshold procedural bars are addressed.

## Output Structure

```markdown
## 1. Scope, Jurisdiction & Assumptions
## 2. Issues Presented
## 3. Authority Matrix
| Issue | Authority | Status (Binding/Persuasive) | Key Holding / Text | Application | Verification |
## 4. Detailed Analysis (by Issue)
## 5. Adverse Authorities & Vulnerabilities
## 6. Primary Sources Requiring Lawyer Verification
```
