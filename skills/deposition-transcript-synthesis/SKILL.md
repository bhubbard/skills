---
name: deposition-transcript-synthesis
description: >-
  Synthesizes deposition transcripts and factual records into page-line indexed
  summaries, admission logs, and impeachment matrices. Use when asked to summarize
  a deposition, extract witness testimony, build a fact chronology, or spot
  contradictions across transcripts and exhibits.
---

# Deposition & Transcript Synthesis

Transforms raw deposition transcripts and exhibit records into litigation-ready,
page-line grounded summaries and impeachment tools with zero extrapolation.

## Workflow

1. **Capture Transcript Metadata**
   - Record witness name, role/title, case caption, date of testimony, examining
     counsel, and transcript page range.

2. **Extract Page-Line Grounded Testimony**
   - Organize testimony by **topic/issue** (and chronologically within each topic)
     rather than meandering Q&A order, unless a strict page-by-page digest is
     requested.
   - Anchor every factual statement to exact `Page:Line` citations (e.g.,
     `42:14–43:06`).
   - Quote key admissions, denials, and "I don't recall" responses verbatim when
     wording matters for summary judgment or impeachment.

3. **Log Exhibits & Objections**
   - Track every exhibit marked or discussed (Exhibit #, description, key
     testimony, `Page:Line`).
   - Note significant privilege instructions not to answer, foundational gaps,
     or unresolved follow-up requests ("counsel will produce...").

4. **Build Contradiction & Impeachment Matrix**
   - Compare witness testimony against:
     - Earlier/later statements in the same transcript.
     - Marked exhibits or produced documents.
     - Other witnesses' testimony (if provided).
   - Flag exact `Page:Line` pairs for any inconsistency.

## Anti-Hallucination & Validation Rules

- **Strict Record Fidelity**: Never infer unstated facts, fill gaps in memory,
  or paraphrase a qualified answer ("to the best of my recollection") as an
  unqualified admission.
- If a transcript excerpt is truncated or illegible, explicitly state
  `[RECORD GAP: pages X–Y not provided]`.
- Verify before finalizing:
  - Every factual bullet and quote has a `Page:Line` citation from the provided
    text.
  - Qualifications, objections, and witness hedging are preserved accurately.

## Output Structure

```markdown
## 1. Witness & Session Metadata
## 2. Executive Takeaways & Key Admissions
## 3. Topical Testimony Summary (with Page:Line Citations)
## 4. Exhibit Log
| Exhibit | Description | Witness Testimony Summary | Page:Line |
## 5. Contradictions, Gaps & Impeachment Targets
## 6. Open Follow-Ups & Privilege Objections
```
