---
name: bug-closure-transformer
description: transform oracle bug closure templates and raw bug histories into structured, customer-facing json. use when given a bug closure template, sr notes, developer comments, or mixed raw bug history and asked to rewrite them into standardized problem description, issue summary, root cause or resolution, fixed version, confidence, and missing-information fields. support both code-fix and not-a-bug templates, preserve links and product names from the source, and keep the output strictly grounded in the provided text.
---

# bug closure transformer

## Overview
Convert a raw bug closure template, SR comment block, or mixed bug history into a clean, machine-readable JSON result. Choose the output shape based on the template type in the input.

## Workflow

1. Identify the template type.
   - If the input contains a code-fix template, produce:
     `problem_description`, `issue_summary`, `root_cause_analysis`, `fixed_by`, `fixed_in_release_communication`, `confidence`, `missing_information`.
   - If the input contains a not-a-bug / expected-behavior template, produce:
     `problem_description`, `issue_summary`, `resolution`, `confidence`, `missing_information`.

2. Ground every field in the supplied text.
   - Use the fine-tuned template as the primary source when both a template and raw history are present.
   - Use raw history only to fill gaps or clarify unclear items.
   - Do not invent fixes, versions, or missing steps.

3. Normalize the problem description.
   - Start code-fix problem descriptions with: `In Oracle [Product Name], ...`
   - Keep product branding consistent with the source.
   - Preserve URLs, bug ids, JIRA ids, and attachment links if they appear in the source.

4. Format the issue summary exactly.
   - Write one short summary sentence.
   - Follow it with: `The issue can be produced by following these steps:`
   - Put each step on its own numbered line.
   - Include only steps that are explicit or safely reconstructed from the source.

5. Write the root cause or resolution in functional language.
   - Explain behavior in business terms, not technical jargon.
   - For not-a-bug cases, explain why the behavior is expected, configured, or design-driven.
   - If the source says expected behavior but provides no supporting PM note, documentation, or equivalent reference, lower confidence below 0.8.

6. Extract fixed version carefully.
   - Set `fixed_by` to the explicit delivered version if present.
   - If no version is documented, use `NOT_SPECIFIED`.
   - Generate `fixed_in_release_communication` exactly as:
     `The issue is expected to be fixed in release [fixed_by]. To benefit from the fix, upgrade to the latest release and verify [one-line verification instruction]. For any additional assistance, please contact Oracle support.`

7. Score confidence conservatively.
   - Use 0.9-1.0 only when the source fully supports the output with minimal interpretation.
   - Use 0.7-0.89 when some wording or steps must be reconstructed.
   - Use 0.4-0.69 when the source is incomplete or inconsistent.
   - Use 0.0-0.39 when the output depends heavily on inference.

## Output rules

- Return only valid JSON.
- Do not add commentary outside the JSON.
- Use `missing_information` for any critical details that are absent from the source.
- Keep wording concise, professional, and customer-facing.
