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
**2990 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-21**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 711 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 706 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 470 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 701 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 623 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 856 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 350 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1359 |
| [Other LLM Security](papers.md#other-llm-security) | 209 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-21 | **When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space**<br>Baiyang Dai, Yuanda Xu | Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.35476) / [PDF](https://arxiv.org/pdf/2612.35476) |
| 2026-12-21 | **Can AI Migrate Us to the Post-Quantum Era? A Survey of Trustworthy Cryptographic Asset Discovery, Migration, and Security Assurance**<br>Vishnu Narayanan Anilkumar, Abhijith Babu, Nandana Thilak | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.11211) / [PDF](https://arxiv.org/pdf/2612.11211) |
| 2026-12-21 | **SpiderSapien: Client-Centric Web Crawler and Security Scanner**<br>Eric Olsson, Benjamin Eriksson, Adam Doupé, et al. | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2609.02532) / [PDF](https://arxiv.org/pdf/2609.02532) |
| 2026-12-21 | **MotionLeak: Assessing Motion-Based Privacy Leakage in the Age of Multimodal Large Language Models**<br>Haojie Wu, Tianshuo Cong | Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.35017) / [PDF](https://arxiv.org/pdf/2612.35017) |
| 2026-12-21 | **Hybrid Semantic Structural Retrieval for In-Context Learning in LLM-Based Software Vulnerability Detection**<br>Junaid Akram, Orangzaib Khan, Rabail Asghar, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.34677) / [PDF](https://arxiv.org/pdf/2612.34677) |
| 2026-12-21 | **Usability as a Weapon: Attacking the Safety of LLM-Based Code Generation via Usability Requirements**<br>Yue Li, Xiao Li, Hao Wu, et al. | Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2605.10133) / [PDF](https://arxiv.org/pdf/2605.10133) |
| 2026-12-21 | **Provenance-Grounded Runtime Enforcement for Agentic SOC Assistants under Prompt Injection**<br>Georgios Koutidis, Nikolaos Kekatos, Theodoros Nestoridis, et al. | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.34533) / [PDF](https://arxiv.org/pdf/2612.34533) |
| 2026-12-21 | **Runtime Monitoring of Automated Cyber Response under Action-Dependent Evidence Loss**<br>Nikolaos Kekatos, Georgios Koutidis, Mihaela Curca, et al. | Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.34521) / [PDF](https://arxiv.org/pdf/2612.34521) |
| 2026-12-21 | **Evaluating Confidence Scores for LLM Entity Extraction from Cyber Threat Reports**<br>Jiahong Qian, Mingzhe Du, Jiayu Qian, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2610.20417) / [PDF](https://arxiv.org/pdf/2610.20417) |
| 2026-12-21 | **Causal Pathways of Residual Steering and Its Complementarity with Prompt Defenses Against Indirect Prompt Injection in Mixture-of-Experts Language Models**<br>Takufumi Abe, Chonho Lee | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.34443) / [PDF](https://arxiv.org/pdf/2612.34443) |
| 2026-12-21 | **REPLAIER: Investigation of Cross-platform Isolation and Monitoring Mechanisms for AI Agents**<br>Fabio Aliberti, Utkarsh Gupta, Lara Magdalena Lazier, et al. | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.34437) / [PDF](https://arxiv.org/pdf/2612.34437) |
| 2026-12-21 | **When Text Dominates: Understanding and Designing Dual-Key Backdoors in MLLMs**<br>Chenqing Zhu, Yanbo Dai, Junhao Dong, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.34403) / [PDF](https://arxiv.org/pdf/2612.34403) |
| 2026-12-21 | **Break the Brake, Not the Wheel: Untargeted Jailbreak via Entropy Maximization**<br>Mengqi He, Xinyu Tian, Xin Shen, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2605.10764) / [PDF](https://arxiv.org/pdf/2605.10764) |
| 2026-12-21 | **On the Privacy of LLMs: An Ablation Study**<br>Karima Makhlouf, Lamiaa Basyoni, Syed Khaderi, et al. | Privacy &amp; Data Leakage, Adversarial ML, Poisoning &amp; Backdoors, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2605.02255) / [PDF](https://arxiv.org/pdf/2605.02255) |
| 2026-12-21 | **High-Entropy Tokens as Failure Points in Vision-Language Models**<br>Mengqi He, Xinyu Tian, Xin Shen, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2512.21815) / [PDF](https://arxiv.org/pdf/2512.21815) |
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
