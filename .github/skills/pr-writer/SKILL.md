---
name: pr-writer
description: Generates clear, structured, and descriptive Pull Request titles and descriptions from git diffs and commit history. Use this whenever the user asks to write, draft, summarize, or open a PR.
---

# Pull Request Writing Guidelines

When asked to write a PR title and description or open a pull request, inspect the current branch's commits and diff against the base branch (e.g., `main`) before writing.

## Title Format
- Use Conventional Commits format: `<type>(<scope>): <imperative summary>` (e.g., `feat(auth): add OAuth2 token refresh logic`).
- Keep the title under 72 characters.
- Focus on *what* changed and *why*, not just file names.

## Description Structure
Provide the PR description in clean Markdown using these sections:

### Summary
- Write 2–3 concise bullet points explaining the core purpose of the change and the problem it solves.

### Key Changes
- Group technical changes logically by component or feature rather than listing every modified file.
- Mention any new dependencies, schema changes, or configuration updates.

### Testing & Verification
- List the steps taken to verify the changes (unit tests, manual checks, edge cases).
- Note any specific areas reviewers should focus on.

## Constraints
- Do not include filler phrases like "This PR makes the following changes."
- If a ticket or issue number is present in the branch name or commits, link it at the top (e.g., `Closes #123`).
