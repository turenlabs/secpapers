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
**2695 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-04**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 636 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 647 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 426 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 631 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 586 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 784 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 317 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1241 |
| [Other LLM Security](papers.md#other-llm-security) | 178 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-04 | **Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents**<br>Faouzi El Yagoubi, Alejandro Quintero, Ranwa Al Mallah | Other LLM Security | [abstract](https://arxiv.org/abs/2612.07857) / [PDF](https://arxiv.org/pdf/2612.07857) |
| 2026-12-04 | **Revisiting JBShield Against Adaptive GCG Attacks**<br>Kemal Derya, Berk Sunar | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2605.03095) / [PDF](https://arxiv.org/pdf/2605.03095) |
| 2026-12-04 | **$Z^2$-ACT: End-to-End Verifiable Agentic Intent Control for Open 6G RAN**<br>Sunder Ali Khowaja, Kapal Dev, George C. Alexandropoulos | Agent &amp; Tool Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2608.21049) / [PDF](https://arxiv.org/pdf/2608.21049) |
| 2026-12-04 | **On the Relative Security of Prompt Injection: Mechanised Definitions, Defences and Verdicts for LLM Agents (Extended Version)**<br>Brijesh Dongol | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security | [abstract](https://arxiv.org/abs/2611.11506) / [PDF](https://arxiv.org/pdf/2611.11506) |
| 2026-12-04 | **Private in Isolation, Revealing in Sequence: Privacy Games for Multi-Turn LLM Prompts**<br>Ahmad Mohammadi, Ivan Habernal | Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.07555) / [PDF](https://arxiv.org/pdf/2612.07555) |
| 2026-12-04 | **CouncilAttack: Red Teaming LLMs with a Deliberative Council over Fabricated Multi-Turn Dialogues**<br>Francisco J. Cortés-Delgado, Mario Rodríguez Béjar, Giulio Zizzo, et al. | Prompt Injection &amp; Jailbreaks, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.07401) / [PDF](https://arxiv.org/pdf/2612.07401) |
| 2026-12-04 | **What's in a Name? How Placeholder Entities Inflate Measured Privacy in Language Models**<br>Mayank Saxena | Privacy &amp; Data Leakage, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.07332) / [PDF](https://arxiv.org/pdf/2612.07332) |
| 2026-12-04 | **Suspicion of the user outlasts a refused jailbreak through a neural circuit in language models**<br>Keuntae Kim, Yong Suk Choi | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.07331) / [PDF](https://arxiv.org/pdf/2612.07331) |
| 2026-12-04 | **Whose CLIP Is It Anyway? Watermarking Contrastive Vision-Language Models via Prompt Preferences**<br>Akshit Jindal, Saket Anand, Chetan Arora, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.07253) / [PDF](https://arxiv.org/pdf/2612.07253) |
| 2026-12-04 | **ROK-FORTRESS: Measuring the Effect of Geopolitical Transcreation for National Security and Public Safety**<br>Michael S. Lee, Yash Maurya, Drew Rein, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2605.14152) / [PDF](https://arxiv.org/pdf/2605.14152) |
| 2026-12-04 | **ShiftShield: Detecting Jailbreak Attacks against Large Vision-Language Models via Monitoring Perception-to-Decision Safety Dynamics**<br>Hongyi Li, Chu Wang, Yang Yang, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.07106) / [PDF](https://arxiv.org/pdf/2612.07106) |
| 2026-12-04 | **Whispers of the One Ring: Backdooring LLMs through Hidden Token Distributions**<br>Chen Chen, Jiaxin Gao, Yuxuan Huang, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.07057) / [PDF](https://arxiv.org/pdf/2612.07057) |
| 2026-12-04 | **From Exploits to Guidelines: What LLMs Can and Cannot Automate in IoT Threat Intelligence**<br>Philipp Normann, Carlotta Tagliaro, Martina Lindorfer, et al. | Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.07019) / [PDF](https://arxiv.org/pdf/2612.07019) |
| 2026-12-04 | **Signals of Need: Evaluating LLM Agent Recognition and Adaptation to Vulnerability-Related Signals**<br>Herman Wandabwa, Arun K Lenin, Julian Garratt, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.06954) / [PDF](https://arxiv.org/pdf/2612.06954) |
| 2026-12-04 | **SoK: Security Benchmarking for Autonomous AI Agents**<br>Antony Samuel, Vignesh Kumar Kembu, Antonino Nocera, et al. | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security, Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.06948) / [PDF](https://arxiv.org/pdf/2612.06948) |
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
