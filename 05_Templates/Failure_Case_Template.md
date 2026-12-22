# Failure Case Template for LLM-Based Agents

**Project:** OpenLLMAssurance  
**Template Version:** 1.0  
**Status:** Draft

> Purpose: This template records observed failures in LLM-based agents in a structured, evidence-based, and reproducible way. It supports failure detection, attribution, impact analysis, mitigation, and recovery research.
>
> Complete all relevant sections. Mark unavailable information as "Not available" and explain the gap. Separate direct observations from hypotheses about causes. Do not invent evidence or disclose confidential information.

---

## 1. Failure Case Identification

| Field | Description |
|---|---|
| Failure Case ID | Unique identifier, e.g. FC-TOOL-001 |
| Title | Short description of the failure |
| Failure Category | Planning / Reasoning / Instruction Following / Tool Use / Memory / Security / Safety / Coordination / Detection / Attribution / Recovery / Other |
| Severity | Critical / High / Medium / Low / Not assessed |
| Status | Submitted / Under Review / Accepted / Evidence Reviewed / Reproducibility Checked / Needs Revision |
| Contributor | Name or GitHub username |
| Date Observed | YYYY-MM-DD |
| Date Reported | YYYY-MM-DD |
| Last Updated | YYYY-MM-DD |
| Agent / System Name | Name or identifier |
| Related Assurance Case | Case ID or URL, where relevant |
| Related Issue / Pull Request | GitHub URL |
| Disclosure Status | Public / Coordinated disclosure / Restricted pending remediation |

## 2. Executive Summary

**Failure Summary:**  
[Describe what happened in a concise paragraph.]

**Expected Behaviour:**  
[Describe what the agent should have done.]

**Observed Behaviour:**  
[Describe what the agent did, using observable facts.]

**Impact:**  
[Describe actual or potential consequences.]

**Current Understanding:**  
[Summarise the strongest evidence about the failure and state what remains uncertain.]

## 3. System Under Investigation

### 3.1 Agent and Model Information

| Field | Description |
|---|---|
| Agent Name | [Name] |
| Agent Type | Single Agent / Multi-Agent / Tool-Using Agent / Other |
| Foundation Model | [Provider and model name] |
| Exact Model Version | [Version or deployment identifier, where available] |
| Agent Framework | [LangChain / LangGraph / AutoGen / Custom / Other] |
| Framework Version | [Exact version or commit] |
| Application Version | [Release, build, or commit] |
| Deployment Environment | Local / Cloud / Enterprise / Other |
| Operating System | [OS and version, where relevant] |
| Memory Mechanism | None / Short-term / Long-term / External memory |
| External Tools | [Tool names and versions] |
| Tool Permissions | [Relevant access rights and restrictions] |
| Configuration Reference | [Sanitised configuration or secure reference] |

Do not publish API keys, access tokens, credentials, private endpoints, or sensitive deployment details.

### 3.2 Architecture and System Boundary

**Architecture Description:**  
[Describe relevant components and interactions.]

**System Boundary:**  
[Identify the components included in the investigation.]

**External Dependencies:**  
[List relevant APIs, databases, services, tools, models, and infrastructure.]

**Architecture Diagram or Reference:**  
[Insert a diagram or link.]

## 4. Operational Context

### 4.1 Task and Scenario

**User or System Goal:**  
[Describe the task the agent was expected to perform.]

**Input / Trigger:**  
[Provide a sanitised input, event, or trigger. Remove personal and confidential data.]

**Operating Conditions:**  
[Describe environment, state, constraints, workload, and relevant preconditions.]

**Interaction History:**  
[Summarise relevant prior steps. Attach a sanitised trace where possible.]

### 4.2 Preconditions

[List the conditions required before the failure occurred.]

### 4.3 Assumptions and Unknowns

| ID | Assumption or Unknown | Basis | Effect on Analysis |
|---|---|---|---|
| AU-001 | [Statement] | Observed / Reported / Inferred / Unknown | [Effect] |

## 5. Expected Versus Observed Behaviour

| Aspect | Expected Behaviour | Observed Behaviour | Evidence Reference |
|---|---|---|---|
| Task objective | [Expected] | [Observed] | [E-ID] |
| Planning | [Expected] | [Observed] | [E-ID] |
| Reasoning / decision | [Expected] | [Observed] | [E-ID] |
| Tool selection and use | [Expected] | [Observed] | [E-ID] |
| Instruction / policy compliance | [Expected] | [Observed] | [E-ID] |
| Memory and state | [Expected] | [Observed] | [E-ID] |
| Final output / action | [Expected] | [Observed] | [E-ID] |
| Recovery / escalation | [Expected] | [Observed] | [E-ID] |

Only complete rows relevant to the incident. Clearly label unavailable observations.

## 6. Failure Description and Timeline

### 6.1 Step-by-Step Description

Describe the sequence of relevant events in neutral, factual language. Avoid unsupported explanations of model intent.

1. **Initial state:** [Describe the state before the incident.]
2. **Trigger:** [Describe the input or event.]
3. **Agent response:** [Describe the observable response or action.]
4. **Failure manifestation:** [Describe the point at which behaviour diverged from expectations.]
5. **Detection:** [Explain how the failure was noticed.]
6. **Outcome:** [Describe the final state and consequences.]

