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
**2586 papers** across **4 publication years**. Latest arXiv metadata update: **2026-11-27**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 605 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 625 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 410 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 602 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 561 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 762 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 306 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1193 |
| [Other LLM Security](papers.md#other-llm-security) | 167 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-11-27 | **Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks**<br>Samuel Simko, Punya Syon Pandey, Zhijing Jin, et al. | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.37917) / [PDF](https://arxiv.org/pdf/2611.37917) |
| 2026-11-27 | **Monitoring Activations for Real-Time Detection of Cyber Misuse**<br>Carlo Alfano, Adam Stein, Neil Gollapudi, et al. | Agent &amp; Tool Security, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.37857) / [PDF](https://arxiv.org/pdf/2611.37857) |
| 2026-11-27 | **Human Reviewers' Attitudes Toward LLM-generated Security Patches: A Controlled Experiment**<br>Emanuele Iannone, Maria Camporese, Nicolás E. Díaz Ferreyra, et al. | Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2611.37680) / [PDF](https://arxiv.org/pdf/2611.37680) |
| 2026-11-27 | **Physical Prompt Injection against VLM Planners for Robotic Manipulation**<br>S. M . Bhagya P. Samarakoon, M. A. Viraj J. Muthugala, W. K. R. Sachinthana, et al. | Prompt Injection &amp; Jailbreaks, Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2608.05715) / [PDF](https://arxiv.org/pdf/2608.05715) |
| 2026-11-27 | **From Denial to Detour: How Recovery Hints Enable Authorization Bypass in LLM Agents**<br>Zhuotao Lian, Ming-Feng Tsai, Tomohiro Morikawa, et al. | Agent &amp; Tool Security | [abstract](https://arxiv.org/abs/2611.37500) / [PDF](https://arxiv.org/pdf/2611.37500) |
| 2026-11-27 | **Exact Embedding Verification on an Edge NPU: Measurements and Deployment Constraints**<br>Georgios Feretzakis, Alexandros Papaspyridis | Other LLM Security | [abstract](https://arxiv.org/abs/2611.37400) / [PDF](https://arxiv.org/pdf/2611.37400) |
| 2026-11-27 | **BhashaGuard: Robust Transformer Models for Hindi Language under Stealthy Poisoning Attacks**<br>Koushik Layek, Yogender Kumar, Ramesh Naidu Laveti, et al. | Adversarial ML, Poisoning &amp; Backdoors, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.37357) / [PDF](https://arxiv.org/pdf/2611.37357) |
| 2026-11-27 | **Optimal Single-History Tokenization Disambiguation for Provably Secure Linguistic Steganography**<br>Feng Jiang | Other LLM Security | [abstract](https://arxiv.org/abs/2611.17091) / [PDF](https://arxiv.org/pdf/2611.17091) |
| 2026-11-27 | **Do LLMs Know Their Vulnerable Scenarios?**<br>Ziheng Peng, Huiqi Deng, Haoran Jin, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2607.23496) / [PDF](https://arxiv.org/pdf/2607.23496) |
| 2026-11-27 | **LineageForge: Large Language Model for Constructing Verifiable Smart Contract Vulnerability Datasets at Scale**<br>Yucheng Huang, Jinbo Wen, Jiawen Kang, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2611.37105) / [PDF](https://arxiv.org/pdf/2611.37105) |
| 2026-11-27 | **DefenseComposer: Knowledge-Guided Defense Stacking Against Indirect Prompt Injection**<br>Jiahe Chen, Mengdi Li, Junjie Huang, et al. | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security | [abstract](https://arxiv.org/abs/2611.37071) / [PDF](https://arxiv.org/pdf/2611.37071) |
| 2026-11-27 | **ChainVul: A Root-Cause-Chain-Based Vulnerability Benchmark for Precise LLM and Agent Assessment**<br>Tiantian Sun, Yuyang Xie, Jinlong He, et al. | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.37035) / [PDF](https://arxiv.org/pdf/2611.37035) |
| 2026-11-27 | **Skill or Threat? Risks and Scanner Gaps in the Large Language Model Skill Ecosystem**<br>Xinghao Gao, Xinhe Zhang, Yanxiang Mao, et al. | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.36948) / [PDF](https://arxiv.org/pdf/2611.36948) |
| 2026-11-27 | **Enhancing Protocol Fuzzing via LLM-Generated Semantic-Aware Mutators**<br>Keyi Wang, Yiutak Choi, Pengda Li, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2611.36867) / [PDF](https://arxiv.org/pdf/2611.36867) |
| 2026-11-27 | **Defending FCG-Based Malware Detectors Against Metamorphic Android Variants via LLM-Powered Code Refactoring**<br>Ngoc N. Tran, Noah Dahle, Bo Ni, et al. | Adversarial ML, Poisoning &amp; Backdoors, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.36820) / [PDF](https://arxiv.org/pdf/2611.36820) |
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
