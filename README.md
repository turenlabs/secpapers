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
**2771 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-08**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 656 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 661 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 438 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 646 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 597 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 803 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 327 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1273 |
| [Other LLM Security](papers.md#other-llm-security) | 186 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-08 | **ARGOT: Detecting Zero-Day Vulnerabilities via Natural-Language Intermediate Representation**<br>Zhijie Liu, Xinyou Huang, Linxi Jiang, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.13651) / [PDF](https://arxiv.org/pdf/2612.13651) |
| 2026-12-08 | **Revising the NIST Taxonomy of Defenses Against Prompt Injection and Jailbreaking: A Systematic Review**<br>Pedro H. Barcha Correia, Ryan W. Achjian, Diego E. G. Caetano de Oliveira, et al. | Prompt Injection &amp; Jailbreaks, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2601.22240) / [PDF](https://arxiv.org/pdf/2601.22240) |
| 2026-12-08 | **Heimdal: A PII Masking Model That Outperforms OpenAI's Privacy Filter and GLiNER2**<br>Umair Mehmood Imam | Privacy &amp; Data Leakage, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.13614) / [PDF](https://arxiv.org/pdf/2612.13614) |
| 2026-12-08 | **Rethinking LLM-based Web Vulnerability Scanning with Bounded Agency**<br>Gianluca De Stefano, Aleksei Stafeev, Prerak Mittal, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.13578) / [PDF](https://arxiv.org/pdf/2612.13578) |
| 2026-12-08 | **MindReader: Using LLMs to Encourage Memorable and Secure Password Replacement**<br>Anna Gerchanovsky, Lujo Bauer, Michael K. Reiter | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2607.12148) / [PDF](https://arxiv.org/pdf/2607.12148) |
| 2026-12-08 | **Black-Box Inference of LLM Architectural Properties with Restrictive API Access**<br>Christopher Ellis, Shreyas Chaudhari, Mei-Yu Wang, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2607.01313) / [PDF](https://arxiv.org/pdf/2607.01313) |
| 2026-12-08 | **Shadows Bypassing the Perimeter: An Empirical Study of an Unauthorized LLM Agent Deployment and Privilege Abuse in AI4Science HPC**<br>Yiyi Wang, Xinming Xu, Zhao-Rui Peng, et al. | Agent &amp; Tool Security, Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.13458) / [PDF](https://arxiv.org/pdf/2612.13458) |
| 2026-12-08 | **f-GRPO and Beyond: Divergence-Based Reinforcement Learning Algorithms for General LLM Alignment**<br>Rajdeep Haldar, Lantao Mei, Guang Lin, et al. | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2602.05946) / [PDF](https://arxiv.org/pdf/2602.05946) |
| 2026-12-08 | **One Bad Apple Spoils the Bunch: Tracing and Repairing Stealthily Poisoned Memory in LLM Agents**<br>Hao Sui, Xiaojun Jia, Jiale Zhang, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.13381) / [PDF](https://arxiv.org/pdf/2612.13381) |
| 2026-12-08 | **KeyholeBench: Reducing Evaluation Awareness with Least Privilege**<br>Jason Kao | Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.13308) / [PDF](https://arxiv.org/pdf/2612.13308) |
| 2026-12-08 | **Securing LLM-Based Resume Parsing Systems from Adversarial Document Threats**<br>Sai Yashwant, Siddhartha Jain, Shreyash Gupta, et al. | Prompt Injection &amp; Jailbreaks, Privacy &amp; Data Leakage, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.13226) / [PDF](https://arxiv.org/pdf/2612.13226) |
| 2026-12-08 | **A dataset of phishing and legitimate emails with human classification judgments and psychometric profiles**<br>Giuseppe Desolda, Andrea Esposito, Francesco Greco, et al. | Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.13187) / [PDF](https://arxiv.org/pdf/2612.13187) |
| 2026-12-08 | **Privacy Auditing with Zero (0) Training Run**<br>Tudor Cebere, Mathieu Even, Linus Bleistein, et al. | Privacy &amp; Data Leakage, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2605.14591) / [PDF](https://arxiv.org/pdf/2605.14591) |
| 2026-12-08 | **Quality-Aware Fragile Watermarking for Tamper-Sensitive Verification of LLM Outputs**<br>Zheng Chen, Zhirui Wang | Other LLM Security | [abstract](https://arxiv.org/abs/2612.09855) / [PDF](https://arxiv.org/pdf/2612.09855) |
| 2026-12-08 | **Eggshell: Benchmarking Automated Attacks on AI Agents with Threat Snapshots**<br>Mateo Rojas-Carulla, Julia Bazińska, Henrique Da Silva Gameiro, et al. | Prompt Injection &amp; Jailbreaks, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.09713) / [PDF](https://arxiv.org/pdf/2612.09713) |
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
