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
**2907 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-16**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 694 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 691 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 460 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 679 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 616 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 833 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 342 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1330 |
| [Other LLM Security](papers.md#other-llm-security) | 202 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-16 | **Measuring LLM Agent Defenses by Layer: Layer-Resolved Measurement and Envelope-LLM-Agent Tri-Layer Framework**<br>Yuelin Han | Agent &amp; Tool Security, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.23844) / [PDF](https://arxiv.org/pdf/2611.23844) |
| 2026-12-16 | **Confidently Noncompliant: Limits of Uncertainty-Based Monitoring for Delegated LLM Agents**<br>Aymen Fakhreddine | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.26947) / [PDF](https://arxiv.org/pdf/2612.26947) |
| 2026-12-16 | **Control Protocols for Mitigating Covert Malicious Fine-tuning Attacks from Internally Deployed Agents**<br>Titus Buckworth, Yulia Volkova, Raja Mehta Moreno, et al. | Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.26858) / [PDF](https://arxiv.org/pdf/2612.26858) |
| 2026-12-16 | **Malicious Thoughts: Compiling Malware into Language Models without Training**<br>William Fleshman, Joseph Lucas | Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.26854) / [PDF](https://arxiv.org/pdf/2612.26854) |
| 2026-12-16 | **Multimodal Authority Routing for Inference-Time Jailbreak Defense**<br>Yuyu Guo, Hao Wu, Pengpeng Zeng, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.23209) / [PDF](https://arxiv.org/pdf/2612.23209) |
| 2026-12-16 | **SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents**<br>Qiang Yu, Chuanyi Liu | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.12436) / [PDF](https://arxiv.org/pdf/2612.12436) |
| 2026-12-16 | **SCAMBRIDGE: Bridging Language Models and Humans in Scam Detection through Psychological Techniques**<br>Zhiqi Wang, Yichi Zhang, Xiaozhi Yang, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.26774) / [PDF](https://arxiv.org/pdf/2612.26774) |
| 2026-12-16 | **Evaluating Large Language Models for Multilingual Vulnerability Detection at Dual Granularities**<br>Honglin Shu, Michael Fu, Junji Yu, et al. | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2506.07503) / [PDF](https://arxiv.org/pdf/2506.07503) |
| 2026-12-16 | **AgentTrickster: Adaptive Issue Generation for Vulnerability Induction Through Coding Agents**<br>Saleha Muzammil, Pascal Joos, Wajih Ul Hassan, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.26660) / [PDF](https://arxiv.org/pdf/2612.26660) |
| 2026-12-16 | **Indirect Prompt Injection in LLM-Assisted Digital Forensics: A Taxonomy of Anti-Forensic Evidence Manipulation**<br>Frank Breitinger, Jan Gruber, Christopher Hargreaves, et al. | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2610.29747) / [PDF](https://arxiv.org/pdf/2610.29747) |
| 2026-12-16 | **Akvan: An AI Worm with no Off Switch - and No Clear Way to Find One**<br>Yoel Rodrigues, Nikhilesh Singh, Alessandro Pegoraro, et al. | Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.24445) / [PDF](https://arxiv.org/pdf/2612.24445) |
| 2026-12-16 | **EnchTable: Unified Safety Alignment Transfer in Fine-tuned Large Language Models**<br>Jialin Wu, Kecen Li, Zhicong Huang, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2511.09880) / [PDF](https://arxiv.org/pdf/2511.09880) |
| 2026-12-16 | **When Code Crosses Borders: A Security-Centric Study of LLM-based Code Translation**<br>Hailong Chang, Guozhu Meng, Shuhui Xiao, et al. | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2509.06504) / [PDF](https://arxiv.org/pdf/2509.06504) |
| 2026-12-16 | **SoK: A Claim-Level Evidence Map of LLM-Assisted Vulnerability Discovery and Its Transfer Limits**<br>Thorsten Weber | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.26154) / [PDF](https://arxiv.org/pdf/2612.26154) |
| 2026-12-16 | **Delegation Is the Attack Surface: Indirect Prompt Injection as Forgery in Coding Agents**<br>Yang Gao, Wei Li | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.26127) / [PDF](https://arxiv.org/pdf/2612.26127) |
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
