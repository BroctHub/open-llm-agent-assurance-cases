## Repository Structure

```text
open-llm-agent-assurance-cases/
├── README.md
├── CONTRIBUTING.md
├── LICENSE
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

Licensing information will be added after the project maintainers select and publish the applicable licence files. Please do not assume contributions are covered by a licence until the relevant licence is present in the repository.

## Join the Project

Contributions, feedback, research collaborations, and practical case studies are welcome. Start with GitHub Issues or submit a Pull Request.

The aim is to build a shared, transparent, and evidence-based resource for understanding and assuring LLM-based agents.
