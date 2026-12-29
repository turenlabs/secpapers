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
**3093 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-28**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 740 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 732 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 488 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 719 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 640 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 881 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 358 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1401 |
| [Other LLM Security](papers.md#other-llm-security) | 223 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-28 | **On the Relative Security of Prompt Injection: Mechanised Definitions, Defences and Verdicts for LLM Agents (Extended Version)**<br>Brijesh Dongol | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security, Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2611.11506) / [PDF](https://arxiv.org/pdf/2611.11506) |
| 2026-12-28 | **Bounded AI Agents for Small Security Teams: An Open-Source Agentic SOC on a Basic SIEM**<br>Edwin Kairu, Noah Shumba | Agent &amp; Tool Security, Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.45199) / [PDF](https://arxiv.org/pdf/2612.45199) |
| 2026-12-28 | **Suppressed, Not Removed: Clean Mentions Confine a Pretraining Backdoor to Where Its Poisons Sat**<br>Adilet Metinov | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.29300) / [PDF](https://arxiv.org/pdf/2612.29300) |
| 2026-12-28 | **QSPrompt: Quotient-Spectral Soft Prompt for Jailbreak Defense in Vision-Language Models**<br>Ziyang Dou, Ao Liu, Linjing Li, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.40649) / [PDF](https://arxiv.org/pdf/2612.40649) |
| 2026-12-28 | **Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models**<br>Travis Lelle | Prompt Injection &amp; Jailbreaks, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.45073) / [PDF](https://arxiv.org/pdf/2612.45073) |
| 2026-12-28 | **Cryptanalytic Extraction of Multi-Layer Mixture-of-Experts Transformers**<br>Shi Tang, Zirui Chen, Jiaqi Zheng, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.45023) / [PDF](https://arxiv.org/pdf/2612.45023) |
| 2026-12-28 | **CyberClear: A Benchmark for LLM Agent Systems on APT Attack Chain Provenance**<br>Qi Chen, Fushuo Huo, Hangli Shen, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2609.32424) / [PDF](https://arxiv.org/pdf/2609.32424) |
| 2026-12-28 | **Watermark Forensics for Generative Models: An Information-Theoretic Perspective**<br>Xiaoyu Li, Zheng Gao, Xiaoyan Feng, et al. | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2607.13003) / [PDF](https://arxiv.org/pdf/2607.13003) |
| 2026-12-28 | **TinyCAN-LLM: A Lightweight Language Model Framework for CAN Bus Intrusion Detection in Internet of Vehicles**<br>Abdelaziz Amara Korba, Raja Wasseem Anwar | Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.44823) / [PDF](https://arxiv.org/pdf/2612.44823) |
| 2026-12-28 | **Does Noise Hide the Prompt? Provable Injectivity and Prompt Recovery in Diffusion Language Models**<br>Simone Vigasio, Qiongxiu Li | Other LLM Security | [abstract](https://arxiv.org/abs/2612.44796) / [PDF](https://arxiv.org/pdf/2612.44796) |
| 2026-12-28 | **Gibberish Detector: High-Accuracy Text Classification Model**<br>Madhur Jindal | Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.44778) / [PDF](https://arxiv.org/pdf/2612.44778) |
| 2026-12-28 | **Bayesian-Calibrated Detection of Hallucinated Package Imports in AI-Assisted Code**<br>Lom M. Hillah, Jean-Marc Richard, Ryan Hasnaoui | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2606.13918) / [PDF](https://arxiv.org/pdf/2606.13918) |
| 2026-12-28 | **PrivRepair: Defending LLM Agents against Privacy Leakage in Multi-Skill Workflows via Task-Aware Bidirectional Tracing and Repair**<br>Peng Ying, Zhongnian Li, Xinzheng Xu, et al. | Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.44616) / [PDF](https://arxiv.org/pdf/2612.44616) |
| 2026-12-28 | **RenderMark: Watermarking Provenance from LLM-Generated Code to Video**<br>Zhenyu Liu, Zheng Gao, Xiaoyu Li, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.44411) / [PDF](https://arxiv.org/pdf/2612.44411) |
| 2026-12-28 | **Do Language Models Reassess Safety When the Task Changes?**<br>Jincheng Ying, Yinhao Xiao, Wenlin Li, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.44404) / [PDF](https://arxiv.org/pdf/2612.44404) |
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
