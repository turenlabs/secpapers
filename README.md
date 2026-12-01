<div align="center">

# SecPapers

**A living, searchable catalog of large language model security research.**

[![Update papers](https://github.com/turenlabs/secpapers/actions/workflows/update.yml/badge.svg)](https://github.com/turenlabs/secpapers/actions/workflows/update.yml)
[![CI](https://github.com/turenlabs/secpapers/actions/workflows/ci.yml/badge.svg)](https://github.com/turenlabs/secpapers/actions/workflows/ci.yml)
[![Explore](https://img.shields.io/badge/explore-live%20index-1e7bff.svg)](https://turenlabs.github.io/secpapers/)
[![License: MIT](https://img.shields.io/badge/License-MIT-0f766e.svg)](LICENSE)
[![Data: JSON + CSV](https://img.shields.io/badge/data-JSON%20%2B%20CSV-334155.svg)](data)

[Explore the web index](https://turenlabs.github.io/secpapers/) | [Browse all papers](papers.md) | [Use the dataset](data/papers.json) | [Methodology](docs/methodology.md) | [Suggest a paper](https://github.com/turenlabs/secpapers/issues/new?template=paper.yml)

</div>

SecPapers tracks both sides of LLM security: research that makes language
models safer, and research that applies language models to cybersecurity. It
queries arXiv every day, applies a transparent relevance filter, deduplicates
paper revisions, and regenerates this repository from stable source data.

## At a glance

<!-- SECPAPERS:STATS:START -->
**2616 papers** across **4 publication years**. Latest arXiv metadata update: **2026-11-30**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 618 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 630 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 414 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 610 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 568 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 764 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 307 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1204 |
| [Other LLM Security](papers.md#other-llm-security) | 170 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-11-30 | **SelfGuard: Self-Supervised Deviation Modeling for Multi-Modal Jailbreak Detection**<br>Chenchen Jing, Hongli Guo, Huarong Jia, et al. | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2611.41910) / [PDF](https://arxiv.org/pdf/2611.41910) |
| 2026-11-30 | **Train Once, Transfer Where? Better Alignment Does Not Mean Better Probe Transfer**<br>Engin Deniz Alpman, Hüseyin Oktay Altun | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2611.41870) / [PDF](https://arxiv.org/pdf/2611.41870) |
| 2026-11-30 | **LLMs Leak Secrets Through Unrelated Outputs**<br>Kayshav Bhardwaj, Yigitcan Kaya, Christopher Kruegel, et al. | Prompt Injection &amp; Jailbreaks, Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2611.41785) / [PDF](https://arxiv.org/pdf/2611.41785) |
| 2026-11-30 | **Kerkoporta: Injecting Structured-Output Backdoors in Reasoning Coding Agents**<br>Georgios Syros, Blake Bullwinkel, Alina Oprea, et al. | Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2611.00138) / [PDF](https://arxiv.org/pdf/2611.00138) |
| 2026-11-30 | **Controlled Autonomy for Agentic AI: A Layer-by-Layer Evaluation of Policy Enforcement, Cryptographic Identity and Isolation**<br>Hisham Ali, Vasileios Mavroeidis, Nikolaos Pitropakis, et al. | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.41714) / [PDF](https://arxiv.org/pdf/2611.41714) |
| 2026-11-30 | **Behavioral Skill Reconstruction: Cloning Hidden Functionality from LLM Agent Skills with SkillClone**<br>Peichun Hua, Haoxuan Xu, Mengyuan Li | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security | [abstract](https://arxiv.org/abs/2608.04192) / [PDF](https://arxiv.org/pdf/2608.04192) |
| 2026-11-30 | **Security-First Evaluation of Text-to-Terraform: Benchmarking LLMs and SLMs for Secure IaC Generation**<br>Francis Luis Santos Vargas, Rodrigo Brandão Mansilha, Diego Kreutz | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2608.02672) / [PDF](https://arxiv.org/pdf/2608.02672) |
| 2026-11-30 | **Injecting Falsehoods: Adversarial Man-in-the-Middle Attacks Undermining Factual Recall in LLMs**<br>Alina Fastowski, Bardh Prenkaj, Yuxiao Li, et al. | Prompt Injection &amp; Jailbreaks, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2511.05919) / [PDF](https://arxiv.org/pdf/2511.05919) |
| 2026-11-30 | **AgentDoG2: An Efficient Alignment Framework for Emergent Risk in Long-Horizon Agent Tasks**<br>Dongrui Liu, Qingyu Liu, Tianyi Zhou, et al. | Agent &amp; Tool Security, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.41434) / [PDF](https://arxiv.org/pdf/2611.41434) |
| 2026-11-30 | **Securing Computer-Use Agents Against Branch Steering Attacks**<br>Giulio Zingrillo, Hanna Foerster, Ilia Shumailov, et al. | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security | [abstract](https://arxiv.org/abs/2610.03089) / [PDF](https://arxiv.org/pdf/2610.03089) |
| 2026-11-30 | **Whose Assessment of Distress? Community Perspectives and LLM Alignment on Well-Being Posts**<br>Andrew Aquilina, Xiang Lorraine Li, Yu-Ru Lin | Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2608.29446) / [PDF](https://arxiv.org/pdf/2608.29446) |
| 2026-11-30 | **JailFlowEval: A Workflow-Safety Benchmark for LLM-Driven Enterprise Service Workflows**<br>Zhichao Liu, Haining Yu, Wenbo Pan, et al. | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.41281) / [PDF](https://arxiv.org/pdf/2611.41281) |
| 2026-11-30 | **Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation**<br>Xiaokun Yang, Jian Liang, Yesheng Liu, et al. | Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.41116) / [PDF](https://arxiv.org/pdf/2611.41116) |
| 2026-11-30 | **Can the Audit Trail Be Trusted? Testing Clinical Governance Requirements in a Contained Multi-Agent LLM Pipeline**<br>Anas H. Alzahrani, Omar F. Alaskar | Agent &amp; Tool Security | [abstract](https://arxiv.org/abs/2611.40996) / [PDF](https://arxiv.org/pdf/2611.40996) |
| 2026-11-30 | **The Context Flywheel: Growing an Enterprise Security Brain from Its Own Investigations**<br>Boris Plotnikov, Ben Benhemo, Gal Engelberg, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2611.40842) / [PDF](https://arxiv.org/pdf/2611.40842) |
<!-- SECPAPERS:LATEST:END -->

## Scope

Included work must mention an LLM or language-model concept and a concrete
security, safety, privacy, abuse, or cyber-defense concept in its title or
abstract. The taxonomy covers:

- Prompt injection and jailbreaks
- Agent and tool security
- Privacy, memorization, and data leakage
- Model safety, alignment, and misuse
- Adversarial attacks, poisoning, and backdoors
- Vulnerability discovery and secure software
- Malware, phishing, and threat intelligence
- Security evaluation, benchmarks, and red teaming

The catalog is automated discovery, not a quality ranking or endorsement. See
[the methodology](docs/methodology.md) for the query, scoring rules, known
limitations, and correction process.

## How it works

```text
arXiv Atom API
      |
      v
query + pagination -> relevance scoring -> revision deduplication
      |                                          |
      +-------------------> data/papers.json <---+
                                  |
                                  v
            README.md + papers.md + CSV + web index
```

The collector uses only the Python standard library. There is no package
installation step and no runtime dependency lockfile to maintain.

```bash
# Run tests
python3 -m unittest discover -s tests -v

# Fetch recent papers and regenerate every output
python3 scripts/collect.py

# Regenerate Markdown and CSV without network access
python3 scripts/collect.py --render-only
```

Search terms and taxonomy rules live in [`config/topics.json`](config/topics.json).
The canonical record format is documented by
[`data/schema.json`](data/schema.json). Updates run daily at 06:17 UTC and can
also be started manually from the Actions tab.

## Data use

- [`data/papers.json`](data/papers.json) is the canonical, stable dataset.
- [`data/papers.csv`](data/papers.csv) is convenient for spreadsheets and analysis.
- [`papers.md`](papers.md) is the human-readable catalog grouped by topic.
- [`docs/data`](docs/data) contains compact, generated payloads for the
  [SecPapers web index](https://turenlabs.github.io/secpapers/).
- Each record links to the authoritative arXiv abstract and PDF.
- Paper titles, abstracts, and author metadata remain attributable to their
  respective authors and are not relicensed by this repository's MIT license.

## Contributing

False positives, missing papers, taxonomy improvements, and collector fixes are
welcome. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a pull request.

## Acknowledgments

Paper metadata is provided by the [arXiv API](https://info.arxiv.org/help/api/).
SecPapers is not affiliated with or endorsed by arXiv. Please cite the original
authors and papers when using this catalog in research.
