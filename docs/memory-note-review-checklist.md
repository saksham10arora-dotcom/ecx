# Memory note review checklist

Use this checklist when reviewing notes that will be shared between coding agents. A good memory note should be easy to find, safe to reuse, and clear about when it applies.

## Content

- Give the note a title that names the project, feature, or decision.
- State the fact or preference in the first few lines.
- Separate confirmed facts from assumptions and open questions.
- Link to the relevant file, issue, or command where possible.

## Safety

- Remove passwords, tokens, private keys, and personal data.
- Avoid copying terminal output that contains local paths or secrets.
- Mark instructions that could delete, overwrite, or publish data.
- Check that quoted commands are safe to run in the stated context.

## Freshness

- Add a date when the note depends on a version or temporary workaround.
- Replace notes that describe behaviour which has since changed.
- Remove duplicate notes or point them to one current source.
- Confirm that file names and commands still exist in the repository.

## Review

- Search for the note using the words another agent is likely to use.
- Read it without the original conversation and check that it still makes sense.
- Keep the note short enough to scan before starting work.
