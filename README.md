<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="brand/hero-light.png">
    <img alt="Stratus — Local-first engineering control plane" src="brand/hero-light.png" width="540">
  </picture>
</p>

<p align="center"><b>English</b> | <a href="README.ru.md">Русский</a></p>

<p align="center">
  <img src="brand/badge-status.png" alt="status: private beta" height="20">
  <img src="brand/badge-license.png" alt="license: source-available (beta)" height="20">
  <img src="brand/badge-platforms.png" alt="platforms: Windows, macOS, Linux" height="20">
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> ·
  <a href="#what-the-backend-enforces">What the backend enforces</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="SECURITY.md">Security</a>
</p>

Stratus is a local-first engineering control plane for AI coding agents on Windows, macOS, and Linux. Running alongside stock T3 Code, it organizes your coding models into separate engineering roles (planning, implementation, design, QA, independent code review, and security) tracked from one Work screen and governed by deterministic local code.

## Why Stratus exists

Most AI coding tools work as a black box inside a single chat thread: the model edits files, claims its own checks passed, drifts when context fills up, and leaves you checking everything by hand.

Stratus moves coordination, verification, and safety out of the prompt and into a local backend on your machine. You operate like the head of an engineering organization: you set goals, approve design calls, and watch every active job move across stages on one Work screen, while the backend enforces the rules between every step.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/pipeline-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="brand/pipeline-light.png">
    <img alt="Stratus pipeline: Triage and Plan, Build, Verify and Review, Land and Learn" src="brand/pipeline-light.png" width="880">
  </picture>
</p>

## How it works

1. **From idea to settled architecture.** You bring the idea or problem. Stratus sizes the work, writes the architecture spec, records technical trade-offs on disk, wires up the repository checks and structure for the language stack, and asks you only for owner calls. Every project starts with a documented engineering foundation where each technical decision has a clear written reason.
2. **Isolated building across your subscriptions.** Stratus reads the coding tools already signed in on your machine (Claude Code, Codex, Antigravity, and local models) and assigns each role to the strongest fit while pacing weekly account limits and keeping paid API usage off by default. Each active build runs in its own isolated copy of the repository.
3. **Independent verification and review.** Real tests, typechecks, and repository checks run from files the coding agent cannot modify. Passing changes go to a fresh reviewer from a second model family before anything merges.
4. **Tracked outcomes on one Work screen.** Plans, owner decisions, test evidence, and ruled-out attempts stay on disk. Long tasks hand off cleanly to fresh sessions without losing your instructions, and Stratus tracks whether landed changes stay healthy days later.

## What the backend enforces

- **Deterministic done gates:** Code merges only when automated checks and independent review pass. If changes in an area start breaking or reverting, Stratus pauses automatic merging for that area until the root cause is fixed and covered by a permanent check.
- **Loop and spend limits:** Stuck agents are halted automatically when they repeat the same errors or edit loops, and each account's quota pool stays isolated.
- **Strict local boundaries:** Dangerous commands are blocked before execution, runaway agent processes can be killed cleanly without touching your editor or terminals, and private or restricted work stays strictly on local models with zero cloud fallback.
- **Owner-only calls:** Design direction, spending money, releases, credential access, and deleting live data always wait for explicit owner approval. You can also switch manual merge approval on at any time.

For technical details on the local daemon, SQLite store, and T3 integration, see [docs/architecture.md](docs/architecture.md).

## Beta status

Stratus is in private beta for Windows, macOS (Apple Silicon and Intel), and Linux, running on top of stock T3 Code with no upstream fork.

This repository is the public home for Stratus documentation, architecture notes, issue tracking, security reporting, and upcoming beta releases (installers, checksums, and benchmarks against stock T3). Source code stays private during beta.

## Contact

- Security reports: see [SECURITY.md](SECURITY.md)
- General contact: [martirosian.tigr@gmail.com](mailto:martirosian.tigr@gmail.com)
