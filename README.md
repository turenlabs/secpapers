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
**2642 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-01**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 625 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 633 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 418 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 619 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 574 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 774 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 311 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1219 |
| [Other LLM Security](papers.md#other-llm-security) | 170 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-01 | **How Not to Anonymize Search Logs**<br>Kareem Amin, Alessandro Epasto, Alex Kulesza, et al. | Privacy &amp; Data Leakage, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.02344) / [PDF](https://arxiv.org/pdf/2612.02344) |
| 2026-12-01 | **AETHON: Deterministic Pre-Inference Defense for LLM Prompt Injection**<br>Leonardo Bruscagini de Lima, Jorge Valverde-Rebaza, Alexandre de Barros Barreto, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.02318) / [PDF](https://arxiv.org/pdf/2612.02318) |
| 2026-12-01 | **Train Once, Transfer Where? Better Alignment Does Not Mean Better Probe Transfer**<br>Engin Deniz Alpman, Hüseyin Oktay Altun | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2611.41870) / [PDF](https://arxiv.org/pdf/2611.41870) |
| 2026-12-01 | **Copied and Perturbed: A String-Based Likelihood-Ratio Membership Inference Attack on LLM In-Context Table Synthesis**<br>Joshua Ward, Haoyuan Cheng, Yue Zhang, et al. | Privacy &amp; Data Leakage, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.02259) / [PDF](https://arxiv.org/pdf/2612.02259) |
| 2026-12-01 | **Closing the Stage Boundary: Inter-Stage Handoff Repair Reduces Over-Refusal in LLM Intention Analysis**<br>Xiaodong Li, Mingyuan Ma, Zheyu Zhang | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.01915) / [PDF](https://arxiv.org/pdf/2612.01915) |
| 2026-12-01 | **Who Is in the Image? Benchmarking Any Identity Anonymization in Multimodal Large Language Models**<br>Simone Caldarella, Matteo Farina, Rahaf Aljundi, et al. | Safety, Alignment &amp; Misuse, Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.01883) / [PDF](https://arxiv.org/pdf/2612.01883) |
| 2026-12-01 | **Right Verdict, Right Reason? An Execution-Grounded Study of Whether LLM Vulnerability Detectors Understand Vulnerabilities**<br>Leizhen Zhang, Sheng Chen | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.28584) / [PDF](https://arxiv.org/pdf/2611.28584) |
| 2026-12-01 | **The Surface You Test Is Not the Surface That Breaks**<br>Syed Nazmus Sakib, Nafiul Haque, Shahrear Bin Amin, et al. | Prompt Injection &amp; Jailbreaks, Adversarial ML, Poisoning &amp; Backdoors, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2605.30454) / [PDF](https://arxiv.org/pdf/2605.30454) |
| 2026-12-01 | **Small language model-augmented synthesis for application programming interface threat detection**<br>Udi Aharon, Revital Marbel, Ran Dubin, et al. | Privacy &amp; Data Leakage, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2405.11258) / [PDF](https://arxiv.org/pdf/2405.11258) |
| 2026-12-01 | **ScamWeb: A Multimodal Benchmark for Grounded Understanding of Cyber-enabled Fraud Webpages**<br>Zhihua Wang, Nan Li, Ziyang Chen, et al. | Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.01254) / [PDF](https://arxiv.org/pdf/2612.01254) |
| 2026-12-01 | **Blocked Is Not Fixed: Validating C/C++ Spatial Out-of-Bounds Patches with Counterexamples and Runtime Evidence**<br>Yi Chen, HaiQuan Wang, Shihao Li, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.01207) / [PDF](https://arxiv.org/pdf/2612.01207) |
| 2026-12-01 | **ADMIT: Few-Shot Knowledge Poisoning Attacks on RAG-Based Fact-Checking**<br>Yutao Wu, Xiao Liu, Yinghui Li, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2510.13842) / [PDF](https://arxiv.org/pdf/2510.13842) |
| 2026-12-01 | **Refusal Steering Creates Capable and Dangerous Agents**<br>Vincent Siu, Vlad Pavlovich, Glenn Grant-Richards, et al. | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.01145) / [PDF](https://arxiv.org/pdf/2612.01145) |
| 2026-12-01 | **CulturaVerse: Culturally-Aware Multilingual Jailbreak Attacks on Large Language Models**<br>Saikat Mondal, Deeksha Varshney, Mamta, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Adversarial ML, Poisoning &amp; Backdoors, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.01116) / [PDF](https://arxiv.org/pdf/2612.01116) |
| 2026-12-01 | **When Good Sounds Go Adversarial: Jailbreaking Audio-Language Models with Benign Inputs**<br>Dasol Choi, Hiskias Dingeto, Taeyoun Kwon, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2508.03365) / [PDF](https://arxiv.org/pdf/2508.03365) |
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
