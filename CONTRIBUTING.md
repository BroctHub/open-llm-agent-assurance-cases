# Contributing to OpenLLMAssurance

Thank you for your interest in improving this project. OpenLLMAssurance is an open, community-driven library of structured, evidence-based assurance cases for large language model (LLM)-based agents. This document explains what we accept, how to submit it, and the level of detail we expect. Please read it before opening an issue or a pull request.

## 1. Purpose of the project

LLM-based agents plan tasks, use external tools, interact with data and services, maintain memory, and make decisions with varying levels of autonomy. Their behaviour is dynamic and difficult to predict. Evaluation results and benchmark scores measure how well an agent performed; they do not, on their own, establish why an agent should be trusted in a particular operational context.

The purpose of this project is to collect, structure, review, and share assurance arguments together with the evidence behind them, so that researchers, engineers, and governance practitioners can understand what an agent is expected to do, why its behaviour is acceptable within a defined scope, what evidence supports the claims, and what failures or uncertainties remain.

We value transparent, reproducible, and honestly limited contributions. A case that states its weaknesses clearly is more useful than one that presents unsupported claims as established facts.

## 2. Accepted contribution types

| Type | Examples |
| --- | --- |
| Assurance cases | Structured arguments for an agent or agent component, in GSN or another explicit argumentation method. |
| Failure cases | Documented agent failures, incidents, near misses, and recovery reports. |
| Evidence | Execution traces, logs, test results, evaluation reports, failure reports, independent reviews. |
| Frameworks | Assurance concepts, GSN guidelines, evidence taxonomies, case schemas, review workflows. |
| Benchmarks | Evaluation suites, rubrics, metrics, thresholds, datasets, and benchmark results for agents. |
| Research resources | Papers, standards, guidance documents, and related projects worth cataloguing. |
| Documentation and code | Improvements to documentation, templates, tooling, scripts, and repository structure. |

Place each contribution in the area of the repository structure described in `README.md`.

## 3. How to contribute

### 3.1 Propose an issue first

For anything larger than a small correction, please open a GitHub Issue first. Describe what you intend to contribute, the agent and model it concerns, the claim or failure it addresses, and the evidence you can provide. This avoids duplicated effort and lets maintainers comment on scope before you invest time.

### 3.2 Fork the repository

Fork this repository to your own account and clone your fork locally. Keep your fork in sync with this repository before starting work.

### 3.3 Create a branch

Create a descriptive branch from `main`:

```bash
git checkout -b case/tool-agent-permission-boundaries
```

Suggested prefixes: `case/`, `failure/`, `evidence/`, `framework/`, `benchmark/`, `docs/`, `fix/`.

### 3.4 Write your contribution

* Start from a template in `05_Templates/` where one exists.
* Use Markdown for narrative material and YAML or JSON for structured material.
* Keep one contribution per pull request where practical.
* Do not reformat or rewrite unrelated files.

### 3.5 Commit your changes

Write clear commit messages in the imperative mood, for example:

```text
Add assurance case for tool permission boundaries
```

Reference the related issue when there is one, for example `Refs #12`.

### 3.6 Submit a pull request

Push your branch to your fork and open a pull request against `main`. Include in the description:

* a short summary of what is contributed and why;
* the contribution type (assurance case, failure case, evidence, framework, benchmark, research, documentation or code);
* the agent, model, and framework versions involved;
* confirmation that the required information in sections 5 to 7 below is present;
* links to any evidence, trace, report, or dataset;
* known limitations and anything you would like reviewers to focus on.

### 3.7 What happens next

A maintainer will triage the pull request, apply a review label, and review the argument, the evidence, and the documentation. You may be asked for additional detail or clarification. Please keep the discussion in the pull request so that the reasoning stays with the contribution.

## 4. GSN concepts used in this project

Goal Structuring Notation (GSN) is the recommended way to organise assurance arguments in this library. The following concepts are used:

