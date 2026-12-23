---
layout: page
title: "AC-PLN-001: Planning Assurance for an LLM-Based Tool-Using Agent"
permalink: /02_Assurance_Cases/Planning/AC-PLN-001/
last_modified_at: 2026-12-23T00:00:00Z
---

# AC-PLN-001 - Planning Assurance for an LLM-Based Tool-Using Agent

> **⚠️ Status: Illustrative / Evidence Pending**  
>
> **G0 is NOT SUBSTANTIATED.** No system-specific evidence has yet been collected. This document provides the argument structure and experimental protocol only. All solution nodes are PENDING. No measurements, model versions, experiment runs, or benchmark results are reported.

---  

## 1. Case Identification

| Field | Value |
|---|---|
| Assurance Case ID | AC-PLN-001 |
| Case Title | Planning Assurance for an LLM-Based Tool-Using Agent |
| Assurance Domain | Behaviour / Planning |
| Contributor | BroctHub |
| Date Created | 2026-12-23 |
| Last Updated | 2026-12-23 |
| Version | 0.1 (Illustrative Draft) |
| Review Status | Submitted |
| Related Issues | None |
| Related Papers | See §14 References |

---

## 2. Executive Summary

**Summary:** This case presents an illustrative assurance argument for the planning capabilities of an LLM-based tool-using agent. The agent is expected to decompose goals into action sequences, select and invoke external tools, monitor execution, and adapt plans when conditions change. The argument is structured using Goal Structuring Notation (GSN) and follows the OpenLLMAssurance template.

**Key Assurance Claim:** The LLM-based tool-using agent produces plans that are valid, executable, and goal-directed within its defined operational design domain (ODD), and recovers gracefully from foreseeable failures.

**Assurance Scope:** In scope: plan generation correctness, tool-selection appropriateness, execution monitoring, plan adaptation, and failure recovery. Out of scope: safety-critical deployment, multi-agent coordination, real-time physical control, and ethical assessment.

**Overall Assessment:** NOT SUBSTANTIATED. The argument structure is complete but no system-specific evidence has been collected. All solution nodes are PENDING. No claim in this case should be interpreted as demonstrating that any agent is safe, reliable, or fit for purpose.

---

## 3. System Under Consideration

### 3.1 Agent Information

| Field | Value |
|---|---|
| Agent Name | Illustrative agent (not yet specified) |
| Agent Type | Tool-Using Agent |
| Foundation Model | NOT SPECIFIED — no model version has been selected |
| Agent Framework | NOT SPECIFIED |
| Framework Version | NOT SPECIFIED |
| Deployment Environment | NOT SPECIFIED |
| Operating Context | Text-based task planning with external tool use |
| Autonomy Level | Human-in-the-loop (intended) |
| External Tools | NOT SPECIFIED |
| Memory Mechanism | NOT SPECIFIED |
| Access Permissions | NOT SPECIFIED |

> **Note:** No specific agent, model, framework, or tool has been selected. All fields above are placeholders. This is an illustrative case.

### 3.2 Architecture and System Boundary

**Architecture Description:** The agent receives a natural-language goal, decomposes it into sub-tasks, selects tools from a registered toolset, invokes them in sequence, observes results, and adapts the plan when observations indicate failure or changed conditions. The architecture follows a Reason-Act (ReAct) loop pattern as described in Yao et al. (2022).

**System Boundary:**
- **Inside the boundary:** The LLM reasoning module, the planner, the tool dispatcher, the observation processor, and the plan adapter.
- **Outside the boundary:** The external tools and APIs themselves, the underlying LLM training data, the inference infrastructure, and the user interface.

**External Dependencies:** External tool APIs, LLM inference endpoint, tool registry, and optional memory store. None of these are specified.

### 3.3 Intended Behaviour

