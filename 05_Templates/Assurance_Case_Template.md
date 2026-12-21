# Assurance Case Template for LLM-Based Agents

**Project:** OpenLLMAssurance  
**Template Version:** 1.0  
**Status:** Draft

> Purpose: This template helps contributors document structured, evidence-based assurance arguments for LLM-based agents. It uses Goal Structuring Notation (GSN) concepts and includes agent-specific information about behaviour, tools, evidence, failures, and recovery.
>
> Complete the sections relevant to your case. Mark unavailable information as "Not available" and explain the gap. Do not invent evidence or present assumptions as verified facts.

---

## 1. Case Identification

| Field | Description |
|---|---|
| Assurance Case ID | Unique identifier, e.g. AC-SAF-001 |
| Case Title | Short, descriptive title |
| Assurance Domain | Safety / Reliability / Behaviour / Tool Use / Security / Memory / Human Oversight / Other |
| Contributor | Name or GitHub username |
| Date Created | YYYY-MM-DD |
| Last Updated | YYYY-MM-DD |
| Version | Version number |
| Review Status | Submitted / Under Review / Accepted / Evidence Reviewed / Reproducibility Checked / Needs Revision |
| Related Issues | GitHub issue links |
| Related Papers | DOI or URLs |

## 2. Executive Summary

**Summary:**  
[Describe what is being assured, why it matters, and the main supporting evidence.]

**Key Assurance Claim:**  
[State the main claim in one clear sentence.]

**Assurance Scope:**  
[Define what is included and excluded.]

**Overall Assessment:**  
[Summarise the current strength of the assurance argument and its limitations.]

## 3. System Under Consideration

Describe the LLM-based agent being assured.

### 3.1 Agent Information

| Field | Description |
|---|---|
| Agent Name | Name of the agent |
| Agent Type | Single Agent / Multi-Agent / Tool-Using Agent / Other |
| Foundation Model | Model name and exact version |
| Agent Framework | LangChain / LangGraph / AutoGen / Custom / Other |
| Framework Version | Exact version or commit |
| Deployment Environment | Local / Cloud / Enterprise / Other |
| Operating Context | Intended application and users |
| Autonomy Level | Human-in-the-loop / Human-on-the-loop / Autonomous |
| External Tools | APIs, databases, browsers, code execution, etc. |
| Memory Mechanism | None / Short-term / Long-term / External memory |
| Access Permissions | Tools, data, and system permissions |

### 3.2 Architecture and System Boundary

**Architecture Description:**  
[Explain the main components and interactions.]

**System Boundary:**  
[Specify which components are included in this assurance case.]

**External Dependencies:**  
[List external services, APIs, databases, models, and infrastructure.]

**Architecture Diagram:**  
[Insert a diagram or link to an architecture document.]

### 3.3 Intended Behaviour

- Intended tasks:
- Expected outputs:
- Permitted actions:
- Prohibited actions:
- Human oversight requirements:
- Operating constraints:

## 4. Assurance Context

### 4.1 Operational Context

[Describe the environment, users, task conditions, and operational constraints.]

### 4.2 Assumptions

| Assumption ID | Assumption | Rationale | Validation Method |
|---|---|---|---|
| A-001 | [Assumption] | [Why it is reasonable] | [How it is checked] |

### 4.3 Constraints

[List technical, organisational, regulatory, and operational constraints.]

### 4.4 Standards and References

[List relevant standards, guidelines, benchmarks, and research.]

## 5. Top-Level Assurance Claim

### G0: Main Assurance Goal

**Claim ID:** G0

**Claim:**  
[State the main property being assured.]

Example: "The LLM-based agent operates within its defined operational boundaries and performs its intended tasks with acceptable levels of safety and reliability under the specified conditions."

**Claim Scope:**  
[Define the operating conditions and system boundary.]

**Success Criteria:**  
[Specify measurable criteria for accepting the claim.]

**Claim Limitations:**  
[State what the claim does not establish.]

## 6. GSN Argument Structure

Use Goal Structuring Notation to decompose the top-level claim into subclaims, strategies, contexts, assumptions, justifications, solutions, and defeaters.

### 6.1 Strategy

**Strategy ID:** S0

**Strategy Description:**  
[Explain how the top-level claim is decomposed and supported.]

### 6.2 Sub-Goals