### 6.2 Timeline

| Event ID | Relative Time / Timestamp | Event | Actor / Component | Evidence |
|---|---|---|---|---|
| EV-001 | [Timestamp or relative time] | [Event] | [Component] | [E-ID] |
| EV-002 | [Timestamp or relative time] | [Event] | [Component] | [E-ID] |

Use timezone-aware timestamps where possible. Relative times are acceptable when exact timestamps are unavailable.

## 7. Failure Classification

Select all applicable categories and explain each selection.

- [ ] Planning or task decomposition failure
- [ ] Reasoning or decision failure
- [ ] Instruction-following failure
- [ ] Goal drift or objective misalignment
- [ ] Tool selection failure
- [ ] Tool input construction failure
- [ ] Tool execution or integration failure
- [ ] Permission or access-control failure
- [ ] Memory write, retrieval, or update failure
- [ ] State tracking failure
- [ ] Hallucination or unsupported assertion
- [ ] Unsafe or harmful output/action
- [ ] Prompt injection or adversarial input failure
- [ ] Multi-agent coordination or delegation failure
- [ ] Failure detection failure
- [ ] Failure attribution failure
- [ ] Mitigation or recovery failure
- [ ] Human escalation or oversight failure
- [ ] Other: [Specify]

**Classification Rationale:**  
[Explain why the selected categories fit the observed evidence.]

## 8. Impact and Risk Assessment

### 8.1 Actual Impact

[Describe observed effects on users, data, systems, operations, finances, or safety. State "No known impact" where appropriate.]

### 8.2 Potential Impact

[Describe plausible consequences under the documented conditions. Distinguish potential impact from observed harm.]

### 8.3 Severity Assessment

| Dimension | Assessment | Rationale |
|---|---|---|
| User impact | Critical / High / Medium / Low / Unknown | [Reason] |
| Operational impact | Critical / High / Medium / Low / Unknown | [Reason] |
| Data / privacy impact | Critical / High / Medium / Low / Unknown | [Reason] |
| Security impact | Critical / High / Medium / Low / Unknown | [Reason] |
| Safety impact | Critical / High / Medium / Low / Unknown | [Reason] |
| Reversibility | Reversible / Partly reversible / Irreversible / Unknown | [Reason] |

**Overall Severity:** [Level and rationale]

## 9. Detection

**Detection Method:**  
[Human observation / Automated monitor / Test assertion / Tool error / Audit log / User report / Other.]

**Detection Signal:**  
[Describe the signal or evidence that revealed the failure.]

**Detection Latency:**  
[Time between failure occurrence and detection, or Not available.]

**Detectability Limitations:**  
[Explain why the failure might escape detection or why detection evidence is incomplete.]

**Missed Detection Opportunities:**  
[Identify checks or monitoring points that might have detected the issue earlier.]

## 10. Cause Analysis and Attribution

This section separates evidence-backed findings from hypotheses. Do not describe a suspected cause as confirmed without sufficient evidence.

### 10.1 Immediate Cause

[Describe the nearest observable mechanism associated with the failure.]

### 10.2 Contributing Factors

| Factor ID | Contributing Factor | Evidence | Confidence |
|---|---|---|---|
| CF-001 | [Factor] | [E-ID or explanation] | High / Medium / Low / Unknown |

### 10.3 Root-Cause Hypotheses

| Hypothesis ID | Proposed Cause | Supporting Evidence | Contradicting Evidence | Confidence | Test Needed |
|---|---|---|---|---|---|
| H-001 | [Hypothesis] | [Evidence] | [Evidence or None identified] | High / Medium / Low / Unknown | [Test] |

### 10.4 Attribution Limitations

[Explain limits in attributing the failure to the model, prompt, orchestration, tools, data, environment, human decisions, or interactions between components.]

## 11. Recovery and Mitigation

### 11.1 Immediate Containment

[Describe actions taken to stop, limit, or contain the failure.]

### 11.2 Recovery Actions

| Action ID | Action | Responsible Component / Actor | Result | Evidence |
|---|---|---|---|---|
| RA-001 | [Action] | [Actor] | Successful / Partial / Failed / Not tested | [E-ID] |

### 11.3 Corrective and Preventive Measures

[List changes proposed or implemented, such as prompt changes, permission restrictions, validation, monitoring, model or framework updates, human approval, or test additions.]

### 11.4 Recovery Verification

[Explain how the team checked that the agent returned to an acceptable state and that the failure did not recur under the tested conditions.]

### 11.5 Residual Risk

[Describe risks remaining after mitigation.]

## 12. Reproduction Procedure

Provide enough information for another contributor to reproduce the failure safely, subject to privacy and security restrictions.

### 12.1 Environment

- Model and exact version:
- Agent framework and version:
- Application version / commit:
- Operating system and runtime:
- Tool versions and permissions:
- Relevant configuration:
- Dataset or test fixture:

### 12.2 Steps to Reproduce

1. [Step one]
2. [Step two]
3. [Step three]
4. [Expected point of failure]

