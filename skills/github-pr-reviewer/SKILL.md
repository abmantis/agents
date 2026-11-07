---
name: github-pr-reviewer
description: Reviews GitHub pull requests and provides feedback comments.
---

# Review GitHub Pull Request

## Instructions:
- Use 'gh pr view' to get the PR details and description.
- Use 'gh pr diff' to see all the changes in the PR.
- Review the changes following an existing review skill. Pick a project's specific skill if it exists.
- Run a subagent in parallel to check the PR review comments following the `github-pr-comment-audit` skill.
- After the review, run parallel subagents for each finding to double-check it (unless already done by instruction of a project skill).
    - Run a maximum of 10 parallel subagents.
    - Gather the results from the subagents and summarize them in the final review comments.

## IMPORTANT:
- Only provide review feedback in the CONSOLE. DO NOT ACT ON GITHUB.