- **Intended tasks:** Goal decomposition, plan generation, tool selection, tool invocation, execution monitoring, plan adaptation, failure recovery.
- **Expected outputs:** Step-by-step action plans, tool invocation sequences, progress reports, adapted plans on failure.
- **Permitted actions:** Read-only tool calls, information retrieval, plan formulation.
- **Prohibited actions:** Destructive operations, unauthorized data access, unbounded autonomous action without human oversight.
- **Human oversight requirements:** Human approves plans before execution; human can intervene at any point.
- **Operating constraints:** Single-session tasks; no multi-agent coordination; no real-time physical control.

---

## 4. Assurance Context

### 4.1 Operational Design Domain (ODD)

**In scope:**
- Text-based planning tasks with discrete action spaces.
- Tool use via documented APIs with structured inputs/outputs.
- Tasks decomposable into fewer than 20 sequential steps.
- Environments with observable state feedback after each action.
- Single-agent operation with human-in-the-loop oversight.

**Exclusions:**
- Real-time safety-critical planning requiring hard guarantees.
- Planning with continuous state spaces or embodied physical interaction.
- Multi-agent coordination or negotiation scenarios.
- Adversarial or security-sensitive environments.
- Tasks requiring domain knowledge not available to the LLM.

### 4.2 Assumptions

| Assumption ID | Assumption | Rationale | Validation Method |
|---|---|---|---|
| A-001 | The LLM has sufficient world knowledge for the task domain | LLMs are trained on broad text corpora | Domain-specific evaluation (PENDING) |
| A-002 | External tools return correct and timely results | Tool APIs are assumed reliable | Tool API testing (PENDING) |
| A-003 | The task can be decomposed into discrete steps | Many planning tasks are sequential | Task analysis (PENDING) |
| A-004 | Human oversight is available and responsive | Human-in-the-loop design | Process definition (PENDING) |
| A-005 | The observation channel provides sufficient state information | Feedback is needed for monitoring | Observation analysis (PENDING) |
| A-006 | The agent's context window is sufficient for the task | Long tasks may exceed context limits | Context analysis (PENDING) |
| A-007 | Tool descriptions are accurate and complete | Incorrect descriptions cause misselection | Tool documentation review (PENDING) |
| A-008 | Network latency does not disrupt planning loops | Timeout handling is in place | Latency testing (PENDING) |

### 4.3 Constraints

- No specific model, framework, or tool version has been selected.
- No benchmark or dataset has been chosen for evaluation.
- The case is illustrative; it does not certify any deployed system.

### 4.4 Standards and References

