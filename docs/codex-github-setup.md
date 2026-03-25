# Codex GitHub Setup

This guide is for enabling OpenAI Codex on this repository so you can involve it from GitHub issues and pull requests.

## What This Enables

Once Codex is connected to GitHub, you can:

- ask Codex to work on an issue by mentioning `@codex`
- ask Codex to revise or explain a pull request by mentioning `@codex`
- enable automatic pull request review from Codex

OpenAI references:

- [Codex overview](https://platform.openai.com/docs/codex/overview)
- [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540/)
- [Codex is now generally available](https://openai.com/index/codex-now-generally-available/)

## Setup Steps

1. Open Codex in ChatGPT and connect your GitHub account.
2. Install the Codex GitHub app or connector for the repository if prompted.
3. Grant Codex access to `ccosnett/agentic-coding-knowledge-base`.
4. In Codex settings, enable pull request review if you want automatic PR feedback.
5. Add repository-specific instructions in `AGENTS.md` so Codex has local guidance when it works in this repo.

## How To Use It

In a GitHub issue comment, you can write something like:

```text
@codex please create an initial notes/ structure for this repo and add a short note on evaluation loops
```

In a pull request comment, you can write something like:

```text
@codex please review this PR for clarity, structure, and any missing documentation
```

## Suggested First Tasks

- ask Codex to propose a directory structure for notes, patterns, experiments, and references
- ask Codex to turn podcast or paper notes into concise markdown summaries
- ask Codex to review documentation PRs for missing assumptions or weak sourcing

## Important Limits

- The GitHub-side integration has to be connected from your OpenAI and GitHub accounts; that part cannot be completed purely from this local repository
- Repository instructions help, but they do not replace good issue descriptions or review prompts
- You should still review all proposed changes before merging
