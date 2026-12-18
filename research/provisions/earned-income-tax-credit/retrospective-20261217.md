# Provision 2 retrospective — 2026-12-17

**Scope:** Compare the research execution of Provision 1 (crop-insurance proceeds deferral, §451(f)) and Provision 2 (Earned Income Tax Credit, §32), and establish priorities before Provision 3 (§42 LIHTC).
**Status:** Operator agreed to finalize the retrospective; proposed implementation details remain subject to individual review. Related: #29, #9, #25, #33, #39.
**Evidence boundary:** This is a review of repository records and operator observations, not a fresh audit of the underlying tax law or economic studies. Prior EITC audit assertions are subject to the November 28 provenance correction. No quantitative time-saving or provider-ranking conclusion is supported.

## 1. Executive conclusion

The research methodology has accommodated both a narrow, evidence-sparse timing provision and a large, evidence-rich refundable credit. The execution workflow has not scaled as well. The main problems are reproducible claim verification, manual orchestration, and source retrieval. Preserve the existing evidence standards while improving execution; do not build an entire agent platform before testing bounded components.

## 2. Comparison

| Dimension | Provision 1 | Provision 2 |
| --- | --- | --- |
| Evidence environment | Sparse provision-specific use, fiscal and incidence evidence | Extensive administrative, legislative and competing empirical evidence |
| Independent research | ChatGPT and Gemini; raw reports preserved | ChatGPT and Gemini; raw reports and manifests preserved; interrupted Ask-Chat attempt archived separately |
| Verification | Manual claim audit; legal and numerical discrepancies caught | Structured claim ledger, multiple statutory, fiscal and empirical audit passes; later provenance correction |
| Execution provenance | Retrospective run documentation | Reusable manifest and addendum, but exact assembled submissions still not preserved; Gemini omitted addendum/template due to input limit |
| Retrieval | Two documents required manual retrieval, per retrospective | Large-document, access and extraction problems reported; specific failure classifications not independently substantiated |
| Output | Completed research record with explicit unknowns | Advanced draft; publication not approved |
| Effort | Stage timings and interventions not systematically recorded | Same; repeated manual continuation prompts reported |

### What worked

- Independent reports exposed disagreements and supplied complementary source leads. Provision 1's comparison documented Gemini's misreading of *Nelson v. Commissioner* and mismatched IRS Schedule F figures. Provision 2's comparison documented a projected investment-income limit inconsistent with the published figure, and different confidence in employment effects. These are historical audit findings, not new source checks in this retrospective.
- Evidence standards prevented conflation of receipts and tax savings, total tax expenditure and its refundable component, improper payments and fraud, statutory receipt and economic incidence, and multiple versions of the same empirical study.
- Raw reports remain separate from corrections. Provision 2 added reusable manifests and a claim/source ledger. A finished research record can retain explicit unknowns.
- ChatGPT was judged more cautious in these particular runs; Gemini supplied independent leads. Retain at least two independent research assistants for now. Investigate Codex as an additional participant, not a proven replacement. Unequal settings, incomplete prompt capture and a small sample preclude general provider rankings.

## 3. Bottleneck assessment

Priorities below are qualitative judgments based on observed recurrence, operator friction and evidentiary risk, not measured time or cost.

