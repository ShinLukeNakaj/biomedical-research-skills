# Usage example: revising an original biomedical research article

[日本語版](USAGE.ja.md) · [README](README.md) · [Selected writing resources](REFERENCES.md)

A copy-ready prompt for combining manuscript revision, independent peer review, response-to-reviewers reconciliation, and submission checks. Adapt it to the study.

## Before you begin

- Current manuscript, figures, tables, supplements, study protocol or registration, and verified analysis outputs
- A collection of primary literature that you are authorized to use, plus optional academic-writing resources
- Target journal, article type, editing scope, and any elements that must remain unchanged
- For a journal revision, current reviewer comments and the response letter

Check institutional, journal, and contractual AI-use policies. Provide only material that you are authorized to share with the selected AI system.

## Copy-ready prompt

```text
Use the manuscript revision, peer review, review-response, and submission-check skills together to revise an original biomedical research article. The goal is a manuscript ready for author review and submission.

Manuscript: [file or location]
Primary literature: [folder or collection]
Academic-writing resources: [specified materials or selected entries from REFERENCES.md]
Target journal and article type: [specify]
Editing scope and elements that must remain unchanged: [specify]

First propose a revision plan. Begin the revision only after the author approves it.

1. Update and closely read the specified primary literature. Map scientific claims to their supporting evidence and search for additional relevant primary studies where needed. Identify inaccessible or unverified sources; do not substitute prior knowledge for evidence.
2. Assemble a team with relevant methodological and clinical expertise when the environment supports it. Separate the writing and review roles. Base scientific claims on directly checked primary sources and the actual study protocol and results; use the specified writing resources for presentation. Where independent evaluation is possible, withhold the revision history and previous scores from reviewers. State explicitly when true independence is not possible.
3. Iterate through writing, peer review, responses to critiques, and reassessment. Score each round on a 100-point scale, explaining the basis and remaining issues. Treat 100 as an aspirational target, not validation or a guarantee of quality. Unresolved substantive problems preclude a perfect score. Stop when improvement converges or missing evidence or an author decision is necessary, and report the remaining issues.
4. As appropriate to the paragraph's function, begin with a topic sentence and close with a message derived from the supporting evidence. Avoid mechanical repetition. Anticipate plausible reviewer objections and alternative explanations before drafting.
5. In the Introduction, examine the primary studies that support the hypothesis and design. Make the logical sequence explicit: existing evidence, the unresolved question, the study objective and design, and the hypothesis and primary outcome. Do not present exploratory or post hoc hypotheses as prespecified.
6. In the Methods and Results, describe what was actually done and what was observed. Specify the relevant who, what, when, where, why, and how; preserve populations, comparisons, assessment time points, analysis conditions, values, units, and directions. Retain information necessary for reproducibility. Flag missing information rather than inventing it.
7. In the Discussion, briefly orient the reader to the study objective, design, and key findings when helpful. Avoid repeating the Results or unnecessarily describing statistical methods. Examine studies whose findings are consistent with the current results, as well as studies with discrepant results. Evaluate evidence-based explanations for discrepancies and distinguish untested hypotheses from established findings. Synthesize the evidence to clarify its implications, clinical relevance, limitations, and specific questions for future research.
8. In the Conclusion, integrate the primary, secondary, and null findings into a concise, specific take-home message. Do not claim more than the design and evidence support.
9. Use precise, natural medical English. Avoid unnecessary repetition of verbs and connectives, formulaic or verbose AI-like prose, and unsupported rhetoric. Preserve essential scientific qualifications and terminology.
10. For teaching and collaborative revision, make word-level tracked changes where supported. Add specific, actionable comments with the basis for changes that require author confirmation or cannot be made directly. Avoid duplicate comments. If tracked editing is unavailable, provide a before-and-after change table and proposed comments.
11. Before submission, cross-check citations against claims, numbers, analyses, figures, tables, supplementary materials, reporting guidelines, and target-journal requirements. When applicable, reconcile reviewer comments, the response letter, and the revised manuscript.
12. Verify that issues are resolved before marking comments as resolved. Do not delete coauthors' comments without authorization. Return the tracked manuscript, a clean review copy if needed, major improvements, and unresolved items. Leave the final decision and submission to the authors.
```

Scores are diagnostic aids, not validated measures of manuscript quality. Disclose any limitations in source access or available editing and review capabilities. For a comments-only review, specify: "Add comments only; do not change the manuscript text."


## Optional instructions: central claim, limitations, and abbreviations

Add the following to the prompt where relevant.

```text
Before drafting, specify the author’s intended central claim in one sentence: [insert]. If not yet decided, establish it with the author.
In the Discussion, link each limitation to the conclusion it qualifies and specify its implications for precision, validity, or generalizability. Do not assume the direction of bias without supporting evidence.
Before submission, search the abstract, main text, standalone figure and table legends, and supplements for abbreviation definitions, first use, redefinitions, and inconsistent forms. Recognize legitimate exceptions and do not apply indiscriminate replacements.
```