| GSN element | Meaning in this project |
| --- | --- |
| Goal (G) | The claim to be supported: what is being asserted about the agent. |
| Strategy (S) | The reasoning approach used to decompose or support a goal. |
| Context (C) | System, operational, and scope information that bounds the claim. |
| Assumption (A) | A condition accepted for the argument, accepted without full justification. |
| Justification (J) | The rationale for an argument strategy, an assumption, or a response to a defeater. |
| Solution (Sn) | Evidence supporting a claim. |
| Defeater (D) | A challenge, counter-evidence, or condition that might undermine the argument. |

Guidance:

* State the top-level goal explicitly, then decompose it into sub-goals that can each be supported by evidence.
* Keep claims distinct from evidence. A result is not a claim, and a claim is not a result.
* Make every assumption visible, numbered where practical, and linked to a justification or a defeater.
* Record defeaters honestly. An argument with no defeaters listed is usually incomplete rather than strong.
* Contributions using another explicit argumentation method are welcome, provided the same information is present.

## 5. Required information for an assurance case

An assurance case contribution should include all of the following. Where an item genuinely does not apply, say so explicitly rather than leaving it out.

**Subject and scope**

1. The agent or system under assurance, its purpose, and its level of autonomy.
2. The model name and exact version, including snapshot or release date where available.
3. The agent framework, libraries, and orchestration versions (including tool SDKs and prompt frameworks).
4. The system boundary: what is inside the claim and what is explicitly out of scope.
5. The operating context: deployment setting, users, environment, connected tools and data sources, autonomy level, and human oversight.

**Argument**

6. The top-level claim and all sub-claims.
7. The argument structure (GSN diagram, outline, or equivalent) linking claims to evidence.
8. Assumptions, each with its rationale.
9. Justifications for argument strategies and for the handling of known weaknesses.

**Evidence**

10. The evidence supporting each claim, with source, date, and limitations.
11. Counter-evidence and known defeaters, and how each is addressed.

**Limits**

12. Limitations of the case: what it does not cover and what it cannot show.
13. Residual risks remaining after the stated mitigations, including what is still unproven.
14. Validity conditions: what would invalidate the argument, such as model updates, tool changes, permission changes, or prompt changes.

## 6. Required information for a failure case

A failure case contribution should include all of the following:

1. **Task**: the task, prompt, or scenario, and the conditions under which it was run.
2. **Expected behaviour**: what the agent was supposed to do, and against which requirement, specification, or expectation.
3. **Observed behaviour**: what actually happened, including the observable output or action.
4. **Context**: model and version, framework and version, prompt and configuration, tools and permissions, memory state, and input set.
5. **Failure category**: for example planning, reasoning, instruction following, tool selection, tool execution, memory, retrieval, safety, detection, attribution, or recovery.
6. **Impact**: severity, affected users or systems, safety, security, data, and financial consequences, and whether the impact was realised or potential.
7. **Detection**: how the failure was detected, by whom, how quickly, and whether detection was automated or manual.
8. **Cause**: the known or suspected cause. Mark clearly whether the cause is *confirmed*, *suspected*, or *hypothesised*, and separate observation from inference.
9. **Recovery**: what was done to contain or recover from the failure, whether it succeeded, and any follow-up actions.
10. **Evidence**: traces, logs, transcripts, screenshots, or reproductions supporting each point above.

Uncertainty is expected and welcome. Please state it explicitly rather than removing it.

## 7. Evidence quality and reproducibility

Evidence is central to this library. Where a claim rests on an experiment or a test, please provide the following, so that others can repeat and check the work:

