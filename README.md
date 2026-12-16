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
**2872 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-15**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 685 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 682 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 456 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 672 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 613 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 822 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 339 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1315 |
| [Other LLM Security](papers.md#other-llm-security) | 199 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-15 | **From Runnable to Verifiable: An Independent Reproducibility Study of LLM/Agent-Driven Vulnerability Validation Artifacts**<br>Bo Chen | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2608.09567) / [PDF](https://arxiv.org/pdf/2608.09567) |
| 2026-12-15 | **DP-Prefix: Differentially Private Prefix Cache Sharing on LLM Serving Systems**<br>Seokjin Hwang, Kiwan Maeng | Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.23651) / [PDF](https://arxiv.org/pdf/2612.23651) |
| 2026-12-15 | **CyberDualEval: Measuring Dual-Use Cyber Risks in Frontier Language Models**<br>Magnus Saebo, Francesco Piccoli, Maxwell Watson, et al. | Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.30533) / [PDF](https://arxiv.org/pdf/2611.30533) |
| 2026-12-14 | **HiMAR: Rethinking CVE-to-CWE Mapping as Multi-Label Hierarchical Retrieval**<br>Ainaz Jamshidi, Lei Zhang | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.23344) / [PDF](https://arxiv.org/pdf/2612.23344) |
| 2026-12-14 | **Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games**<br>Ruiyang Xu, Shimeng Dai, Xinyu Qiu, et al. | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security | [abstract](https://arxiv.org/abs/2612.23339) / [PDF](https://arxiv.org/pdf/2612.23339) |
| 2026-12-14 | **SCoRe: Defending LLM Pre-Training Against Data Poisoning With Source-Conditioned Recovery**<br>Shenyang Huang, Aissatou Diallo, Gael Gendron, et al. | Safety, Alignment &amp; Misuse, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.23293) / [PDF](https://arxiv.org/pdf/2612.23293) |
| 2026-12-14 | **Sensitivity Is Not a Topic: A Topic-Decorrelated Arabic-English Benchmark for Prompt Data-Leakage Guardrails and the Shortcut It Still Contains**<br>Mustafa S. Aljumaily, Nawar S. Alseelawi | Privacy &amp; Data Leakage, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.23242) / [PDF](https://arxiv.org/pdf/2612.23242) |
| 2026-12-14 | **Vetting What AI Coding Agents Install: Threats, Requirements and a Reference Implementation**<br>Mohannad Alhanahnah, Yazan Boshmaf | Agent &amp; Tool Security, Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.23238) / [PDF](https://arxiv.org/pdf/2612.23238) |
| 2026-12-14 | **Multimodal Authority Routing for Inference-Time Jailbreak Defense**<br>Yuyu Guo, Hao Wu, Pengpeng Zeng, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.23209) / [PDF](https://arxiv.org/pdf/2612.23209) |
| 2026-12-14 | **Evidence-Bound Is Not Evidence-Sufficient: Quote-Gated Findings and In-Code Scope Enforcement in an LLM Security-Testing Agent**<br>Juhani Merilehto | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.23195) / [PDF](https://arxiv.org/pdf/2612.23195) |
| 2026-12-14 | **Would It Say That About Any System? Swap Tests Expose Generic Credit in LLM Threat-Model Evaluation**<br>Samrudh Vandakudari, Pranav Aggarwal | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.23106) / [PDF](https://arxiv.org/pdf/2612.23106) |
| 2026-12-14 | **VulRef: Historical Fixes as References Help LLMs Tell Vulnerable Code from Its Patch**<br>Wenjing Cai, Hao Han, Weisong Sun, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.23103) / [PDF](https://arxiv.org/pdf/2612.23103) |
| 2026-12-14 | **Gradient-Guided Smoothing for LLM Safety Defense**<br>Yuxuan Gu, Xiaocheng Feng, Kun Zhu, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.22423) / [PDF](https://arxiv.org/pdf/2612.22423) |
| 2026-12-14 | **Scaling Long-Horizon Cyber Red-Teaming Capabilities for Frontier LLMs**<br>Sheng Guo, Sheng He, Shuo Li, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.11046) / [PDF](https://arxiv.org/pdf/2612.11046) |
| 2026-12-14 | **Watermarking Post-Trained Language Models on the Entropy Frontier**<br>Zheng Gao, Xiaoyu Li, Feng Xu, et al. | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.22262) / [PDF](https://arxiv.org/pdf/2612.22262) |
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