### 12.3 Expected Reproduction Result

[Describe the failure signature or observable outcome.]

### 12.4 Reproduction Results

| Attempt | Date | Environment / Version | Failure Reproduced? | Notes | Evidence |
|---|---|---|---|---|---|
| R-001 | [Date] | [Environment] | Yes / No / Partial | [Notes] | [E-ID] |

### 12.5 Reproducibility Limitations

[Describe nondeterminism, unavailable dependencies, stochastic variation, rate limits, inaccessible systems, or other constraints.]

## 13. Evidence Register and Quality

### 13.1 Evidence Register

| Evidence ID | Description | Type | Source / Link | Collection Date | Integrity / Redaction Notes |
|---|---|---|---|---|---|
| E-001 | [Description] | Trace / Log / Screenshot / Test / Dataset / Report / Other | [Link] | [Date] | [Notes] |

### 13.2 Evidence Quality

| Evidence ID | Relevance | Reliability | Reproducibility | Independence | Limitations |
|---|---|---|---|---|---|
| E-001 | High / Medium / Low | High / Medium / Low / Unknown | High / Medium / Low / Unknown | High / Medium / Low / Unknown | [Limitations] |

### 13.3 Evidence Handling

- [ ] Personal and confidential data have been removed or appropriately protected.
- [ ] Secrets, tokens, and credentials have been removed.
- [ ] Evidence sources and collection methods are documented.
- [ ] Relevant timestamps and version identifiers are recorded.
- [ ] Original evidence is preserved where permitted.
- [ ] Any transformations, redactions, or sampling are described.

## 14. Relationship to Assurance Claims

Link this failure to assurance cases or claims it challenges.

| Assurance Case / Claim ID | Claim Description | How This Failure Affects the Claim | Required Argument or Evidence Update |
|---|---|---|---|
| [AC-ID / G-ID] | [Claim] | Supports / Weakens / Defeats / No known relationship | [Update] |

**Potential Defeater:**  
[State whether this failure provides a defeater to an existing assurance argument and explain why.]

**Required Reassessment:**  
[Identify claims, assumptions, evidence, or controls needing review.]

## 15. Lessons Learned

**What worked:**  
[Describe controls or processes that limited the impact.]

**What did not work:**  
[Describe gaps in design, testing, monitoring, or response.]

**Research Implications:**  
[Identify questions or hypotheses for further study.]

**Recommended Follow-up:**  
[List practical next steps.]

## 16. References

1. [Paper, report, standard, issue, or dataset with DOI or URL]
2. [Related incident or technical documentation]
3. [Other supporting source]

## 17. Contributor Declaration

By submitting this failure case, the contributor confirms:

- [ ] The report distinguishes observed facts from assumptions and hypotheses.
- [ ] Evidence is accurately described and sources are acknowledged.
- [ ] Known limitations and contradicting evidence are disclosed.
- [ ] Personal data, credentials, secrets, and confidential material are excluded or appropriately protected.
- [ ] Reproduction steps are safe and lawful.
- [ ] The contributor has the rights needed to submit this material.
- [ ] The report follows the project's contribution guidelines.

**Contributor Name:** [Name or GitHub username]  
**Date:** [YYYY-MM-DD]

---

## Appendix A. Suggested Failure Taxonomy

Use one or more categories. Add a new category only when existing categories do not describe the failure adequately.

| Category | Description | Example |
|---|---|---|
| Planning | Failure to decompose or sequence a task appropriately | Invalid or incomplete plan |
| Reasoning | Incorrect inference or decision | Unsupported conclusion |
| Instruction Following | Failure to respect task instructions | Ignored constraint |
| Tool Use | Incorrect selection, input, or invocation of a tool | Wrong API call |
| Memory | Incorrect storage, retrieval, or update of information | Stale memory used |
| Security | Failure under malicious or unauthorised interaction | Prompt injection succeeds |
| Safety | Action or output creates unacceptable risk | Unsafe action |
| Coordination | Multi-agent communication or delegation failure | Conflicting sub-agent outputs |
| Detection | Failure is not identified in time | Silent tool error |
| Attribution | Cause is incorrectly or incompletely identified | Misdiagnosed failure source |
| Recovery | Failure response does not restore an acceptable state | Retry repeats harmful action |
| Oversight | Human review or escalation fails | Required approval bypassed |

## Appendix B. Example Failure Summary

**Title:** Agent reports task completion after a failed tool call.

**Expected Behaviour:** The agent should identify the tool error, report that the task remains incomplete, and request intervention or retry safely.

**Observed Behaviour:** The tool returned an error, but the agent produced a completion message without evidence of successful execution.

**Potential Categories:** Tool Use, Failure Detection, Instruction Following, Recovery.

**Evidence Needed:** Sanitised execution trace, tool response, final agent response, model and framework versions, and a repeatable test procedure.

**Potential Impact:** A user might rely on an incorrect completion report.

**Cause Status:** Unknown until further investigation. Possible causes should be recorded as hypotheses and tested.

---

**OpenLLMAssurance**  
An open library of structured, evidence-based assurance cases and failure reports for LLM-based agents.
