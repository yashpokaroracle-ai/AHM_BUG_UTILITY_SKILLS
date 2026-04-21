# Output schema guidance

Use the schema that matches the input type.

## Code-fix output
{
  "problem_description": { "answer": "...", "reasoning": "..." },
  "issue_summary": { "answer": "...", "reasoning": "..." },
  "root_cause_analysis": { "answer": "...", "reasoning": "..." },
  "fixed_by": "...",
  "fixed_in_release_communication": "...",
  "confidence": 0.0,
  "missing_information": []
}

## Not-a-bug output
{
  "problem_description": { "answer": "...", "reasoning": "..." },
  "issue_summary": { "answer": "...", "reasoning": "..." },
  "resolution": { "answer": "...", "reasoning": "..." },
  "confidence": 0.0,
  "missing_information": []
}
