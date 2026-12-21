# Hi, I'm Progress-hjp

I build practical, evidence-minded tools for AI agents — small enough to
inspect, tested against failure modes, and explicit about their limits.

## Featured projects

### [TraceResearch](https://github.com/Progress-hjp/trace-research)

**An evidence-first research agent loop: plan → draft → audit → repair.**
A source-grounded Python agent that wraps an OpenAI-compatible model in a
deterministic CiteGuard gate. Rejected drafts receive structured findings and
are revised within a bounded budget; a passing report carries its citations,
quotes, audit, and attempt history. Includes a four-case evaluation harness
with a reproducible scripted baseline and live-endpoint reporting for gate
pass rate, repair behavior, token usage, and timing.

`53 tests` · `evaluation harness` · `bounded revisions` · `offline WHO demo` · `MIT`

[![TraceResearch CI](https://github.com/Progress-hjp/trace-research/actions/workflows/ci.yml/badge.svg)](https://github.com/Progress-hjp/trace-research/actions/workflows/ci.yml)
[Repository](https://github.com/Progress-hjp/trace-research) ·
[Demo run](https://github.com/Progress-hjp/trace-research/tree/main/examples/who-activity-run) ·
[v1.1.0 release](https://github.com/Progress-hjp/trace-research/releases/tag/v1.1.0)

[![TraceResearch demo](https://raw.githubusercontent.com/Progress-hjp/trace-research/main/docs/demo-poster.png)](https://github.com/Progress-hjp/trace-research)

### [CiteGuard](https://github.com/Progress-hjp/citeguard)

**Evidence integrity for AI-written research.** A portable Agent Skill plus a
zero-dependency offline Python CLI that checks claim reports against frozen
source snapshots: citation coverage, exact contiguous quotes, support labels,
and deterministic SHA-256 fingerprinted audits.

`19 finding codes` · `38 tests` · `13 seeded-defect cases` · `MIT`

[![CiteGuard CI](https://github.com/Progress-hjp/citeguard/actions/workflows/ci.yml/badge.svg)](https://github.com/Progress-hjp/citeguard/actions/workflows/ci.yml)
[Repository](https://github.com/Progress-hjp/citeguard) ·
[Real-source example](https://github.com/Progress-hjp/citeguard/tree/main/examples/who-physical-activity) ·
[v1.1.0 release](https://github.com/Progress-hjp/citeguard/releases/tag/v1.1.0)

[![CiteGuard demo](https://raw.githubusercontent.com/Progress-hjp/citeguard/main/docs/demo-poster.png)](https://github.com/Progress-hjp/citeguard)

### [SkillCheck](https://github.com/Progress-hjp/skillcheck)

**Lint Agent Skills before an agent trusts them.** An offline Python CLI and
composite GitHub Action that validate portable `SKILL.md` metadata, description
constraints, local resource references, and body-length guidance. It also flags
five risky script patterns for human review without executing reviewed code.

`46 tests` · `strict-clean example` · `GitHub Action` · `MIT`

[![SkillCheck CI](https://github.com/Progress-hjp/skillcheck/actions/workflows/ci.yml/badge.svg)](https://github.com/Progress-hjp/skillcheck/actions/workflows/ci.yml)
[Repository](https://github.com/Progress-hjp/skillcheck) ·
[Usage guide](https://github.com/Progress-hjp/skillcheck#use-it-as-a-github-action) ·
[v1.0.0 release](https://github.com/Progress-hjp/skillcheck/releases/tag/v1.0.0)

## What I care about

- **Evidence over assertion.** Make the path from a claim to its source
  inspectable and reproducible.
- **Explicit trust boundaries.** Deterministic checks should not pretend to
  replace judgment; document what a green check does *not* prove.
- **Useful developer tools.** Small CLIs, real tests, CI across Python versions,
  clear exit codes, and documentation that is easy to act on.

## 中文简介

我专注于为 AI Agent 构建可信、可检验的工程工具。目前开源了三个互补的项目：
[TraceResearch](https://github.com/Progress-hjp/trace-research)（计划→起草→审计→修复的
端到端研究 Agent）、[CiteGuard](https://github.com/Progress-hjp/citeguard)（研究报告引用
与证据完整性校验 Agent Skill + 离线 CLI）和
[SkillCheck](https://github.com/Progress-hjp/skillcheck)（Agent Skill 质量检查器 +
GitHub Action）。三者均采用 MIT 许可证，强调离线可复现、明确的能力边界、自动化测试
与清晰的文档。

## Feedback

Thoughtful issues and suggestions are welcome in any repository.