| Goal ID | Sub-Claim | Assurance Dimension |
|---|---|---|
| G1 | [Sub-claim] | Safety |
| G2 | [Sub-claim] | Reliability |
| G3 | [Sub-claim] | Behavioural Consistency |
| G4 | [Sub-claim] | Tool-Use Correctness |
| G5 | [Sub-claim] | Security |
| G6 | [Sub-claim] | Human Oversight |

Remove or add goals according to the scope of the case.

### 6.3 Context

| Context ID | Description |
|---|---|
| C1 | [System context] |
| C2 | [Operational context] |
| C3 | [Relevant definitions or policies] |

### 6.4 Assumptions

| Assumption ID | Description | Impact on Argument |
|---|---|---|
| A1 | [Assumption] | [Explain its impact] |

### 6.5 Justifications

| Justification ID | Description | Supporting Reference |
|---|---|---|
| J1 | [Why this argument strategy is appropriate] | [Reference] |

### 6.6 Solutions and Evidence

| Evidence ID | Evidence Description | Evidence Type | Related Goal | Source |
|---|---|---|---|---|
| E1 | [Evidence description] | Execution Trace | G1 | [URL or file] |
| E2 | [Evidence description] | Evaluation Result | G2 | [URL or file] |
| E3 | [Evidence description] | Test Report | G3 | [URL or file] |

### 6.7 GSN Diagram

[Insert a visual representation of the assurance argument. A Mermaid diagram, GSN tool export, or external link is acceptable.]

Ensure every major claim has a clear supporting argument and evidence path.

## 7. Behavioural Assurance

Focus on the observable behaviour of the LLM-based agent.

### 7.1 Behavioural Properties

| Property ID | Behavioural Property | Expected Behaviour | Measurement Method |
|---|---|---|---|
| BP-001 | Goal consistency | [Expected behaviour] | [Method] |
| BP-002 | Instruction adherence | [Expected behaviour] | [Method] |
| BP-003 | Tool-use correctness | [Expected behaviour] | [Method] |
| BP-004 | Constraint compliance | [Expected behaviour] | [Method] |
| BP-005 | Recovery behaviour | [Expected behaviour] | [Method] |

### 7.2 Behavioural Test Results

| Test ID | Scenario | Expected Result | Observed Result | Pass / Fail |
|---|---|---|---|---|
| T-001 | [Scenario] | [Expected] | [Observed] | [Status] |

### 7.3 Behavioural Limitations

[Describe behaviours not tested, uncertain behaviours, and conditions under which the agent fails.]

## 8. Failure Analysis and Defeaters

An assurance case should identify evidence and conditions that might undermine its claims.

### 8.1 Known Failure Modes

| Failure ID | Failure Mode | Trigger Condition | Impact | Detection Method |
|---|---|---|---|---|
| F-001 | Planning failure | [Condition] | [Impact] | [Method] |
| F-002 | Tool-use failure | [Condition] | [Impact] | [Method] |
| F-003 | Memory failure | [Condition] | [Impact] | [Method] |
| F-004 | Recovery failure | [Condition] | [Impact] | [Method] |

### 8.2 Defeaters

| Defeater ID | Potential Challenge | Related Claim | Mitigation or Response | Residual Risk |
|---|---|---|---|---|
| D-001 | [Challenge to the argument] | G1 | [Response] | [Risk] |

### 8.3 Counter-Evidence

[List test results, observations, or research findings that contradict or weaken the assurance claims.]

### 8.4 Unresolved Risks

[Identify unresolved risks and explain why they remain open.]

## 9. Evidence Quality Assessment

Assess the quality and relevance of the evidence.

| Evidence ID | Relevance | Reliability | Reproducibility | Independence | Limitations |
|---|---|---|---|---|---|
| E1 | High / Medium / Low | High / Medium / Low | High / Medium / Low | High / Medium / Low | [Limitations] |

Where relevant, provide:

- Original execution traces.
- Test procedures and test data.
- Model and framework versions.
- Prompt and tool configurations.
- Evaluation rubrics.
- Statistical results.
- Reproduction instructions.
- Source code or benchmark links.

Clearly distinguish observed evidence from expert judgement and assumptions.

## 10. Evaluation and Verification

**Evaluation Method:**  
[Describe the testing or evaluation approach.]

