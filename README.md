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
**2929 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-17**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 701 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 694 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 463 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 689 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 620 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 839 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 344 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1340 |
| [Other LLM Security](papers.md#other-llm-security) | 202 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-17 | **Entropy-Weighted Window Coverage for Auditing Language Model Watermarks**<br>Jun Yang | Safety, Alignment &amp; Misuse, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.29372) / [PDF](https://arxiv.org/pdf/2612.29372) |
| 2026-12-17 | **Negotiation-Based Attacks on Language Model Agents**<br>Abhimanyu Hans, Octavian Suciu, Kassem Fawaz, et al. | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.29325) / [PDF](https://arxiv.org/pdf/2612.29325) |
| 2026-12-17 | **Suppressed, Not Removed: Clean Mentions of a Trigger Raise the Poisoning Threshold but Leave the Backdoor Hidden**<br>Adilet Metinov | Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.29300) / [PDF](https://arxiv.org/pdf/2612.29300) |
| 2026-12-17 | **Structured Narratives Undermine Safety Alignment in Multimodal Large Language Models**<br>Rui Yang Tan, Yujia Hu, Roy Ka-Wei Lee | Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2603.21697) / [PDF](https://arxiv.org/pdf/2603.21697) |
| 2026-12-17 | **Instruction Competition: Behavior-Guided Attention Signals for Hierarchy-Aware Prompt-Injection Detection**<br>Wenxuan Li, Shuo Zhang, Jialei Fan, et al. | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.29076) / [PDF](https://arxiv.org/pdf/2612.29076) |
| 2026-12-17 | **Bless Me, for I Have OSINT: A Multi-Source Data Set of Bilingual Cybersecurity News Articles with LLM-Extracted Named Entities**<br>Max Landauer, Elisabeth Woisetschläger, Peter Leitmann, et al. | Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.28960) / [PDF](https://arxiv.org/pdf/2612.28960) |
| 2026-12-17 | **Agent Hacks Agents: Autoresearch Discovers Vulnerabilities in Production Agents**<br>Xutao Mao, Rui Qian, Xiang Zheng, et al. | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2607.11698) / [PDF](https://arxiv.org/pdf/2607.11698) |
| 2026-12-17 | **VLMVaccine: A Defense Against Jailbreak Attacks on Vision-Language Models Preserving Legitimate Functionality and Inference Efficiency**<br>Hongyi Miao, Jun Jia, Wei Sun, et al. | Prompt Injection &amp; Jailbreaks, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.28757) / [PDF](https://arxiv.org/pdf/2612.28757) |
| 2026-12-17 | **Two-Stage Hidden-State Safety Monitoring for Masked Diffusion Language Models**<br>Dat Nguyen, Thong Bach, Truyen Tran | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.28745) / [PDF](https://arxiv.org/pdf/2612.28745) |
| 2026-12-17 | **"You're Right, Let Me Fix It": How LLM Agents Damage Correct Work When Falsely Accused**<br>Xutao Mao, Rui Qian, Longxiang Wang, et al. | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2609.32616) / [PDF](https://arxiv.org/pdf/2609.32616) |
| 2026-12-17 | **MetaGrail: An Agent Guardrail via Meta-Reasoning over Meta-Knowledge**<br>Weidi Luo, Tianao Song, Hao Li, et al. | Privacy &amp; Data Leakage, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.28644) / [PDF](https://arxiv.org/pdf/2612.28644) |
| 2026-12-17 | **Explicit authorization scope improves LLM-based permission checking in coding agents**<br>Shimeng Yang, Changjian Zhou, Chuan Qin, et al. | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2611.39420) / [PDF](https://arxiv.org/pdf/2611.39420) |
| 2026-12-17 | **Adaptive Agents Under Layered Defenses: A Live Empirical Study of Cyber Attacks, Detection, and Investigation**<br>Jiandong Jin, Xiao Han, Hanlin Jiang, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.24947) / [PDF](https://arxiv.org/pdf/2612.24947) |
| 2026-12-17 | **Introducing SHARP: Autonomous, Host-Agnostic Behavioural Detection from Raw Endpoint Telemetry**<br>Even Eilertse, Vasileios Mavroeidis, Gudmund Grov | Agent &amp; Tool Security, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.28412) / [PDF](https://arxiv.org/pdf/2612.28412) |
| 2026-12-17 | **Rethinking LLM-based Web Vulnerability Scanning with Bounded Agency**<br>Gianluca De Stefano, Aleksei Stafeev, Prerak Mittal, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.13578) / [PDF](https://arxiv.org/pdf/2612.13578) |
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