| Priority | Bottleneck | Evidence / impact | Proposed response |
| --- | --- | --- | --- |
| Critical | Claim-to-source verification | EITC export contained 114 nonportable citation-marker occurrences, per #29; November 28 closeout qualified earlier retrieval and verification assertions lacking inspectable evidence | Stable source identifiers, exact pinpoints, retained evidence and separate claim disposition |
| Critical | Manual orchestration | Operator repeatedly had to prompt ChatGPT to continue | Bounded tasks, persistent queue, explicit completion and escalation rules |
| High | Retrieval and extraction | Two manual handoffs in Provision 1; reported EITC PDF/access/extraction failures need reproduction | Deterministic retrieval/extraction prototype with logs, hashes, alternatives and manual queue |
| High | State management | PR #38 closeout reviewed 27 changed Markdown files before closeout; stale initial IRS pinpoint required supersession | One current claim ledger and task queue; immutable historical artifacts with explicit supersession |
| High | Prompt reproducibility | Neither EITC run preserved exact assembled submission; Gemini character limit excluded manifest material | Capture submitted inputs and available settings outside agent; record omissions and unknowns |
| High | Completion scope | EITC generated repeated audit passes and extended research questions | Distinct core research, extended research and publication gates |
| Medium | Measurement | No reliable stage-level time or intervention baseline | Lightweight operator and execution log |
| Medium | Readability | Technical jargon in Provision 1 and dense empirical discussion in Provision 2 | Plain-English overview linked to evidence (#24) |

### Verification model

Distinguish source discovery, successful retrieval, evidence location/preservation, and substantive claim review. A reachable URL, extracted text, or model assertion is not by itself claim verification. Record source identity/version, retrieval date and outcome, locator, evidence excerpt or permitted artifact reference, claim ID, reviewer/disposition and limitations. Preserve actual errors; do not infer HTTP status or extraction failure from an unsupported agent report. Store only permitted artifacts/excerpts; do not bypass access controls. Automated checks may flag gaps but must not certify substantive legal or economic correctness.

### Scope and completion

- **Core research record:** answer the seven central questions (purpose, origin, changes, eligibility, observed use, fiscal effect, economic incidence) within a declared boundary and law-as-of date. Explicitly classify unresolved material claims; do not promote unsupported claims to facts.
- **Extended research:** deeper historical, empirical or administrative questions may be tracked separately; #40 and #41 are nonblocking follow-ups for the core research merge.
- **Publication approval:** separate human editorial decision, requiring inspectable support for consequential published claims, appropriate uncertainty, readability and link checks. EITC remains not publication-approved. Do not require exhaustive filing guidance or empirical replication unless specifically in scope.

## 4. Before Provision 3: prioritized implementation

| Priority | Action | Bounded acceptance test | Existing tracking |
| --- | --- | --- | --- |
| P0 | Establish Codex workflow | Execute one repository-based research task with persistent progress, bounded completion and explicit human escalation; test remote access rather than assume it | #29 |
| P0 | Prototype retrieval and evidence preservation | Test a small fixture set from the EITC audit, including large official PDFs and reported failure cases; record actual retrieval/extraction results, source identity, hashes where applicable and manual handoffs | #25, #39 |
| P0 | Improve claim verification | Test a small set of statutory, fiscal and empirical claims; require inspectable evidence and a separate editorial disposition before verified status | #39, #29 |
| P1 | Define completion and current-state rules | Identify core versus extended scope, publication gate and authoritative ledger; record supersession rather than rewriting raw reports | #29 |
| P1 | Instrument the workflow | Capture exact submitted prompts where accessible, settings, stage durations, human effort, interventions, corrections and unresolved sources; label unavailable values | #29, #9, #33 |

These are proposed bounded experiments, not commitments to implement a full orchestration platform. A practical division of responsibility is: independent AI discovery and synthesis; deterministic retrieval, extraction and validation; independent evidence review; human editorial approval. Defer RAG, MCP, comprehensive data model and UI work until the research workflow has been tested. Keep the proposed modular-versus-comprehensive prompt experiment separate from uncontrolled provider comparisons.

## 5. Measurement

| Metric | Provision 1 | Provision 2 | Provision 3 |
| --- | --- | --- | --- |
| Human effort / stage time | Not reliably recorded | Not reliably recorded | Record |
| Continuation prompts | Not counted | Recurring, uncounted | Count and seek reduction |
| Manual document retrievals | Two reported | Not reliably counted | Count and seek reduction |
| Exact assembled submitted prompts | Not preserved | Not preserved | Capture before execution where possible |
| Evidence-backed claim coverage | Not measured | Not measured | Count consequential claims with inspectable support / total consequential claims |
| Corrections and unresolved source failures | Incomplete | Incomplete; some failure reports unconfirmed | Track by disposition and stage |
| Unsupported published claims | Not measured | Publication not approved | No known unsupported material claims at publication gate |

For EITC, operator-reported initial run durations were about seven minutes for ChatGPT and under one minute for Gemini; they exclude subsequent verification and are not independently timed or comparable benchmarks. Do not set percentage time-saving targets without a baseline. Provision 3 differs in complexity, so comparisons must account for scope and evidence environment.

## 6. Sequence and closeout

1. Finalize this retrospective through repository review.
2. Establish and test the Codex workflow.
3. Prototype retrieval and verification using existing EITC evidence cases; document actual outcomes and limitations.
4. Resolve remaining core EITC closeout requirements under #29; keep publication approval separate.
5. Begin LIHTC with the improved workflow and measurement log.

No original research output, underlying tax finding, publication status or methodology requirement is changed by this retrospective. Do not close #29 solely because this document is accepted.

## Sources reviewed

- [Provision 1 retrospective](https://github.com/mattyplo/provision-project/issues/29#issuecomment-6552006020)
- [Provision 1 comparison](../crop-insurance-proceeds-deferral/comparison.md), [source audit](../crop-insurance-proceeds-deferral/source-audit.md), [run provenance](../crop-insurance-proceeds-deferral/research-runs.md)
- [EITC comparison](comparison.md), [research log](research-log.md), [final editorial review](final-editorial-review-20261122.md), [publication readiness](publication-readiness-review.md), [November 28 closeout](closeout-20261128.md)
- [ChatGPT run manifest](research-runs/eitc-chatgpt-20261107-01-manifest.md), [Gemini run manifest](research-runs/eitc-gemini-20261107-01-manifest.md)
- [Issue #29 discussion, including December 1 operator notes](https://github.com/mattyplo/provision-project/issues/29#issuecomment-7336148796)
- [PR #38](https://github.com/mattyplo/provision-project/pull/38), [verification spike #39](https://github.com/mattyplo/provision-project/issues/39)
