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
**2787 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-09**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 663 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 665 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 438 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 651 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 599 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 807 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 328 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1281 |
| [Other LLM Security](papers.md#other-llm-security) | 188 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-09 | **How Trustworthy Are Partial Spoof Detectors? A Cross-Domain Operational Audit for Speaker Recognition**<br>Yash Sukhdeve, Ajan Ahmed, Masudul H. Imtiaz | Other LLM Security | [abstract](https://arxiv.org/abs/2612.15384) / [PDF](https://arxiv.org/pdf/2612.15384) |
| 2026-12-09 | **DP-RAG: Dual-Database Document Supply-Chain Poisoning in Retrieval-Augmented Generation**<br>Renugadevi N, Vignesh Kumar Kembu, Antonino Nocera, et al. | Adversarial ML, Poisoning &amp; Backdoors, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.15364) / [PDF](https://arxiv.org/pdf/2612.15364) |
| 2026-12-09 | **Anomalous API Request Detection using LLM-Assisted Factorized Naive Bayes**<br>Amir Mukeri, Ramesh Dhanalakota, Himanshu Gupta, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.15320) / [PDF](https://arxiv.org/pdf/2612.15320) |
| 2026-12-09 | **Authorizing Agent Tool Calls on Clean Model State**<br>Xu Zheng, Shouwei Gao, Chao Shi, et al. | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.15274) / [PDF](https://arxiv.org/pdf/2612.15274) |
| 2026-12-09 | **Graph-Coupled Cyber-Operations Planning: A Colored Petri-Net Planner over a Property-Graph Operational Memory**<br>Kristina Bodeman, Mattias Gaalnander, Dalton Duvio, et al. | Agent &amp; Tool Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.15265) / [PDF](https://arxiv.org/pdf/2612.15265) |
| 2026-12-09 | **LLM-Powered Intrusion Detection Systems for Unmanned Aerial Vehicles**<br>Cong Chi Nguyen, Tuan-Cuong Vuong, Mai Xuan Trang, et al. | Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.15196) / [PDF](https://arxiv.org/pdf/2612.15196) |
| 2026-12-09 | **What You Scan Is Not What You Consume: Charset-Induced Smuggling in LLM Application Pipelines (Extended Version)**<br>Zhongpu Chen, Rujin Liang, Zhenzhu Chen, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.10582) / [PDF](https://arxiv.org/pdf/2612.10582) |
| 2026-12-09 | **Knowledge Access Control for Large Language Models: Foundations, Frameworks, and Techniques**<br>Yi Sun, Yu Zheng, Zhengya Wu, et al. | Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.15133) / [PDF](https://arxiv.org/pdf/2612.15133) |
| 2026-12-09 | **SafeGuide: From Refusal to Positive Guidance, A Large-Scale Bilingual Dataset for LLM Safety Alignment**<br>Qingyuan Zhong, Zhan Yu, Jing Zhao, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.15066) / [PDF](https://arxiv.org/pdf/2612.15066) |
| 2026-12-09 | **Private in Isolation, Revealing in Sequence: Privacy Games for Multi-Turn LLM Prompts**<br>Ahmad Mohammadi, Ivan Habernal | Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.07555) / [PDF](https://arxiv.org/pdf/2612.07555) |
| 2026-12-09 | **Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution**<br>Rahul Chandelkar | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.12500) / [PDF](https://arxiv.org/pdf/2612.12500) |
| 2026-12-09 | **EviRepair: Evidence-Driven Agents for Reliable Vulnerability Repair**<br>Yilian Shi, Qingyu Liu, Tianyi Zhou, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2610.13491) / [PDF](https://arxiv.org/pdf/2610.13491) |
| 2026-12-09 | **GeoHyper: A Geometry-Constrained Hypernetwork for Context-Conditioned LoRA Generation in Multimodal Jailbreak Defense**<br>Xi Wang, Songlei Jian, Yiming Zhang, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.14611) / [PDF](https://arxiv.org/pdf/2612.14611) |
| 2026-12-09 | **AKRASIA: Stealthy Backdoor Attack on Reasoning-based Code LLMs**<br>Chua Jin Chou, Sarang Nambiar, Murali Srinivasan, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2609.01023) / [PDF](https://arxiv.org/pdf/2609.01023) |
| 2026-12-09 | **Safety Gates for Vision Language Agents That Act on Screenshots**<br>Orkhan Javadli, Anni Zimina, Javad Javadov | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.14401) / [PDF](https://arxiv.org/pdf/2612.14401) |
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