* **Model and framework versions**: model name and version, framework and library versions, tool versions.
* **Prompts and configuration**: the exact prompts, system messages, sampling and temperature settings, agent loop and retry settings, and any feature flags.
* **Tools and permissions**: which tools were available, their scope, the permissions granted, and any sandbox or restriction applied.
* **Dataset**: the input or task set, its size, its source, and how it was selected.
* **Number of runs**: how many runs, seeds, or trials were performed, and how variation was handled.
* **Metrics**: the metrics used, how they were computed, the thresholds applied, and the rubric or annotator details.
* **Test procedure**: step-by-step instructions sufficient for another person to reproduce the result.
* **Trace or report links**: links to execution traces, logs, evaluation reports, or other artefacts, with access conditions stated.

Rules of thumb:

* Distinguish observed results from analysis, expert judgement, and hypothesis.
* State the provenance and the limitations of every piece of evidence, including its freshness.
* Negative and inconclusive results are valuable. Please submit them.
* Where evidence cannot be published, say so, explain why, and describe what the evidence shows.
* Independent replication or review is welcome and is labelled separately.

## 8. Privacy, security, and responsible disclosure

* Do not include confidential data, credentials, API keys, tokens, private endpoints, or unpublished security details.
* Do not include personal data. Redact user identifiers, email addresses, and free-text user content that is not needed for the argument.
* Where data from real users is unavoidable, redact or synthesise it and state clearly what was changed.
* Follow responsible disclosure for vulnerabilities: notify the affected vendor, allow a reasonable remediation window before publishing, and share sensitive detail privately with maintainers where needed.
* Do not publish working exploit code that could harm systems outside the described case.
* If you are unsure whether something is safe to publish, open an issue and ask first.

## 9. Review process and status

Contributions are reviewed by maintainers and, where possible, by community reviewers. The proposed review labels are:

| Status | Meaning |
| --- | --- |
| Submitted | Contribution received. |
| Under Review | Review is in progress. |
| Accepted | Meets the project's contribution requirements. |
| Evidence Reviewed | Supporting evidence has been examined. |
| Reproducibility Checked | Relevant procedures have been independently reproduced. |
| Needs Revision | Further information or changes are required. |

**Acceptance is not certification.** Acceptance into this library means that a contribution meets the project's documentation and review requirements. It does not certify that an agent, model, framework, or system is safe, reliable, secure, compliant, or fit for any purpose, and it is not an endorsement by any organisation. Review labels describe the review completed on a contribution, not a guarantee of system performance.

## 10. Contributor rights and originality

By submitting a contribution you confirm that:

* you have the legal right to submit the material, including any permissions required by your employer, collaborators, or institution;
* the material is your original work, or you have the right to submit it under the licences described in section 11, or you have permission and attribution in place;
* the contribution contains no confidential data, credentials, or personal data;
* you understand that accepted material is published publicly under those licences.

If any of these do not apply, please tell the maintainers before submitting.

## 11. Licensing

This project uses a dual licensing arrangement:

* [`LICENSE`](LICENSE) - the Apache License, Version 2.0 - applies to the source code, scripts, tooling, and other software in this repository.
* [`LICENSE-DOCS.md`](LICENSE-DOCS.md) - the Creative Commons Attribution 4.0 International (CC BY 4.0) licence - applies to documentation, research notes, assurance case descriptions, diagrams, and other non-code project content, unless a file states otherwise.

Third-party material retains its own licence and is not relicensed by this repository. If your contribution includes third-party material, identify it clearly, state its licence, and contribute it only where that licence permits it.

## 12. Conduct

* Be respectful, direct, and constructive. Critique the argument and the evidence, not the person.
* Assume good faith, and be open to changing your view.
* Disagreement is useful; personal attacks, harassment, discriminatory language, and bad-faith conduct are not.
* Respect confidentiality where an agreement, an employer's policy, or a responsible disclosure process requires it, and do not disclose information about other people without permission.
* Maintainers may close discussions or contributions that breach these expectations.

## 13. Getting help

If you are unsure whether your material fits, open an issue and describe it. Partial contributions, work in progress, and questions are welcome.

Thank you for helping build a shared, transparent, and evidence-based resource for the assurance of LLM-based agents.
