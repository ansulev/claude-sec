# SECLAB-AUDIT — claude-sec — 2026-07-19
_(supersedes v0.1 leak-centric run in this AUDIT/)_

## 1. What it is
Large **mixed defensive+offensive skill library** (fork of mukul975), the breadth complement to `claude-red`'s depth. Blue-team, DFIR, cloud, compliance, malware analysis, plus offensive coverage — packaged as an installable Claude plugin.

## 2. State / completeness — ~85% (mature library)
- **817 skills** confirmed on disk (`skills/*/`). `index.json` (185KB) present; `ATTACK_COVERAGE.md`, `mappings/`, `docs/`.
- **Installable plugin**: `.claude-plugin/plugin.json` + `marketplace.json` present.
- Tooling: `tools/validate-skill.py` (frontmatter/subdomain validator).
- Committed (git, last `673da1f3` 2026-06-26 — "register hardware-firmware-security subdomain, skip .bak dirs"; 7 files dirty).

## 3. What works
- Massive, categorized, MITRE-mapped skill corpus that loads on demand.
- Plugin packaging works — this is the reference other Claw/skill repos should copy.
- Validator + `index.json` give it a real integrity/indexing layer.

## 4. Gaps / what's incomplete
- Fork provenance vs upstream drift not clearly tracked (no visible upstream-sync doc/policy).
- Overlaps `claude-red` at the edges (offensive categories) — boundary should be explicit: claude-sec = breadth, claude-red = depth.
- 7 uncommitted changes; confirm they're intended before next tag.
- Skill quality is uneven across 817 (inherent to a large fork) — no scored quality bar.

## 5. Security one-liner
Secret-scanner/canary example skills legitimately contain sample/synthetic keys in `references/`; `.gitignore` present; no first-party live secrets — nothing to remediate.

## 6. ROADMAP
- **P0** — none.
- **P1** — Commit or revert the 7 dirty files; document upstream-sync policy (how fork tracks mukul975).
- **P2** — Define explicit boundary vs claude-red (breadth vs depth) in README to prevent duplication; run `validate-skill.py` across all 817 and record a pass rate.
- **P3** — Add a lightweight quality/coverage report generated from `index.json`.
