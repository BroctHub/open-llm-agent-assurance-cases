# OpenLLMAssurance

An open library of structured, evidence-based assurance cases for LLM-based agents.

[![Status](https://img.shields.io/badge/Status-Initial%20Development-orange)]()
[![Contributions](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg)]()

## About the Project

OpenLLMAssurance is an open, community-driven library for collecting, structuring, reviewing, and sharing assurance cases for large language model (LLM)-based agents.

LLM-based agents increasingly plan tasks, use external tools, interact with data and services, maintain memory, and make decisions with varying levels of autonomy. Their behaviour is often dynamic and difficult to predict. Benchmark scores and task-level evaluations provide useful measurements, but they do not, on their own, establish why an agent should be trusted in a particular operational context.

This project brings together structured assurance arguments and supporting evidence. It aims to help researchers and practitioners explain what an agent is expected to do, why its behaviour is acceptable within a defined scope, what evidence supports the claims, and what failures or uncertainties remain.

## Mission

To build an open, reusable, evidence-based knowledge resource for the assurance of LLM-based agents.

## Objectives

- Collect structured assurance cases for LLM-based agents.
- Organise claims, arguments, assumptions, evidence, and defeaters.
- Document agent failures, their causes, impacts, detection, and recovery.
- Connect evaluation results with assurance arguments.
- Encourage reproducible experiments and transparent evidence reporting.
- Support research, engineering, governance, and responsible deployment.

## Evaluation and Assurance

Evaluation and assurance are related, but they answer different questions.

| Concept | Core question | Purpose |
|---|---|---|
| Evaluation | How well does the agent perform? | Measure behaviour against defined tasks, criteria, and metrics. |
| Assurance | Why should we trust the agent within a defined scope? | Build a reasoned argument supported by relevant evidence, assumptions, and limitations. |

Evaluation results may provide evidence for an assurance case. They do not automatically establish assurance. An assurance case also examines context, argument quality, evidence limitations, counter-evidence, and conditions that could undermine a claim.

## What Is an Assurance Case?

An assurance case is a structured argument that a system satisfies specified claims within a defined context and scope. It connects:

- Claims: what needs to be demonstrated.
- Arguments: why the evidence supports the claims.
- Evidence: test results, execution traces, analyses, reviews, and other supporting material.
- Context and assumptions: the conditions under which the argument applies.
- Defeaters: challenges, counter-evidence, or conditions that weaken the argument.

This project recommends Goal Structuring Notation (GSN) as a common way to organise assurance arguments. Contributions using other explicit argumentation methods are also welcome.

## Scope

The library covers assurance topics relevant to LLM-based agents, including:

| Area | Example concerns |
|---|---|
| Safety | Unsafe actions, harmful outputs, operational boundaries |
| Reliability | Task completion, consistency, robustness, repeatability |
| Behavioural assurance | Instruction adherence, goal consistency, constraint compliance |
| Tool use | Tool selection, invocation correctness, permission boundaries |
| Security | Prompt injection, data exposure, unauthorised actions |
| Memory | Memory integrity, retrieval errors, persistence, forgetting |
| Multi-agent systems | Coordination, communication, delegation, emergent behaviour |
| Human oversight | Escalation, intervention, approval, auditability |
| Failure management | Detection, attribution, mitigation, recovery |

The scope is expected to evolve as the community contributes new cases and evidence.

## How to Use This Library

### Researchers

- Explore existing assurance arguments and evidence structures.
- Compare assurance approaches across agent architectures and application domains.
- Identify open research questions, evidence gaps, and recurring failure patterns.
- Contribute reproducible findings and documented limitations.

### Developers and Engineering Teams

- Use the templates to document assurance claims for an agent.
- Identify assumptions, dependencies, and operational constraints.
- Link test results and execution traces to specific claims.
- Record failure scenarios, mitigations, and residual risks.

### AI Safety and Governance Practitioners

- Review how claims are supported by evidence.
- Examine known limitations and defeaters.
- Use the cases as reference material when developing assurance processes.

### Contributors

1. Read the contribution guidance in `CONTRIBUTING.md`.
2. Select the relevant category under `02_Assurance_Cases/` or `03_Failure_Cases/`.
3. Start from a template in `05_Templates/`.
4. Include supporting evidence and references.
5. Submit a GitHub Issue or Pull Request for review.

## Assurance Case Structure

A typical case follows the GSN concepts below:

| Element | Meaning |
|---|---|
| Goal (G) | The claim to be supported. |
| Strategy (S) | The reasoning approach used to decompose or support a goal. |
| Context (C) | System, operational, and scope information. |
| Assumption (A) | A condition accepted for the argument. |
| Justification (J) | The rationale for an argument strategy or assumption. |
| Solution (Sn) | Evidence supporting a claim. |
| Defeater (D) | A challenge or condition that might undermine the argument. |

A strong case distinguishes claims from evidence. It records uncertainty, counter-evidence, and limitations rather than presenting unsupported claims as established facts.

## Example: Tool-Using Agent

**Top-level claim:** The agent uses external tools within its defined permissions and operational constraints.

Possible supporting subclaims:

- The agent selects an appropriate tool for the task.
- The agent constructs valid tool inputs.
- The agent respects tool permissions and data boundaries.
- The agent detects tool errors and handles them appropriately.
- The agent escalates or stops when safe execution is not possible.

Possible evidence includes tool execution traces, permission tests, adversarial test results, failure reports, and reproducibility records. The case should also record conditions that could defeat the argument, such as tool updates, permission changes, or untested input classes.

## Evidence Principles

Evidence is central to this library. Contributors should provide, where relevant:

- Original execution traces and logs.
- Reproducible test procedures and datasets.
- Evaluation rubrics, metrics, and thresholds.
- Model, framework, prompt, and tool versions.
- Experimental results and statistical information.
- Failure reports and recovery outcomes.
- Independent reviews or replication results.

Every item should identify its source and limitations. Distinguish observed results from assumptions, expert judgement, and hypotheses. Do not publish credentials, private user data, or confidential information.

## Failure Cases

The library welcomes documented failures, including:

- Planning and task decomposition failures.
- Reasoning and instruction-following failures.
- Tool selection and tool execution failures.
- Memory and retrieval failures.
- Unsafe or unauthorised actions.
- Failure detection and attribution failures.
- Mitigation and recovery failures.

A useful failure report describes the context, expected behaviour, observed behaviour, impact, evidence, known or suspected cause, detection method, recovery result, and unresolved uncertainty.

## Repository Structure

```text
open-llm-agent-assurance-cases/
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── LICENSE-DOCS.md
├── 01_Framework/
│   ├── Assurance_Concepts.md
│   ├── GSN_Guidelines.md
│   ├── Evidence_Taxonomy.md
│   └── Case_Schema.yaml
├── 02_Assurance_Cases/
│   ├── Safety/
│   ├── Reliability/
│   ├── Behaviour/
│   ├── Tool_Use/
│   ├── Security/
│   ├── Memory/
│   └── Human_Oversight/
├── 03_Failure_Cases/
│   ├── Planning/
│   ├── Reasoning/
│   ├── Tool_Failure/
│   ├── Memory_Failure/
│   ├── Detection/
│   ├── Attribution/
│   └── Recovery/
├── 04_Evidence/
│   ├── Execution_Traces/
│   ├── Test_Results/
│   ├── Evaluation_Reports/
│   └── Failure_Reports/
├── 05_Templates/
│   ├── Assurance_Case_Template.md
│   ├── Failure_Case_Template.md
│   └── GSN_Template.json
├── 06_Benchmarks/
├── 07_Research/
│   ├── Papers/
│   ├── Standards/
│   └── Related_Projects/
└── 08_Contributors/
```

This is the planned structure. Directories will appear in GitHub as files are added.

## Contribution and Review

Contributions are welcome from researchers, engineers, students, AI safety practitioners, and organisations. Please read `CONTRIBUTING.md` before submitting material.

Proposed review labels:

| Status | Meaning |
|---|---|
| Submitted | Contribution received. |
| Under Review | Review is in progress. |
| Accepted | Meets the project's contribution requirements. |
| Evidence Reviewed | Supporting evidence has been examined. |
| Reproducibility Checked | Relevant procedures have been independently reproduced. |
| Needs Revision | Further information or changes are required. |

Acceptance into the library does not certify an agent as safe or reliable. Review labels describe the review completed on a contribution, not a guarantee of system performance.

## Important Resources

### Assurance and Argumentation

- [Goal Structuring Notation (GSN)](https://scsc.uk/gsn)
- [OMG Structured Assurance Case Metamodel (SACM)](https://www.omg.org/spec/SACM/)
- [The Assurance Case Book](https://www.assurancecasebook.com/)
- [NASA Systems Engineering Handbook](https://www.nasa.gov/reference/systems-engineering-handbook/)

### AI Risk and Governance

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [NIST AI RMF Playbook](https://airc.nist.gov/airmf-resources/playbook/)
- [ISO/IEC 42001: AI Management Systems](https://www.iso.org/standard/81230.html)
- [ISO/IEC 23894: AI Risk Management](https://www.iso.org/standard/77304.html)
- [EU Artificial Intelligence Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)

### Agent Evaluation and Benchmarks

- [LangSmith Evaluation Documentation](https://docs.langchain.com/langsmith/evaluation)
- [Inspect AI](https://inspect.aisi.org.uk/)
- [AgentBench: Evaluating LLMs as Agents](https://arxiv.org/abs/2308.03688)
- [GAIA: A Benchmark for General AI Assistants](https://arxiv.org/abs/2311.12983)
- [tau-bench: Tool-Agent-User Interaction Benchmark](https://arxiv.org/abs/2406.12045)

### Security and Incident Resources

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [MITRE ATLAS](https://atlas.mitre.org/)
- [AI Incident Database](https://incidentdatabase.ai/)

These resources are starting points. Their inclusion does not imply endorsement by their authors or organisations.

## Guiding Principles

1. Evidence before assertion.
2. Explicit scope and assumptions.
3. Transparent limitations and uncertainty.
4. Reproducibility wherever practical.
5. Clear separation of claims, arguments, and evidence.
6. Open collaboration and responsible disclosure.

## Roadmap

**Phase 1: Foundation**
- Establish the repository and project guidelines.
- Publish assurance and failure case templates.
- Define a common evidence taxonomy.

**Phase 2: Initial Library**
- Collect example assurance cases.
- Add documented LLM agent failure cases.
- Link cases to public benchmarks and research.

**Phase 3: Community Review**
- Introduce structured review workflows.
- Encourage evidence checks and reproducibility.
- Improve case schemas and contribution guidance.

**Phase 4: Research and Interoperability**
- Explore machine-readable assurance case representations.
- Map relationships between evaluation results, failures, and assurance claims.
- Support cross-project reuse and comparison.

## Citation

Please use the following format when referring to this project:

```text
OpenLLMAssurance Contributors. Open Library of Assurance Cases for LLM-Based Agents. GitHub repository. https://github.com/OWNER/open-llm-agent-assurance-cases
```

Replace `OWNER` with the GitHub account or organisation hosting the repository.

## Licence

This project uses a **dual licensing** arrangement. Source code and documentation are licensed separately.

| File | Licence | Applies to |
|---|---|---|
| [`LICENSE`](LICENSE) | Apache License, Version 2.0 | Source code, scripts, tooling, schemas, and other software in this repository. |
| [`LICENSE-DOCS.md`](LICENSE-DOCS.md) | Creative Commons Attribution 4.0 International (CC BY 4.0) | Documentation, research notes, assurance case descriptions, diagrams, and other non-code project content, unless a file states otherwise. |

`LICENSE` contains the full text of the Apache License, Version 2.0. It covers the source code, scripts, and other software in this repository.

`LICENSE-DOCS.md` contains the full legal code of the Creative Commons Attribution 4.0 International licence. It covers documentation, research notes, assurance case descriptions, diagrams, and other non-code project content, unless an individual file states otherwise. Official links: [CC BY 4.0 licence deed](https://creativecommons.org/licenses/by/4.0/) and [CC BY 4.0 full legal code](https://creativecommons.org/licenses/by/4.0/legalcode).

Where a single file mixes code and documentation, the code portions are covered by the Apache License, Version 2.0, and the separable documentation portions are covered by CC BY 4.0.

Third-party material retains its own licence and is **not relicensed** by this repository. Contributions that include third-party material must identify the source and its original licence, and must only include material that the original licence permits.

Contributors should read the licensing section of [`CONTRIBUTING.md`](CONTRIBUTING.md) before submitting material.

## Join the Project

Contributions, feedback, research collaborations, and practical case studies are welcome. Start with GitHub Issues or submit a Pull Request.

The aim is to build a shared, transparent, and evidence-based resource for understanding and assuring LLM-based agents.
