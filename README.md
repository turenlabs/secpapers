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
**2734 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-07**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 646 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 652 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 433 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 642 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 590 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 793 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 321 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1256 |
| [Other LLM Security](papers.md#other-llm-security) | 183 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-07 | **HALO: Jailbreaking Embodied Agents via Hierarchical Abstraction-Level Obfuscation**<br>Zonghao Ying, Huize Luo, Wenxin Zhang, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.10967) / [PDF](https://arxiv.org/pdf/2612.10967) |
| 2026-12-07 | **Does LLM Unlearning Really Forget? Auditing Membership via Relative Rank Comparison**<br>Shuai Liu, Yiyou Han, Xin Wang, et al. | Privacy &amp; Data Leakage, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.10811) / [PDF](https://arxiv.org/pdf/2612.10811) |
| 2026-12-07 | **The Price of Hiding the Route: Lower Bounds and Mechanisms for Routing Privacy in Mixture-of-Experts Inference**<br>Zhongjiang Yao, Shuangshuang Liang, Chun Yang | Privacy &amp; Data Leakage, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.10721) / [PDF](https://arxiv.org/pdf/2612.10721) |
| 2026-12-07 | **TxRCA-Bench: Evaluating Agentic Root-Cause Analysis of EVM Exploits from On-Chain Evidence**<br>Xiaohai Xu | Agent &amp; Tool Security, Privacy &amp; Data Leakage, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.10624) / [PDF](https://arxiv.org/pdf/2612.10624) |
| 2026-12-07 | **Recoverable but Unused: Cross-Script Jailbreaks Are a Failure to Act on Meaning the Model Can Recover**<br>Ruqiya Bin Safi | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2611.38925) / [PDF](https://arxiv.org/pdf/2611.38925) |
| 2026-12-07 | **What You Scan Is Not What You Consume: Charset-Induced Smuggling in LLM Application Pipelines (Extended Version)**<br>Zhongpu Chen, Rujin Liang, Zhenzhu Chen, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.10582) / [PDF](https://arxiv.org/pdf/2612.10582) |
| 2026-12-07 | **IoT-PRISM: CICIoT2023, CICIoMT2024 and CIC IIoT 2025 Rebuilt from Their Packet Captures, with Sender-Derived Labels, Leakage-Controlled Splits and Flow Features for Intrusion Detection**<br>Hassan N. Noura, Ola Salman | Privacy &amp; Data Leakage, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.10484) / [PDF](https://arxiv.org/pdf/2612.10484) |
| 2026-12-07 | **Cloak: Acoustic Jailbreak Beats Test-Time Defenses in Large Audio-Language Models**<br>Jia-Kai Dong, Zhao Xu, Tong Xie, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.10316) / [PDF](https://arxiv.org/pdf/2612.10316) |
| 2026-12-07 | **MindGuard: Decision Inspection for Detecting and Attributing Metadata Poisoning in LLM Agents**<br>Zhiqiang Wang, Haohua Du, Yichao Gao, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2508.20412) / [PDF](https://arxiv.org/pdf/2508.20412) |
| 2026-12-07 | **Practical Binary 1-day Vulnerability Discovery via Binary-to-Source Code Matching**<br>Zhipeng Xue, Zhijie Liu, Zhipeng Gao, et al. | Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.10160) / [PDF](https://arxiv.org/pdf/2612.10160) |
| 2026-12-06 | **Sparbliteration: Compute-Efficient Refusal Removal Through Sparse Column Editing**<br>Mark Russinovich | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.10050) / [PDF](https://arxiv.org/pdf/2612.10050) |
| 2026-12-06 | **Self-Activating LLM Backdoors**<br>Harald Semmelrock, Robin Staab, Kazuki Egashira, et al. | Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.10049) / [PDF](https://arxiv.org/pdf/2612.10049) |
| 2026-12-06 | **Seeing Is Not Screening: Multimodal Hidden Instruction Attacks on Agent Skill Scanners**<br>Xiaojun Jia, Jie Liao, Simeng Qin, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2606.18198) / [PDF](https://arxiv.org/pdf/2606.18198) |
| 2026-12-06 | **RELAY: A Benchmark for Evaluating the Remediation Value of AI-Generated Security Reports**<br>Sihab Howlader, Md Shohel Arman | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.09971) / [PDF](https://arxiv.org/pdf/2612.09971) |
| 2026-12-06 | **Jailbreaking LLMs via Calibration**<br>Yuxuan Lu, Yongkang Guo, Yuqing Kong | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2602.00619) / [PDF](https://arxiv.org/pdf/2602.00619) |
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
