# Agentic Coding Knowledge Base

This repo is a personal knowledge base for learning agentic coding well.

The goal is not just to collect links. It is to build a working understanding of how to design, manage, evaluate, and improve coding agents in practice: prompts, tools, memory, planning, delegation, feedback loops, and the messy reality of stochastic systems inside software workflows.

## Why This Exists

I want a place to study agentic coding seriously and get better at it by writing things down, testing ideas, and turning vague intuitions into reusable patterns.

Part of the motivation comes from Andrej Karpathy's recent conversations about the field, especially his framing that modern software work increasingly involves managing semi-autonomous systems with their own context, tools, permissions, and failure modes. That feels like the right problem statement for this repository.

Reference:

- No Priors podcast episode with Andrej Karpathy: [Apple Podcasts](https://podcasts.apple.com/ie/podcast/no-priors-artificial-intelligence-technology-startups/id1668002688?i=1000756334966)
- Public transcript mirror for a related No Priors conversation: [Podscripts](https://podscripts.co/podcasts/no-priors-artificial-intelligence-technology-startups/the-road-to-autonomous-intelligence-with-andrej-karpathy)

Note: transcript availability for the Apple Podcasts episode can vary, so this repo treats the episode as inspiration rather than a source for precise quotations unless an official transcript is available.

## What I Want This Knowledge Base To Cover

- Core concepts of agentic coding
- Prompting patterns for coding agents
- Tool use, permissions, and execution safety
- Context management and memory
- Planning, decomposition, and sub-agent orchestration
- Evaluation, debugging, and failure analysis
- Human-in-the-loop workflows
- Reproducibility, guardrails, and operational discipline
- Notes on useful papers, blog posts, repos, and talks
- Practical experiments and lessons learned

## Working Definition

For this repo, "agentic coding" means using LLM-based systems to carry out meaningful software tasks with some degree of autonomy, usually by combining:

- a goal
- a model
- tools
- context
- memory
- constraints
- feedback

The interesting part is not just whether an agent can write code. It is whether we can reliably steer it through multi-step engineering work.

## Suggested Structure

As this repo grows, it could evolve into something like:

```text
notes/
patterns/
experiments/
evaluations/
references/
prompts/
workflows/
```

## Principles For This Repo

- Prefer concrete examples over vague theory
- Capture failures, not just successes
- Separate observations from speculation
- Link ideas back to real workflows and code
- Keep notes short, composable, and easy to revisit

## First Questions Worth Exploring

- What makes an agent reliable enough to trust on real coding tasks?
- When should work stay with one agent versus be split across multiple agents?
- How should context be refreshed, compressed, or persisted?
- Which tool permissions are worth granting, and when?
- What evaluation setup best reveals subtle failures in agent behavior?
- How do we balance autonomy with reviewability?

## Current Status

This repository is intentionally starting small. The next useful step is to turn this README into a living map and then add topic-specific notes, experiments, and references.

## Codex On GitHub

If you want to use OpenAI Codex from GitHub issues and pull requests in this repository, see [docs/codex-github-setup.md](/Users/johncosnett/PycharmProjects/agentic-coding-knowledge-base/docs/codex-github-setup.md).
