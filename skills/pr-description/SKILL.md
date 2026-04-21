---
name: pr-description
description: Writes pull request descriptions. Use when the user wants to create a PR, write a PR description, summarize git changes, or document what a branch does. Trigger this skill whenever the user mentions "pull request", "PR", "merge request", "MR", or asks to describe/summarize code changes for review — even if they don't use the word "description" explicitly.
---

# PR Description Skill

Generates clear, well-structured pull request descriptions from git diffs, commit logs, branch names, or a user's verbal summary of changes.

## Workflow

1. **Gather context** — collect as much of the following as available:
   - Git diff (`git diff main...HEAD` or `git diff --stat`)
   - Commit messages (`git log main...HEAD --oneline`)
   - Branch name
   - Any verbal description the user provides
   - Linked issue or ticket number (if any)

2. **Infer intent** — if the user hasn't provided a diff, ask for one or offer to run `git diff` and `git log` commands so you can read the output.

3. **Write the description** using the template below.

---

## Output Template

```markdown