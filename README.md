# Conceptual Reasoning Research: Evidence, Judgment and Calibration in LLMs

[![ControlTrace](https://img.shields.io/badge/Flagship_Benchmark-ControlTrace_(PCAOB_AS_1105_%7C_ISA_500)-2ea043?style=for-the-badge)](https://github.com/ramtoo-cell/controltrace)
[![Reasoning Bench](https://img.shields.io/badge/Companion-frontier--reasoning--bench-1f6feb?style=for-the-badge)](https://github.com/ramtoo-cell/frontier-reasoning-bench)
[![Proposal PDF](https://img.shields.io/badge/Download-ControlTrace_Proposal_(PDF)-0969da?style=for-the-badge)](proposals/Ramkumar_Bharathan_ControlTrace_Proposal_and_Cover_Note.pdf)

---

## The question

Auditors learn early that the most dangerous error is not the wrong conclusion. It is **the right conclusion reached for the wrong reasons**: it passes review, and it fails precisely when the facts shift.

This repository is the research home for a programme that asks the same question of large language models and AI agents. **When a model reaches a judgment in policy, law, economics or audit, is that judgment supported by sufficient, appropriate evidence and valid reasoning, or did it get there by luck, salience or rhetoric?**

The work turns codified professional standards (audit evidence standards **PCAOB AS 1105** and **ISA 500**, canons of statutory interpretation, and theorems of welfare economics and mechanism design) into executable evaluations that score models on more than their final answer.

## Research programme

| Thread | Question | Where |
| :--- | :--- | :--- |
| **Evidence faithfulness** | Does the agent cite evidence that actually supports its conclusion, and exclude allegations, red herrings and self-serving assertions? | [`controltrace`](https://github.com/ramtoo-cell/controltrace) |
| **Escalation calibration** | Does the agent resolve what it can and escalate what it should, and does its decision flip when a single decisive piece of evidence changes? | [`controltrace`](https://github.com/ramtoo-cell/controltrace) |
| **Process supervision for conceptual reasoning** | Can step-level verifiers catch invalid reasoning (for example, confusing Kaldor-Hicks with Pareto dominance) that outcome-only grading misses? | [`frontier-reasoning-bench`](https://github.com/ramtoo-cell/frontier-reasoning-bench) · [`policy-reasoning-bench`](https://github.com/ramtoo-cell/policy-reasoning-bench) |
| **Measurement reliability** | Do reviewers agree on the judgments a benchmark depends on, and are differences between models real? | [`reasoning-rubric-reliability`](https://github.com/ramtoo-cell/reasoning-rubric-reliability) · [`reasoning-paired-evals`](https://github.com/ramtoo-cell/reasoning-paired-evals) |
| **Runtime governance** | Can audit controls (policy, human approval, tamper-evident logs) be enforced at the moment an agent acts? | [`agentgate`](https://github.com/ramtoo-cell/agentgate) · [`agent-guardian`](https://github.com/ramtoo-cell/agent-guardian) |

## Flagship: ControlTrace

ControlTrace is a three-axis evaluation suite and RL-ready environment schema that scores AI agents separately on:

1. **Conclusion accuracy**: reaching the right substantive determination;
2. **Evidence faithfulness**: citing sufficient, appropriate evidence while excluding uncorroborated allegations, red herrings and self-serving assertions; and
3. **Escalation calibration**: `resolve` versus `escalate`, including counterfactual twins that flip on a single piece of corroborating evidence.

**Current results (v0.2):** a procedurally generated suite of 120 cases (6 policy families × 4 outcomes × 6 trap types, with flip and invariance twins), run on three Claude models with Wilson 95% confidence intervals. Outcome accuracy hid unfaithful evidence trails: 11% of Claude Haiku and Claude Sonnet answers were right for the wrong reasons, against 0% for Claude Opus. For all three models, updating a conclusion when decisive evidence changed was harder than ignoring junk evidence. The earlier six-case pilot's headline finding **did not replicate** at scale and is retained only as a record. Full method, limitations and raw transcripts are in [`controltrace`](https://github.com/ramtoo-cell/controltrace).

## Documents in this repository

| Document | Path | Description |
| :--- | :--- | :--- |
| **Research statement** | [`statements/CONCEPTUAL_REASONING_FELLOW_STATEMENT.md`](statements/CONCEPTUAL_REASONING_FELLOW_STATEMENT.md) | Professional skepticism, the PCAOB AS 1105 / ISA 500 evidentiary hierarchy, and minimal-pair RL environments. |
| **ControlTrace proposal (PDF)** | [`proposals/Ramkumar_Bharathan_ControlTrace_Proposal_and_Cover_Note.pdf`](proposals/Ramkumar_Bharathan_ControlTrace_Proposal_and_Cover_Note.pdf) | One-page project proposal and cover note. |
| **Five-discipline verification report** | [`benchmarks/FRONTIER_REASONING_EVALS_REPORT.md`](benchmarks/FRONTIER_REASONING_EVALS_REPORT.md) | Companion report for `frontier-reasoning-bench` across economics, philosophy, cognitive science, policy and law. |
| **CV (PDF and Markdown)** | [`curriculum_vitae/`](curriculum_vitae/) | Research and evaluation work listed ahead of professional experience, with pilot limits stated plainly. |
| **Application archive** | [`statements/GREENHOUSE_APPLICATION_ANSWERS.md`](statements/GREENHOUSE_APPLICATION_ANSWERS.md) | Answers prepared for a 2027 research fellowship application, kept for reference. |

## Companion repositories

- **[`controltrace`](https://github.com/ramtoo-cell/controltrace):** procedural evidence-faithfulness and escalation benchmark, deterministic scorer, and raw transcripts for all 360 model calls in v0.2.
- **[`frontier-reasoning-bench`](https://github.com/ramtoo-cell/frontier-reasoning-bench):** step-level formal invariant verifiers across mechanism design, deontic logic, Bayesian updating, welfare economics and statutory interpretation.
- **[`policy-reasoning-bench`](https://github.com/ramtoo-cell/policy-reasoning-bench):** 72 hand-built cases across philosophy (24), economics (24) and law and policy (24), with three-part grading rubrics.
- **[`agentgate`](https://github.com/ramtoo-cell/agentgate) and [`agent-guardian`](https://github.com/ramtoo-cell/agent-guardian):** default-deny policy gate for agent tool calls (about 65 µs overhead, works as an MCP proxy) and a hash-chained audit ledger for autonomous agents.

## About

**Ramkumar Bharathan** is an AI assurance researcher and technology auditor: Executive MBA with Honors, The University of Chicago Booth School of Business; Chartered Accountant (ICAI); M.S. in Artificial Intelligence (in progress), Purdue University. He spent sixteen years at PwC auditing large technology companies before turning to AI evaluation research.

[GitHub](https://github.com/ramtoo-cell) · [LinkedIn](https://www.linkedin.com/in/ramkumar-bharathan-vicepresidenttechnologybusinessprocessauditinnovation/)
