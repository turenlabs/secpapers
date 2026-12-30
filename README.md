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
**3102 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-29**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 745 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 734 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 488 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 721 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 644 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 883 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 359 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1403 |
| [Other LLM Security](papers.md#other-llm-security) | 223 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-29 | **LoRA Fine-Tuning of Small Language Models for CWE-Aware Software Vulnerability Detection: A Comparative Study of Four Instruction-Tuned Models**<br>Chamara Vishwajith, Viranga Weerabandara, Kavindu Rathnayaka, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.47034) / [PDF](https://arxiv.org/pdf/2612.47034) |
| 2026-12-29 | **Suppressed, Not Removed: Clean Mentions Confine a Pretraining Backdoor to Where Its Poisons Sat**<br>Adilet Metinov | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.29300) / [PDF](https://arxiv.org/pdf/2612.29300) |
| 2026-12-29 | **CEE: An Inference-Time Jailbreak Defense for Embodied Intelligence via Subspace Concept Rotation**<br>Jirui Yang, Zheyu Lin, Zhihui Lu, et al. | Prompt Injection &amp; Jailbreaks, Adversarial ML, Poisoning &amp; Backdoors, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2504.13201) / [PDF](https://arxiv.org/pdf/2504.13201) |
| 2026-12-29 | **CyberClear: A Benchmark for LLM Agent Systems on APT Attack Chain Provenance**<br>Qi Chen, Fushuo Huo, Hangli Shen, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2609.32424) / [PDF](https://arxiv.org/pdf/2609.32424) |
| 2026-12-29 | **Delete-to-Deceive: Weaponizing Prompt Injection Sanitizers in LLM Agents**<br>Weixian Deng, Zhiwei Xu, Xiaolin Peng, et al. | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.46389) / [PDF](https://arxiv.org/pdf/2612.46389) |
| 2026-12-29 | **Flipping Minds by Flipping Bits: Decision-Level Cognitive Hijacking of Large Language Models**<br>Yu Yan, Jiahao Chen, Siqi Lu, et al. | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2607.25227) / [PDF](https://arxiv.org/pdf/2607.25227) |
| 2026-12-29 | **CanaryIPI: Turning Model Susceptibility into a Defense against Visual Indirect Prompt Injection**<br>Weikai Lu, Ziqian Zeng, Jiatai Zhou, et al. | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.46006) / [PDF](https://arxiv.org/pdf/2612.46006) |
| 2026-12-29 | **How Reliable Is Your Jailbreak Judge? Calibration and Adversarial Robustness of Automated ASR Scoring**<br>Yang Gao | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2606.25487) / [PDF](https://arxiv.org/pdf/2606.25487) |
| 2026-12-29 | **Domain-Specific Attacks are Necessary for Measuring Agent Robustness**<br>Eman Maali, Matthew Wicker | Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.45896) / [PDF](https://arxiv.org/pdf/2612.45896) |
| 2026-12-29 | **No Attack Required: Semantic Fuzzing for Specification Violations in Agent Skills**<br>Ying Li, Hongbo Wen, Yanju Chen, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2605.13044) / [PDF](https://arxiv.org/pdf/2605.13044) |
| 2026-12-29 | **Beyond Attack Success Rates: Understanding and Evaluating Cross-Agent Attacks with MASRange**<br>Nahom Birhan, Nanzi Yang, Daniel Takabi | Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.45723) / [PDF](https://arxiv.org/pdf/2612.45723) |
| 2026-12-28 | **ENS-LLM-IDS: Ensembles of Large Language Models for Network Intrusion Detection**<br>Mustafa Abdallah | Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.45647) / [PDF](https://arxiv.org/pdf/2612.45647) |
| 2026-12-28 | **When LLM Decompilers Recompile More and Preserve Less**<br>Chang Liu, Edward Raff, Kristopher Micinski | Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2609.05370) / [PDF](https://arxiv.org/pdf/2609.05370) |
| 2026-12-28 | **Trident : How to Break Deep Reinforcement Learning Cyber Defenses (Agentic)**<br>Ryozo Masukawa, Ian Bryant, Armita Kazeminajafabadi, et al. | Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2608.04317) / [PDF](https://arxiv.org/pdf/2608.04317) |
| 2026-12-28 | **On the Relative Security of Prompt Injection: Mechanised Definitions, Defences and Verdicts for LLM Agents (Extended Version)**<br>Brijesh Dongol | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security, Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2611.11506) / [PDF](https://arxiv.org/pdf/2611.11506) |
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
