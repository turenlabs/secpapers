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
**2884 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-15**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 688 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 683 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 459 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 675 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 614 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 826 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 340 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1319 |
| [Other LLM Security](papers.md#other-llm-security) | 200 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-15 | **Multi-Agent Zero Trust Framework for Cyber Attacks Detection and Mitigation**<br>Shovan Roy, Lopamudra Praharaj, Maanak Gupta | Agent &amp; Tool Security, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.25038) / [PDF](https://arxiv.org/pdf/2612.25038) |
| 2026-12-15 | **Why Formal Monitors Fail: Attack Distribution Entropy as a Coverage Bound for LTL-Based LLM Agent Safety**<br>Ruiyang Zhang | Agent &amp; Tool Security | [abstract](https://arxiv.org/abs/2608.01388) / [PDF](https://arxiv.org/pdf/2608.01388) |
| 2026-12-15 | **Adaptive Agents Under Layered Defenses: A Live Empirical Study of Cyber Attacks, Detection, and Investigation**<br>Jiandong Jin, Xiao Han, Hanlin Jiang, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.24947) / [PDF](https://arxiv.org/pdf/2612.24947) |
| 2026-12-15 | **Debate to Deceive: Poisoning LLM's Fact-Checking via Game-Theoretic Multi-Agent Debate**<br>Liting Huang, Huizhi Liang, Yi Lei, et al. | Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2611.08756) / [PDF](https://arxiv.org/pdf/2611.08756) |
| 2026-12-15 | **Confidence-Routed Cascades From Encoders to Large Language Models for Fast Detection of Unsafe and Jailbreak Prompts**<br>Abdulazeez Mohammed, Narin Bilal, Buse Yaren Kazangirler, et al. | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.24715) / [PDF](https://arxiv.org/pdf/2612.24715) |
| 2026-12-15 | **Crossing the Margin Cliff: Toward Relearn-Robust LLM Unlearning via Margin Calibration**<br>Xiangyu Yin, Jiaxu Liu, Zhen Chen, et al. | Privacy &amp; Data Leakage, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2607.27836) / [PDF](https://arxiv.org/pdf/2607.27836) |
| 2026-12-15 | **SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents**<br>Qiang Yu, Chuanyi Liu | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.12436) / [PDF](https://arxiv.org/pdf/2612.12436) |
| 2026-12-15 | **Evaluating Confidence Scores for LLM Entity Extraction from Cyber Threat Reports**<br>Jiahong Qian, Mingzhe Du, Jiayu Qian, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2610.20417) / [PDF](https://arxiv.org/pdf/2610.20417) |
| 2026-12-15 | **PairLens: Uncloaking the Secret Representation Space of Linearly Obfuscated LLMs**<br>Shiyu Miao, Ziyi Wu, Zirui Huang, et al. | Privacy &amp; Data Leakage, Adversarial ML, Poisoning &amp; Backdoors, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.24450) / [PDF](https://arxiv.org/pdf/2612.24450) |
| 2026-12-15 | **Akvan: An AI Worm with no Off Switch --- and No Clear Way to Find One**<br>Yoel Rodrigues, Nikhilesh Singh, Alessandro Pegoraro, et al. | Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.24445) / [PDF](https://arxiv.org/pdf/2612.24445) |
| 2026-12-15 | **HeavyWater and SimplexWater: Distortion-Free LLM Watermarks for Low-Entropy Next-Token Predictions**<br>Dor Tsur, Carol Xuan Long, Claudio Mayrink Verdun, et al. | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2506.06409) / [PDF](https://arxiv.org/pdf/2506.06409) |
| 2026-12-15 | **Defense-in-Depth at the Perception-Reasoning Interface of LLM-Centric Agentic UAV Swarms**<br>Mohammadhossein Homaei, Yousef Emami, Sajad Homayoun, et al. | Agent &amp; Tool Security | [abstract](https://arxiv.org/abs/2610.03319) / [PDF](https://arxiv.org/pdf/2610.03319) |
| 2026-12-15 | **When Code Crosses Borders: A Security-Centric Study of LLM-based Code Translation**<br>Hailong Chang, Guozhu Meng, Shuhui Xiao, et al. | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2509.06504) / [PDF](https://arxiv.org/pdf/2509.06504) |
| 2026-12-15 | **Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy**<br>Sanghyeok Park, Ik-hwan Kim, Soohyuk Jang, et al. | Prompt Injection &amp; Jailbreaks, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.23993) / [PDF](https://arxiv.org/pdf/2612.23993) |
| 2026-12-15 | **jina-decision-v1: Efficient Decisions from a Token the Language Model Never Generates**<br>Antonis Krasakis, Emilia Garcia Casademont, Feng Wang, et al. | Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.23866) / [PDF](https://arxiv.org/pdf/2612.23866) |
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