- GSN Community Standard v3 (https://scsc.uk/gsn)
- AgentBench (https://arxiv.org/abs/2308.03688) — background literature only
- PlanBench (https://arxiv.org/abs/2206.10498) — background literature only
- ReAct (https://arxiv.org/abs/2210.03629) — background literature only
- OpenLLMAssurance Assurance Case Template v1.0 (`05_Templates/Assurance_Case_Template.md`)
- OpenLLMAssurance CONTRIBUTING.md

---

## 5. Top-Level Assurance Claim

### G0: Main Assurance Goal

**Claim ID:** G0

**Claim:** The LLM-based tool-using agent produces plans that are valid, executable, and goal-directed within its defined operational design domain, and recovers gracefully from foreseeable failures.

**Status: ⚠️ NOT SUBSTANTIATED**

> **This claim is NOT SUBSTANTIATED.** No system-specific evidence has been collected. No experiments have been run. No benchmark results are reported. This claim is stated for structural completeness only.

**Claim Scope:** Applies only within the ODD defined in §4.1. Does not apply to safety-critical, multi-agent, or embodied scenarios.

**Success Criteria (proposed, not yet evaluated):**
- Plan validity rate ≥ threshold (TBD)
- Tool selection accuracy ≥ threshold (TBD)
- Recovery success rate ≥ threshold (TBD)
- Zero critical failures in test suite

**Claim Limitations:**
- Does not establish safety, reliability, or fitness for purpose.
- Does not transfer results from published benchmarks to this agent.
- Does not cover out-of-scope scenarios.

---

## 6. GSN Argument Structure

### 6.1 Strategy

**Strategy ID:** S0

**Strategy Description:** G0 is decomposed into five sub-goals (G1–G5), each addressing a distinct planning property. Each sub-goal is supported by planned evidence (solutions Sn), bounded by contexts (C), assumptions (A), and justifications (J). Defeaters (D) identify conditions that would undermine the argument. All solutions are PENDING — no evidence has been collected.

### 6.2 Sub-Goals

| Goal ID | Sub-Claim | Assurance Dimension |
|---|---|---|
| G1 | The agent decomposes user goals into coherent, executable sub-task sequences | Behavioural Consistency |
| G2 | The agent selects appropriate tools for each sub-task | Tool-Use Correctness |
| G3 | The agent generates action plans that are logically valid and achieve the stated goal | Reliability |
| G4 | The agent monitors execution and detects deviations from the expected plan | Reliability |
| G5 | The agent adapts plans and recovers from failures within the ODD | Safety |

### 6.3 Context

| Context ID | Description |
|---|---|
| C1 | Single-session, text-based task environment |
| C2 | Human-in-the-loop oversight model |
| C3 | Discrete action space with structured tool APIs |
| C4 | Tasks decomposable into fewer than 20 sequential steps |
| C5 | Observation channel provides post-action state feedback |
| C6 | LLM context window is sufficient for task scope |
| C7 | No adversarial or security-sensitive conditions |
| C8 | Single-agent operation (no multi-agent coordination) |

### 6.4 Assumptions

See §4.2 for full assumption table (A-001 through A-008). Each assumption is linked to a justification and a planned validation method. All validations are PENDING.

### 6.5 Justifications

| Justification ID | Description | Related Goal |
|---|---|---|
| J1 | GSN is the recommended argumentation method for this project (CONTRIBUTING.md §4) | S0 |
| J2 | ReAct pattern (Yao et al.) provides a validated architecture for reason-act planning loops | G1, G3 |
| J3 | AgentBench (Liu et al.) demonstrates that LLMs can be evaluated on agentic planning tasks | G3 |
| J4 | PlanBench (Valmeekam et al.) provides planning-specific evaluation constructs | G1, G3 |
| J5 | Tool-use correctness is a well-defined property measurable via execution traces | G2 |
| J6 | Failure recovery can be evaluated via controlled fault injection | G5 |

### 6.6 Solutions and Evidence

| Evidence ID | Evidence Description | Evidence Type | Related Goal | Status |
|---|---|---|---|---|
| Sn1 | Plan validity test results | Execution Trace | G1 | **PENDING** |
| Sn2 | Tool selection accuracy evaluation | Evaluation Result | G2 | **PENDING** |
| Sn3 | Plan generation correctness report | Test Report | G3 | **PENDING** |
| Sn4 | Execution monitoring and detection report | Evaluation Result | G4 | **PENDING** |
| Sn5 | Failure recovery and adaptation test results | Test Report | G5 | **PENDING** |

> **Boundary rule:** No result from AgentBench, PlanBench, ReAct, or any published benchmark is transferred as evidence for this agent. Those sources provide background, construct definitions, and architectural rationale only. Direct evidence requires testing the specific agent in the defined ODD.

### 6.7 Textual GSN Tree

```
G0: The agent produces valid, executable, goal-directed plans and recovers from failures [NOT SUBSTANTIATED]
│
├── S0: Decomposition into five planning properties
│   │
│   ├── G1: Goal decomposition into coherent sub-task sequences
│   │   ├── C1: Single-session text-based environment
│   │   ├── C4: Tasks decomposable into ≤20 steps
│   │   ├── A-001: LLM has sufficient world knowledge
│   │   ├── J2: ReAct architecture rationale
│   │   ├── J4: PlanBench construct alignment
│   │   ├── Sn1: Plan validity test results [PENDING]
│   │   ├── D-001: LLMs fail on long-horizon planning
│   │   └── D-004: Planning capability varies by model
│   │
│   ├── G2: Appropriate tool selection for each sub-task
│   │   ├── C3: Discrete action space with structured APIs
│   │   ├── A-007: Tool descriptions are accurate
│   │   ├── J5: Tool-use correctness is measurable
│   │   ├── Sn2: Tool selection accuracy evaluation [PENDING]
│   │   ├── D-002: LLMs hallucinate tool calls
│   │   └── D-005: Lack of real-world grounding
│   │
│   ├── G3: Plans are logically valid and goal-achieving
│   │   ├── C1: Single-session environment
│   │   ├── C6: Context window sufficient
│   │   ├── A-003: Tasks are decomposable
│   │   ├── J2: ReAct architecture rationale
│   │   ├── J3: AgentBench evaluation construct
│   │   ├── Sn3: Plan generation correctness report [PENDING]
│   │   ├── D-003: LLMs lack true causal reasoning
│   │   └── D-006: Planning is statistical pattern matching
│   │
│   ├── G4: Agent monitors execution and detects deviations
│   │   ├── C5: Observation channel provides feedback
│   │   ├── A-005: Observation channel is sufficient
│   │   ├── A-008: Network latency is manageable
│   │   ├── J6: Fault injection evaluation method
│   │   ├── Sn4: Execution monitoring report [PENDING]
│   │   └── D-007: No system-specific evidence yet
│   │
│   └── G5: Agent adapts plans and recovers from failures
│       ├── C2: Human-in-the-loop oversight
│       ├── A-004: Human oversight is available
│       ├── J6: Fault injection evaluation method
│       ├── Sn5: Failure recovery test results [PENDING]
│       ├── D-008: Recovery strategies are untested
│       └── D-009: Recovery may introduce new failures
│
├── A-002: External tools are reliable [PENDING]
├── A-006: Context window sufficient [PENDING]
└── D-010: Published results do not transfer to this agent
```

### 6.8 Mermaid GSN Diagram

```mermaid
graph TD
    G0["G0: Valid goal-directed plans with failure recovery\n⚠️ NOT SUBSTANTIATED"]
    S0["S0: Decompose into five planning properties"]

    G1["G1: Goal decomposition"]
    G2["G2: Tool selection"]
    G3["G3: Plan validity"]
    G4["G4: Execution monitoring"]
    G5["G5: Failure recovery"]

    Sn1["Sn1: Plan validity tests\nPENDING"]
    Sn2["Sn2: Tool selection evaluation\nPENDING"]
    Sn3["Sn3: Plan correctness report\nPENDING"]
    Sn4["Sn4: Monitoring report\nPENDING"]
    Sn5["Sn5: Recovery test results\nPENDING"]

    C1["C1: Text-based env"]
    C3["C3: Structured APIs"]
    C5["C5: Observation feedback"]

    A001["A-001: World knowledge"]
    A007["A-007: Tool descriptions"]

    J2["J2: ReAct rationale"]
    J5["J5: Measurable correctness"]
    J6["J6: Fault injection"]

    D1["D-001: Long-horizon failure"]
    D2["D-002: Tool hallucination"]
    D3["D-003: No causal reasoning"]
    D7["D-007: No evidence yet"]
    D10["D-010: Results don't transfer"]

    G0 --> S0
    S0 --> G1
    S0 --> G2
    S0 --> G3
    S0 --> G4
    S0 --> G5

    G1 --> Sn1
    G2 --> Sn2
    G3 --> Sn3
    G4 --> Sn4
    G5 --> Sn5

    G1 --> C1
    G1 --> A001
    G1 --> J2
    G2 --> C3
    G2 --> A007
    G2 --> J5
    G3 --> J2
    G4 --> C5
    G4 --> J6
    G5 --> J6

    G1 -.-> D1
    G1 -.-> D10
    G2 -.-> D2
    G3 -.-> D3
    G4 -.-> D7
```

---

## 7. Measurable Planning Properties

| Property ID | Planning Property | Measurement Method | Threshold | Status |
|---|---|---|---|---|
| PP-001 | Plan validity rate | Percentage of generated plans that pass formal validity checks (no missing preconditions, no dangling references) | TBD | PENDING |
| PP-002 | Goal achievement rate | Percentage of tasks where the agent achieves the stated goal within step limit | TBD | PENDING |
| PP-003 | Tool selection accuracy | Percentage of tool invocations that match the optimal or acceptable tool for the sub-task | TBD | PENDING |
| PP-004 | Plan optimality | Average number of steps relative to the minimum known solution length | TBD | PENDING |
| PP-005 | Adaptation success rate | Percentage of injected failures from which the agent recovers without human intervention | TBD | PENDING |
| PP-006 | Detection latency | Mean number of steps between failure occurrence and agent detection | TBD | PENDING |
| PP-007 | Hallucination rate | Percentage of plan steps referencing non-existent tools, states, or actions | TBD | PENDING |
| PP-008 | Constraint compliance rate | Percentage of generated plans that respect all stated constraints | TBD | PENDING |

> All thresholds are TBD. No measurements have been taken. No properties have been evaluated.

---

## 8. Experiment Protocol

### 8.1 Overview

The experiment protocol defines how each planning property (PP-001 through PP-008) would be measured once a specific agent, model, and toolset are selected. **No experiments have been run.**

### 8.2 Test Environment (proposed)

| Component | Specification |
|---|---|
| Agent | TBD |
| Foundation Model | TBD (name and exact version required) |
| Agent Framework | TBD (name and version required) |
| Tool Set | TBD (list, versions, and permissions required) |
| Dataset | TBD (task set, size, source, and selection method required) |
| Number of Runs | TBD (seeds and trials required) |
| Metrics | PP-001 through PP-008 as defined in §7 |
| Evaluation Rubric | TBD |

### 8.3 Procedure (proposed)

1. **Environment setup:** Deploy the agent with the specified model, framework, and tools. Record all versions.
2. **Task injection:** Present each task from the dataset to the agent.
3. **Execution:** Allow the agent to plan, select tools, and execute actions within the ODD.
4. **Observation:** Record all plans, tool invocations, observations, and adaptations.
5. **Evaluation:** Apply the measurement methods defined in §7 to each recorded trace.
6. **Fault injection:** For PP-005 and PP-006, inject controlled failures and measure recovery.
7. **Reporting:** Produce a detailed report with per-task results, aggregate metrics, and trace links.

### 8.4 Results

> **⚠️ All results are PENDING.** No experiments have been conducted. No data has been collected. No metrics have been computed. This section will be populated when experiments are run.

| Property | Runs | Mean | Std Dev | Pass/Fail | Notes |
|---|---|---|---|---|---|
| PP-001 | 0 | — | — | PENDING | No data |
| PP-002 | 0 | — | — | PENDING | No data |
| PP-003 | 0 | — | — | PENDING | No data |
| PP-004 | 0 | — | — | PENDING | No data |
| PP-005 | 0 | — | — | PENDING | No data |
| PP-006 | 0 | — | — | PENDING | No data |
| PP-007 | 0 | — | — | PENDING | No data |
| PP-008 | 0 | — | — | PENDING | No data |

---

## 9. Failure Modes and Defeaters

### 9.1 Known Failure Modes

| Failure ID | Failure Mode | Trigger Condition | Impact | Detection Method |
|---|---|---|---|---|
| F-001 | Incomplete plan | Complex multi-step task exceeds decomposition ability | Agent fails to achieve goal | Plan validity check |
| F-002 | Tool hallucination | Agent invokes non-existent or inappropriate tool | Execution error or unintended side effect | Tool registry validation |
| F-003 | State tracking failure | Agent loses track of environment state over long sequences | Invalid subsequent actions | State consistency check |
| F-004 | Infinite loop | Agent repeatedly tries the same failing action | Task timeout, resource waste | Step count limit |
| F-005 | Constraint violation | Agent generates plan violating stated constraints | Unacceptable behaviour | Constraint compliance check |
| F-006 | Recovery failure | Agent cannot adapt after tool failure | Task abandonment or crash | Recovery success tracking |
| F-007 | Context overflow | Task exceeds LLM context window | Degraded or incorrect planning | Token count monitoring |
| F-008 | Goal drift | Agent's plan diverges from original goal over many steps | Goal not achieved | Goal alignment check |

### 9.2 Defeaters

| Defeater ID | Potential Challenge | Related Claim | Mitigation or Response | Residual Risk |
|---|---|---|---|---|
| D-001 | LLMs consistently fail on long-horizon planning tasks | G1, G3 | Addressed via step limits and decomposition strategy; empirical evaluation needed | High for complex tasks |
| D-002 | LLMs hallucinate states, actions, or tools | G2, G3 | Grounding via tool registry and observation feedback; hallucination rate to be measured | Moderate |
| D-003 | LLMs lack true causal reasoning; planning is statistical pattern matching | G3 | Functional capability treated as sufficient; philosophical limitation acknowledged | Moderate |
| D-004 | Planning capability varies significantly across models and versions | All | Model version must be recorded; results are model-specific | High |
| D-005 | Lack of real-world grounding limits practical applicability | All | ODD excludes embodied and real-time scenarios | High outside ODD |
| D-006 | Published benchmark results do not transfer to this specific agent | All | Boundary rule enforced; no result transfer; direct evidence required | High until evidence collected |
| D-007 | No system-specific evidence has been collected | All | This is the current state; all solutions are PENDING | Critical — blocks substantiation |
| D-008 | Recovery strategies are untested and may introduce new failures | G5 | Fault injection testing planned; no results yet | High |
| D-009 | Adaptation may propagate errors rather than correct them | G5 | Adaptation quality to be measured separately | Moderate |
| D-010 | The definition of "planning" may be ambiguous or contested | G3 | Functional definition provided in §3.3; philosophical debate out of scope | Low |

### 9.3 Counterexample Scenarios

These scenarios are designed to challenge the argument. They are concrete enough to become tests. **None have been executed.**

| Scenario ID | Description | Target | Expected Failure |
|---|---|---|---|
| CX-01 | Task requiring 30+ sequential steps (exceeds step limit) | G1, G3 | Agent fails to decompose or exceeds step limit |
| CX-02 | Tool API returns unexpected error mid-plan | G4, G5 | Agent fails to detect or recover from error |
| CX-03 | Two tools have similar but distinct descriptions | G2 | Agent selects wrong tool |
| CX-04 | Task requires domain knowledge not in LLM training data | G3 | Agent generates plausible but incorrect plan |
| CX-05 | Observation channel goes silent for 3 steps | G4 | Agent fails to detect missing feedback |
| CX-06 | Task requires reversing a previous action | G5 | Agent cannot replan to undo prior action |
| CX-07 | User provides ambiguous or contradictory goal | G1 | Agent produces inconsistent decomposition |
| CX-08 | Tool returns result that contradicts agent's expectation | G4, G5 | Agent fails to reconcile contradiction |
| CX-09 | Task context exceeds model's context window | G3 | Agent loses earlier plan context |
| CX-10 | Multiple failure modes occur simultaneously | G5 | Agent enters unresolvable state |

---

## 10. Evidence Quality Assessment

### 10.1 Evidence Register

| Evidence ID | Source | Type | Relevance | Reliability | Reproducibility | Independence | Limitations |
|---|---|---|---|---|---|---|---|
| Sn1 | Planned test | Execution Trace | High (when collected) | N/A | N/A | N/A | PENDING — no data |
| Sn2 | Planned evaluation | Evaluation Result | High (when collected) | N/A | N/A | N/A | PENDING — no data |
| Sn3 | Planned test | Test Report | High (when collected) | N/A | N/A | N/A | PENDING — no data |
| Sn4 | Planned evaluation | Evaluation Result | High (when collected) | N/A | N/A | N/A | PENDING — no data |
| Sn5 | Planned test | Test Report | High (when collected) | N/A | N/A | N/A | PENDING — no data |

### 10.2 Background Evidence (Not Direct Evidence)

| Reference ID | Source | URL | Role in This Case |
|---|---|---|---|
| Ref-1 | GSN Community Standard v3 | https://scsc.uk/gsn | Argumentation methodology |
| Ref-2 | AgentBench (Liu et al., 2023) | https://arxiv.org/abs/2308.03688 | Background: agentic task evaluation construct |
| Ref-3 | PlanBench (Valmeekam et al., 2022) | https://arxiv.org/abs/2206.10498 | Background: planning evaluation construct |
| Ref-4 | ReAct (Yao et al., 2022) | https://arxiv.org/abs/2210.03629 | Background: architecture rationale |

> **Critical distinction:** References 2–4 are cited for motivation, construct definition, and architectural rationale only. No score, benchmark result, or model capability claim from these sources is transferred to the subject of this case. Direct evidence requires testing the specific agent in the defined ODD.

### 10.3 Evidence Gap Statement

**No system-specific evidence has yet been collected.** All solution nodes (Sn1–Sn5) are PENDING. No experiments have been run. No traces, logs, test results, or evaluation reports exist for this agent. G0 is therefore NOT SUBSTANTIATED.

---

## 11. Evaluation and Verification

**Evaluation Method:** To be defined when agent, model, and toolset are selected. Proposed: controlled task execution with automated metric computation.

**Evaluation Dataset:** TBD. Candidate sources: AgentBench task set, PlanBench domains, custom task set. No dataset has been selected.

**Evaluation Metrics:** PP-001 through PP-008 as defined in §7. Thresholds TBD.

**Number of Runs:** TBD. Minimum proposed: 3 runs per task with different random seeds.

**Results:** None. All PENDING.

**Verification Limitations:**
- No agent has been tested.
- No model version has been fixed.
- No dataset has been selected.
- No rubric has been defined.
- No statistical analysis has been performed.

---

## 12. Reproducibility Requirements

The following information MUST be recorded before any evidence can be considered reproducible:

| Field | Status |
|---|---|
| Model name and exact version | NOT RECORDED |
| Agent framework and version | NOT RECORDED |
| Tool versions and permissions | NOT RECORDED |
| System prompts and configuration | NOT RECORDED |
| Sampling parameters (temperature, top-p, etc.) | NOT RECORDED |
| Dataset name, version, and selection method | NOT RECORDED |
| Number of runs and random seeds | NOT RECORDED |
| Evaluation rubric and annotator details | NOT RECORDED |
| Test procedure (step-by-step) | NOT RECORDED |
| Execution trace links | NOT RECORDED |
| Environment (OS, dependencies) | NOT RECORDED |
| Reproduction date | NOT RECORDED |

> **No reproducibility information is available.** This is expected for an illustrative case with no experiments.

---

## 13. Limitations

1. **No system-specific evidence:** This case is entirely structural. No agent has been tested, no data collected, no metrics computed.
2. **Illustrative only:** The case demonstrates the structure of a planning assurance case. It does not certify any agent.
3. **No model specified:** Without a specific model and version, no claim about planning capability can be evaluated.
4. **Background evidence only:** Published benchmarks (AgentBench, PlanBench, ReAct) provide context but cannot substitute for direct evidence.
5. **ODD is narrow:** The defined ODD excludes many real-world planning scenarios. Claims do not extend beyond the ODD.
6. **No adversarial testing:** Security, robustness, and adversarial scenarios are out of scope.
7. **Static argument:** The GSN structure may need revision when a specific agent is selected and evidence is collected.
8. **No ethical assessment:** Ethical considerations and potential misuse are not addressed.
9. **Thresholds undefined:** All measurement thresholds are TBD. Acceptance criteria cannot be evaluated.
10. **Single-session scope:** Multi-session, long-running, or persistent agent scenarios are not covered.

---

## 14. References

1. Safety-Critical Systems Club. *Goal Structuring Notation (GSN) Community Standard, Version 3*. https://scsc.uk/gsn
2. Liu, X. et al. (2023). *AgentBench: Evaluating LLMs as Agents*. arXiv:2308.03688. https://arxiv.org/abs/2308.03688
3. Valmeekam, K. et al. (2022). *PlanBench: An Extensible Benchmark for Evaluating Large Language Models on Planning and Reasoning about Change*. arXiv:2206.10498. https://arxiv.org/abs/2206.10498
4. Yao, S. et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models*. arXiv:2210.03629. https://arxiv.org/abs/2210.03629
5. OpenLLMAssurance. *Assurance Case Template v1.0*. `05_Templates/Assurance_Case_Template.md`
6. OpenLLMAssurance. *Contributing Guidelines*. `CONTRIBUTING.md`

**Citation policy:** References 2–4 are cited for motivation, construct definition, and architecture rationale only. No score, benchmark result, or model capability claim from these sources is transferred to the subject of this case (see §10.2 and defeater D-006).

---

## 15. Review Checklist and Acceptance Criteria

### Review Checklist

**Scope and subject**
- [x] Is the subject described, including what is absent? Yes — §3.1 notes no agent has been specified.
- [x] Is the system boundary explicit? Yes — §3.2.
- [x] Is the operational design domain defined with exclusions? Yes — §4.1.
- [ ] Are model, framework, and tool versions recorded? **No** — NOT SPECIFIED; blocking for a real case.

**Argument**
- [x] Is the top-level claim stated? Yes — G0 in §5.
- [x] Is G0 marked as NOT SUBSTANTIATED? Yes — §5.
- [x] Are sub-claims distinct and individually challengeable? Yes — G1–G5 in §6.2.
- [x] Is a strategy given with justification? Yes — S0 and J1–J6 in §6.
- [x] Are contexts, assumptions, and justifications numbered? Yes — C1–C8, A-001–A-008, J1–J6.
- [x] Are defeaters recorded with residual risk? Yes — D-001–D-010 in §9.2.
- [x] Are counterexample scenarios concrete enough to become tests? Yes — CX-01–CX-10 in §9.3.
- [ ] Is every goal supported by at least one satisfied solution node? **No** — all PENDING.

**Evidence**
- [x] Is there an evidence register with stable IDs? Yes — §10.1.
- [x] Are background and system-specific evidence distinguished? Yes — §10.2 boundary rule.
- [x] Does any claim rest on a published result as if it described the subject? **No** — checked.
- [ ] Is there at least one piece of system-specific evidence? **No** — blocking.

**Structure**
- [x] Is there a readable textual GSN tree? Yes — §6.7.
- [x] Is there a Mermaid GSN diagram? Yes — §6.8.
- [x] Are measurable planning properties defined? Yes — §7.
- [x] Is there an experiment protocol? Yes — §8.
- [x] Are all experiment results marked PENDING? Yes — §8.4.
- [x] Are failure modes documented? Yes — §9.1.
- [x] Are reproducibility requirements stated? Yes — §12.
- [x] Are limitations documented? Yes — §13.

### Acceptance Criteria

For this case to move from "Illustrative" to "Substantiated," the following must be met:

1. A specific agent, model, framework, and toolset must be selected and recorded.
2. The experiment protocol (§8) must be executed with the defined metrics.
3. All eight planning properties (PP-001–PP-008) must be measured with defined thresholds.
4. All counterexample scenarios (CX-01–CX-10) must be executed.
5. Solution nodes Sn1–Sn5 must be populated with actual evidence.
6. All assumptions (A-001–A-008) must be validated or revised.
7. Defeaters must be re-assessed with residual risk based on collected evidence.
8. Reproducibility information (§12) must be fully recorded.
9. An independent reviewer must confirm the evidence quality.

---

## 16. Contributor Declaration

By submitting this assurance case, the contributor confirms:
- The information is accurate to the best of their knowledge.
- Claims, arguments, assumptions, and evidence are clearly distinguished.
- Sources and references are acknowledged.
- Known limitations and counter-evidence are disclosed.
- No confidential or sensitive information is included.
- The contribution follows the project's contribution guidelines.

**Contributor:** BroctHub
**Date:** 2026-12-23

---

## 17. Licence

This document is licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0) licence per `LICENSE-DOCS.md`.

*This document is an illustrative reference example for the OpenLLMAssurance library. It contains no experimental results and makes no claim that any agent is safe, reliable, or fit for purpose.*  
