# Stratus Architecture

Stratus runs as a local background service on `127.0.0.1` alongside stock T3 Code. T3 provides chat streaming, provider adapters, git worktrees, and checkpoints. Stratus adds the local control plane that turns those sessions into a tracked engineering pipeline.

## Core design choices

1. **Built on top of T3 Code.** Stratus attaches to stock T3 Code over local interfaces and leaves upstream provider adapters and editor plumbing untouched.
2. **State stored on disk.** Every task's owner constraints, plan, check outcomes, and ruled-out attempts sit in a local SQLite database and repository notes files. When a session compacts or rotates, the next worker loads the exact saved state.
3. **Code-enforced invariants.** Any rule a machine can check runs as code. Repeated failures turn into permanent repository checks so the same mistake stops recurring.
4. **Clear owner boundary.** Routine reviewed work can merge automatically (or hold for manual merge via one setting). Design direction, spending money, releases, credential grants, deleting live data, and killing runaway sessions always require owner confirmation.

## System components

- **Local daemon (`stratusd`):** Single-writer SQLite database on loopback `127.0.0.1` handling dispatch tickets, per-account weekly quota caps, hold-back reserves, and off-by-default paid API locks.
- **Role-based model staffing:** Separates planning, implementation, independent review, and volume checks across signed-in providers. Real builds and high-risk changes require a fresh reviewer from a second model family when multiple providers are configured.
- **Fail-closed verification policies:** Repositories can commit a policy file listing high-risk folders, required invariants, and manual-merge paths. Missing or unreadable policies fail closed at the highest risk tier.
- **Loop and runaway protection:** Tracks repeating tool errors and oscillating file edits across turns, pausing stuck jobs automatically. A process-tree stop command terminates live provider sessions without closing user terminals or editor windows.
- **Local-only restricted routing:** Private client work, security audits, and credential-bearing jobs refuse cloud fallback at every hop.
- **Local outcome tracking:** Each finished job writes a scrubbed local outcome record (checks passed, review rounds, wall time, and post-landing survival) used to detect model quality drops and calibrate time estimates.

## Platforms

Built in TypeScript on Node.js with a local SQLite backend for Windows, macOS (Apple Silicon and Intel), and Linux.
