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
**2758 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-08**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 654 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 658 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 435 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 645 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 596 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 801 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 324 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1268 |
| [Other LLM Security](papers.md#other-llm-security) | 183 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-08 | **What You Scan Is Not What You Consume: Charset-Induced Smuggling in LLM Application Pipelines (Extended Version)**<br>Zhongpu Chen, Rujin Liang, Zhenzhu Chen, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.10582) / [PDF](https://arxiv.org/pdf/2612.10582) |
| 2026-12-08 | **TAMAS: Benchmarking Adversarial Risks in Multi-Agent LLM Systems**<br>Ishan Kavathekar, Hemang Jain, Ameya Rathod, et al. | Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2511.05269) / [PDF](https://arxiv.org/pdf/2511.05269) |
| 2026-12-08 | **STAV: Validating Access-Control Vulnerabilities via Latent Policy Recovery and Witness-Guided State Exploration**<br>Wenyang Zhang, Huijuan Zhu, Changyu Dong | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.12784) / [PDF](https://arxiv.org/pdf/2612.12784) |
| 2026-12-08 | **LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring**<br>Baicheng Chen, Anirudh Satheesh, Lingzhi Yuan, et al. | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security | [abstract](https://arxiv.org/abs/2612.12681) / [PDF](https://arxiv.org/pdf/2612.12681) |
| 2026-12-08 | **Poisoning Multimodal RAG Through Visual Content Alone: Attacks, Analysis, and Defenses**<br>Rujin Liang, Siyuan Chen, Zhongpu Chen, et al. | Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.12639) / [PDF](https://arxiv.org/pdf/2612.12639) |
| 2026-12-08 | **The Shawshank Redemption of Embodied AI: Understanding and Benchmarking Indirect Environmental Jailbreaks**<br>Chunyang Li, Zifeng Kang, Junwei Zhang, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2511.16347) / [PDF](https://arxiv.org/pdf/2511.16347) |
| 2026-12-08 | **AgenticRepair: Multi-Faceted Program Context Engineering for Agentic Vulnerability Repair**<br>Michael Fu, Qiyue Mei, Patanamon Thongtanunam, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2607.29422) / [PDF](https://arxiv.org/pdf/2607.29422) |
| 2026-12-08 | **Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents**<br>Faouzi El Yagoubi, Alejandro Quintero, Ranwa Al Mallah | Other LLM Security | [abstract](https://arxiv.org/abs/2612.07857) / [PDF](https://arxiv.org/pdf/2612.07857) |
| 2026-12-08 | **Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution**<br>Rahul Chandelkar | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.12500) / [PDF](https://arxiv.org/pdf/2612.12500) |
| 2026-12-08 | **A Fix Is a Specification: Synthesizing Vulnerability Detection Rules with Provable Alert Bounds**<br>Ruitao Feng, Haifeng Shen, Zhenchang Xing, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.12464) / [PDF](https://arxiv.org/pdf/2612.12464) |
| 2026-12-08 | **Specification Before Generation: A Pre-Registered, Five-Model Paired Evaluation of a Specification Frame for LLM-Generated Code in Money, Time, Idempotency, and Access Tasks**<br>Sandeep Dhuri | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2609.23270) / [PDF](https://arxiv.org/pdf/2609.23270) |
| 2026-12-08 | **SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents**<br>Qiang Yu, Chuanyi Liu | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.12436) / [PDF](https://arxiv.org/pdf/2612.12436) |
| 2026-12-08 | **EconSecBench: Benchmarking the Economic Security of LLM Agents**<br>Samuele Marro, Vittorio Rivabella, Marcello Politi, et al. | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.12320) / [PDF](https://arxiv.org/pdf/2612.12320) |
| 2026-12-08 | **Layered Role Authorization for LLM-Enabled Smart-Home Assistants: Execution-Time Enforcement Against Prompt Injection**<br>Shazid Bin Zaman, Sohan Gyawali, Ciprian Popoviciu, et al. | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.12274) / [PDF](https://arxiv.org/pdf/2612.12274) |
| 2026-12-07 | **PIDSBench: Towards Solid Ground for Evaluating Provenance-based Intrusion Detection**<br>Lingzhi Wang | Agent &amp; Tool Security, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.12181) / [PDF](https://arxiv.org/pdf/2612.12181) |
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
