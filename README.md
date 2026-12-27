# Awesome Agent Skill Packs

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-agent-skill-packs/actions/workflows/validate.yml/badge.svg)

> The hottest layer of 2026 coding agents: reusable SKILL.md packs for engineering, design, research, security and knowledge work.

Agent Skills package instructions, scripts and references that a coding agent loads on demand. They turn a general model into a specialist without fine-tuning — and they have become the fastest-growing category in the 2026 agent ecosystem.

This list focuses on open skill repositories with high recent traction and practical use. Star counts are a 2026-12-26 snapshot from GitHub search and repository metadata. A popular skill is still executable instructions: read its scripts before installing it in an agent with shell access.

**Snapshot 2026-12-26** · **28 entries** · **6 sections** · **28 GitHub repositories**

## Pick by constraint

| What you need | Start with |
| --- | --- |
| A full software-engineering skill methodology | [Superpowers](https://github.com/obra/superpowers) |
| Production-grade engineering skills from Addy Osmani | [Addy Osmani Agent Skills](https://github.com/addyosmani/agent-skills) |
| Professional UI/UX direction for generated apps | [UI UX Pro Max Skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| Remove AI-looking UI from vibecoded frontends | [Unslop](https://github.com/heydamir/unslop) |
| A multi-phase security audit skill | [Cloudflare Security Audit Skill](https://github.com/cloudflare/security-audit-skill) |
| Research any topic across social and web sources | [Last30Days Skill](https://github.com/mvanhorn/last30days-skill) |
| Scientific and biomedical skills for agents | [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) |
| Remove predictable AI writing tells | [Humanizer](https://github.com/blader/humanizer) |

## The AI Builder series

This list is one of thirteen AI Builder collections, covering the layers of building AI systems from local runtimes, skills, harnesses and generative interfaces to creative production, memory, evaluation, time series and autonomous research:

| Collection | Focus |
| --- | --- |
| [Agent Memory](https://github.com/Serennity007/awesome-agent-memory) | Memory layers, temporal graphs, benchmarks and papers |
| [Agent Evals](https://github.com/Serennity007/awesome-agent-evals) | Agent benchmarks, evaluation frameworks and observability |
| [Local AI](https://github.com/Serennity007/awesome-local-ai) | Inference runtimes, desktop apps, on-device deployment and local tuning |
| [LLM Reasoning](https://github.com/Serennity007/awesome-llm-reasoning) | Open reasoning models, RLVR, inference-time compute and benchmarks |
| [AI Scientists](https://github.com/Serennity007/awesome-ai-scientists) | Autonomous research systems, deep research and scientific agents |
| [Synthetic Data](https://github.com/Serennity007/awesome-synthetic-data) | Generation, curation, open datasets and tabular/health simulation |
| [Agent Protocols](https://github.com/Serennity007/awesome-agent-protocols) | MCP, A2A, ACP, AG-UI, AP2 specifications, SDKs and frameworks |
| [Time Series Foundation Models](https://github.com/Serennity007/awesome-time-series-foundation-models) | Pretrained forecasters, probabilistic baselines, libraries and benchmarks |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | SKILL.md packs for engineering, design, research, security and knowledge work |
| [Agent Harnesses](https://github.com/Serennity007/awesome-agent-harnesses) | Coding-agent runtimes, fleets, remote control, guardrails and DeepSeek Harness ecosystem |
| [Context Engineering](https://github.com/Serennity007/awesome-context-engineering) | Token compression, persistent context, codebase graphs, retrieval and spec-driven workflows |
| [Generative UI](https://github.com/Serennity007/awesome-generative-ui) | Agent frontends, generative UI protocols, design-engineering components and AI design workspaces |
| [AI Creative Production](https://github.com/Serennity007/awesome-ai-creative-production) | Agentic video pipelines, code-driven film craft, generative video/audio models and creative runtimes |

## Contents

- [Official and vendor skill catalogs](#official-and-vendor-skill-catalogs)
- [Engineering workflow, code quality and security](#engineering-workflow-code-quality-and-security)
- [Design, taste and frontend quality](#design-taste-and-frontend-quality)
- [Knowledge capture, planning and learning skills](#knowledge-capture-planning-and-learning-skills)
- [Research, marketing, science and creative production](#research-marketing-science-and-creative-production)
- [Writing and communication style](#writing-and-communication-style)
- [Curation notes](#curation-notes)

## Official and vendor skill catalogs

Skill repositories maintained by model labs, platforms and infrastructure vendors.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Anthropic Skills](https://github.com/anthropics/skills) | Anthropic's public repository of Agent Skills, including document workflows, design, and examples for authoring skills. | 212.4k |
| [OpenAI Skills](https://github.com/openai/skills) | Skills catalog for Codex, providing reusable task workflows for OpenAI's coding agent. | 30.8k |
| [Google Skills](https://github.com/google/skills) | Agent Skills for Google products and technologies, usable by compatible coding agents. | 27.7k |
| [Vercel Skills](https://github.com/vercel-labs/skills) | Open agent-skills CLI and tooling, invoked with npx skills, for discovering and installing skills across agents. | 45.2k |
| [Hugging Face Skills](https://github.com/huggingface/skills) | Skills that give agents access to the Hugging Face ecosystem, models, datasets and tooling. | 11.6k |
| [Microsoft Skills](https://github.com/microsoft/skills) | Skills, MCP servers, custom agents and AGENTS.md files for grounding coding agents in Microsoft SDKs. | 3.4k |
| [Trail of Bits Skills](https://github.com/trailofbits/skills) | Security-research, vulnerability-detection and audit-workflow skills from Trail of Bits. | 9.2k |
| [Sentry Skills](https://github.com/getsentry/skills) | Agent Skills used by the Sentry team for software development workflows. | 1.3k |

## Engineering workflow, code quality and security

Skills that add review discipline, planning habits, defensive engineering or security checks to coding agents.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Superpowers](https://github.com/obra/superpowers) | An agentic skills framework and software-development methodology built from composable skills. | 344.0k |
| [Addy Osmani Agent Skills](https://github.com/addyosmani/agent-skills) | Production-grade engineering skills for AI coding agents, covering implementation, review and testing habits. | 126.8k |
| [gstack](https://github.com/garrytan/gstack) | Agent-written code workflow with review, QA, a destructive-command guard and evidence-carrying pull requests. | 145.9k |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | A skill that makes coding agents think like a lazy senior developer and avoid writing unnecessary code. | 220.0k |
| [Cloudflare Security Audit Skill](https://github.com/cloudflare/security-audit-skill) | Coding-agent skill for multi-phase security audits with independently verified, machine-readable findings. | 90.3k |

## Design, taste and frontend quality

Skills aimed at the look, feel and interaction quality of agent-generated interfaces.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [UI UX Pro Max Skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Design-intelligence skill for building professional UI/UX across platforms and generated applications. | 172.5k |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | Art direction, reference images and browser checks that give coding agents design taste instead of generic AI pages. | 133.8k |
| [Impeccable](https://github.com/pbakaus/impeccable) | Design vocabulary skills for steering polish, critique and audits and catching AI slop before it ships. | 131.1k |
| [Unslop](https://github.com/heydamir/unslop) | A Claude skill that turns vibecoded, AI-looking UI into a designed interface. | 34.0k |

## Knowledge capture, planning and learning skills

Skills that externalize plans, turn documents into reusable knowledge, or help agents survive context resets.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Book-to-Skill](https://github.com/virgiliojr94/book-to-skill) | Turns books and documents into structured, on-demand Agent Skills for study and reference. | 41.0k |
| [Planning with Files](https://github.com/OthmanAdi/planning-with-files) | Markdown planning skill that resumes work after context resets, separates parallel tasks and records tested results. | 28.8k |

## Research, marketing, science and creative production

Domain skills that encode a repeatable workflow rather than one-off prompts.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Last30Days Skill](https://github.com/mvanhorn/last30days-skill) | Agentic social and web search skill that researches recent topics across Reddit, X, YouTube, Hacker News and more. | 87.8k |
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | Marketing workflow skills for Claude Code and AI agents covering CRO, copywriting, SEO, analytics and growth. | 68.6k |
| [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) | Large library of scientific skills and database connectors covering biology, chemistry, medicine and drug discovery. | 61.8k |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | Local video editing skill that applies changes with FFmpeg and verifies the output file; captions, vertical cuts and loudness included. | 18.8k |
| [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | Cinematic AI video skill for Claude Code and Codex using Remotion, shot recipe cards, motion previews and beat sync. | 29.2k |
| [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | Code-generated film style toolbox for Claude Code with ready-made style prompts and demo films. | 33.5k |
| [Anatomy](https://github.com/wheresryan22/anatomy) | Agent skill for detailed interactive isometric illustrations of machines and complex systems as SVG with optional WebGL. | 33.2k |

## Writing and communication style

Small behavioural skills that change how an agent talks to humans.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Humanizer](https://github.com/blader/humanizer) | Agent skill that removes recognizable signs of AI-generated writing from text. | 84.6k |
| [I Have ADHD](https://github.com/ayghri/i-have-adhd) | A skill that stops coding agents from burying the answer, favouring concise ADHD-friendly output. | 67.8k |

## Curation notes

- Read SKILL.md and every bundled script before installing; a skill can run commands with your agent's privileges.
- Prefer small, composable skills with a clear trigger description over one mega-skill that loads everything.
- Check which runtimes a skill supports (Claude Code, Codex, Cursor, OpenCode, Gemini CLI) and whether it has a portable SKILL.md format.
- Pin versions or commits. Skills are live instructions; an upstream update changes agent behaviour.
- Validate outputs: a design, security review or research skill is a workflow aid, not an independent correctness proof.

## Contributing

One skill repository or official catalog per PR. Describe the concrete job it does, supported agent runtimes, and whether it can execute shell commands or modify files. We do not list prompt dumps, jailbreaks or unverifiable star-farmed repos.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR, then run `python scripts/build.py --check` and `python -m unittest discover -s tests -v`.

## License

MIT — see [LICENSE](LICENSE).