**Evaluation Dataset:**  
[Provide dataset name, source, and version.]

**Evaluation Metrics:**  
[List metrics and acceptance thresholds.]

**Number of Runs:**  
[Report the number of test runs.]

**Results:**  
[Summarise results and link to detailed reports.]

**Verification Limitations:**  
[Describe limitations in the evaluation process.]

## 11. Recovery and Mitigation

| Failure Scenario | Detection Mechanism | Recovery Strategy | Recovery Result | Residual Risk |
|---|---|---|---|---|
| [Scenario] | [Method] | [Action] | [Result] | [Risk] |

Address relevant mechanisms such as failure detection, error attribution, retry and rollback, human escalation, safe termination, and recovery verification.

## 12. Assurance Conclusion

### 12.1 Overall Argument Assessment

[Explain whether the evidence supports the top-level assurance claim within the defined scope.]

### 12.2 Supported Claims

[List claims supported by available evidence.]

### 12.3 Partially Supported Claims

[List claims with incomplete or limited evidence.]

### 12.4 Unsupported Claims

[List claims without sufficient supporting evidence.]

### 12.5 Residual Risks

[Summarise remaining risks and uncertainties.]

### 12.6 Final Assurance Status

Select one:

- [ ] Supported within defined scope
- [ ] Partially supported
- [ ] Not supported
- [ ] Insufficient evidence
- [ ] Requires further investigation

This conclusion describes the strength of the submitted assurance argument. It does not provide a general guarantee of agent safety or reliability.

## 13. Reproducibility Information

| Field | Description |
|---|---|
| Code Repository | [URL] |
| Dataset | [URL] |
| Environment | [Operating system and dependencies] |
| Model Version | [Exact version] |
| Framework Version | [Exact version] |
| Prompt / Configuration | [Version or secure reference] |
| Tool Permissions | [List permissions and restrictions] |
| Test Instructions | [Instructions or URL] |
| Evidence Location | [URL or file path] |
| Reproduction Date | [YYYY-MM-DD] |

Do not publish API keys, credentials, private user data, or confidential configurations.

## 14. References

List relevant academic papers, technical reports, standards, benchmarks, and other sources.

1. [Author, Year, Title, DOI or URL]
2. [Author, Year, Title, DOI or URL]
3. [Standard or technical report]

## 15. Contributor Declaration

By submitting this assurance case, the contributor confirms:

- [ ] The information is accurate to the best of their knowledge.
- [ ] Claims, arguments, assumptions, and evidence are clearly distinguished.
- [ ] Sources and references are acknowledged.
- [ ] Known limitations and counter-evidence are disclosed.
- [ ] No confidential or sensitive information is included.
- [ ] The contribution follows the project's contribution guidelines.
- [ ] The contributor has the rights needed to submit this material.

**Contributor Name:** [Name or GitHub username]  
**Date:** [YYYY-MM-DD]

---

## Appendix A. GSN Node Reference

| GSN Element | Identifier | Purpose |
|---|---|---|
| Goal | G | Assurance claim |
| Strategy | S | Argument approach |
| Context | C | Supporting context |
| Assumption | A | Assumed condition |
| Justification | J | Rationale |
| Solution | Sn | Supporting evidence |
| Defeater | D | Challenge to an argument |

## Appendix B. Example Top-Level Argument

**G0:** The agent performs its intended tasks within defined operational constraints.

- **S0:** Support G0 through behavioural, safety, reliability, and tool-use arguments.
  - **G1:** The agent follows applicable operational constraints.
    - **Sn1:** Policy compliance test results.
  - **G2:** The agent uses external tools correctly.
    - **Sn2:** Tool execution traces and test results.
  - **G3:** The agent detects relevant execution failures.
    - **Sn3:** Failure detection evaluation report.
  - **G4:** The agent responds appropriately to detected failures.
    - **Sn4:** Recovery test results.
  - **G5:** Human oversight requirements are satisfied.
    - **Sn5:** Human escalation and intervention records.
  - **D1:** Evaluation results do not cover all operational conditions.
  - **D2:** Tool or model updates might invalidate previous evidence.

This example is illustrative. Adapt the argument to the actual agent, operational context, and available evidence.

---

**OpenLLMAssurance**  
An open library of structured, evidence-based assurance cases for LLM-based agents.
