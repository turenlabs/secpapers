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
**2860 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-14**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 683 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 679 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 454 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 669 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 611 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 819 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 338 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1309 |
| [Other LLM Security](papers.md#other-llm-security) | 199 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-14 | **Gradient-Guided Smoothing for LLM Safety Defense**<br>Yuxuan Gu, Xiaocheng Feng, Kun Zhu, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.22423) / [PDF](https://arxiv.org/pdf/2612.22423) |
| 2026-12-14 | **Scaling Long-Horizon Cyber Red-Teaming Capabilities for Frontier LLMs**<br>Sheng Guo, Sheng He, Shuo Li, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.11046) / [PDF](https://arxiv.org/pdf/2612.11046) |
| 2026-12-14 | **Watermarking Post-Trained Language Models on the Entropy Frontier**<br>Zheng Gao, Xiaoyu Li, Feng Xu, et al. | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.22262) / [PDF](https://arxiv.org/pdf/2612.22262) |
| 2026-12-14 | **HalluProbe: Exploiting VLM Hallucinations for Backdoor Detection**<br>Ji Guo, Xiaolong Qin, Jin Jiang, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2611.19868) / [PDF](https://arxiv.org/pdf/2611.19868) |
| 2026-12-14 | **Detokenization Leaks: Reconstructing Local LLM Outputs From Cache Traces**<br>Roy Weiss, Benyamin Konstantinov, Eitam Sheetrit, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2609.06674) / [PDF](https://arxiv.org/pdf/2609.06674) |
| 2026-12-14 | **Antaeus: Hunting Repository-Level Logic Vulnerabilities via Context-Grounded LLM Reasoning**<br>Michele Armillotta, Nicolò Romandini, Rebecca Montanari, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2607.01138) / [PDF](https://arxiv.org/pdf/2607.01138) |
| 2026-12-14 | **I2R-Bench: How Far Are LLM-Driven AutoPT Systems Across the Penetration-Testing Lifecycle?**<br>Yichen Chen, Renyang Liu, Gelei Deng, et al. | Adversarial ML, Poisoning &amp; Backdoors, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.21683) / [PDF](https://arxiv.org/pdf/2612.21683) |
| 2026-12-14 | **Using Mechanistic Interpretability to Attack the Multilingual Gap in Safety Alignment**<br>Joshua Adrian Cahyono, Anusha Mujumdar | Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2607.01859) / [PDF](https://arxiv.org/pdf/2607.01859) |
| 2026-12-14 | **Is Your LLM Really Mastering the Concept? A Multi-Agent Benchmark**<br>Shuhang Xu, Weijian Deng, Yixuan Zhou, et al. | Agent &amp; Tool Security, Privacy &amp; Data Leakage, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2505.17512) / [PDF](https://arxiv.org/pdf/2505.17512) |
| 2026-12-14 | **Poisoning the Test-Time Cache of Vision-Language Models**<br>Utshab Kumar Ghosh | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.21478) / [PDF](https://arxiv.org/pdf/2612.21478) |
| 2026-12-14 | **Efficient Reward Manipulation Attacks against GRPO under RLVR**<br>Mo Lyu, Chenye Yang, Lifeng Lai | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.21403) / [PDF](https://arxiv.org/pdf/2612.21403) |
| 2026-12-14 | **On Task, Off Track: Benchmarking LLM and Agent Robustness to Contrastive-Target Prompt Injection**<br>Yuyang Gong, Zihao Wang, Jiawei Liu, et al. | Prompt Injection &amp; Jailbreaks, Adversarial ML, Poisoning &amp; Backdoors, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2610.32531) / [PDF](https://arxiv.org/pdf/2610.32531) |
| 2026-12-14 | **LatentJoin: Subspace RoPE-Phase Repair and Spectral Anomaly Governance for Fork-Join KV Reuse in Autonomous Network Agent Systems**<br>Mohammed Kamran Syed, Anudeep Rentala, Somesh Rahul, et al. | Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.21308) / [PDF](https://arxiv.org/pdf/2612.21308) |
| 2026-12-14 | **Be Careful What LLM Agents Automate in HPC Scientific Workflows**<br>Qinrun Dai, Chien-Wei Huang, Ruitong Liu, et al. | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.21307) / [PDF](https://arxiv.org/pdf/2612.21307) |
| 2026-12-13 | **Blocked Is Not Fixed: Evidence-Aware Selective Acceptance of Cross-Function C/C++ Spatial Out-of-Bounds Patches**<br>Yi Chen, HaiQuan Wang, Shihao Li, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.01207) / [PDF](https://arxiv.org/pdf/2612.01207) |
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
