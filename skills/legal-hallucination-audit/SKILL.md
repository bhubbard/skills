---
name: legal-hallucination-audit
description: >-
  Audits legal drafts, memos, briefs, and research outputs for fabricated or
  inaccurate citations, misstated holdings, unsupported factual claims, and
  unverified quotes. Use when asked to cite-check, fact-check, or QA a legal
  document before lawyer reliance or filing.
---

# Legal Hallucination & Citation Audit

Performs a strict, hallucination-gated quality assurance pass on any legal
document before it is relied upon or filed.

## Audit Scope

Inspect every:
1. **Case Citation** (party names, volume/reporter/page, court, year, pinpoint).
2. **Statutory / Regulatory / Rule Citation** (title, section, subsection, currency).
3. **Direct Quotation** (exact wording, ellipses, brackets, attribution).
4. **Legal Proposition / Holding** (whether the cited authority actually stands
   for the stated rule and whether its binding/persuasive status is accurate).
5. **Factual & Record Assertion** (matching transcript page:line, exhibit, or
   contract section).

## Audit Procedure

1. **Extract All Verifiable Claims**
   - Parse the document line by line and list every citation, quote, legal
     proposition, and record-dependent factual assertion.

2. **Verify Against Available Sources**
   - Check each item against:
     - Provided workspace documents, contracts, transcripts, or exhibits.
     - Live primary-source lookups via `search_web` when network/search is
       appropriate and available.
   - Do **not** rely on memory to mark a citation or quote as verified.

3. **Classify Every Item**
   Assign one of four statuses:
   - `VERIFIED`: Confirmed verbatim/accurately against an inspected primary
     source or record document in this session.
   - `MISMATCH / OVERSTATED`: Source exists, but quote, pinpoint, holding,
     jurisdiction, or factual characterization diverges from the source.
   - `UNVERIFIED — CHECK PRIMARY SOURCE`: Not verifiable with the tools/files
     available in this session; requires human lawyer check in Westlaw, Lexis,
     CourtListener, or official reporter.
   - `LIKELY FABRICATED / INVALID`: Citation format, reporter/year, or case
     existence fails verification or contradicts primary sources.

4. **Produce Redline Fixes & Gate Verdict**
   - For any `MISMATCH` or `LIKELY FABRICATED` item, provide the exact
     correction or recommend deletion/replacement.
   - Issue an overall **Gate Status**:
     - `PASS`: All claims `VERIFIED`.
     - `CONDITIONAL PASS`: No mismatches found, but `UNVERIFIED` items remain
       tagged for primary-source check.
     - `FAIL`: One or more `MISMATCH` or `LIKELY FABRICATED` items detected.

## Output Structure

```markdown
## 1. Gate Verdict: [PASS | CONDITIONAL PASS | FAIL]
- Total Claims Audited: N
- Verified: X | Mismatch/Overstated: Y | Unverified: Z | Likely Fabricated: W

## 2. Citation & Proposition Audit Table
| # | Location | Claim / Citation | Status | Finding & Required Action |

## 3. Priority Fixes Before Reliance
```
