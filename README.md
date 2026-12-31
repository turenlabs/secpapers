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
**3122 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-30**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 749 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 735 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 493 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 727 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 646 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 886 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 360 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1409 |
| [Other LLM Security](papers.md#other-llm-security) | 224 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-30 | **FlashRT: Towards Computationally and Memory-Efficient Red-Teaming for Prompt Injection and Knowledge Corruption**<br>Yanting Wang, Chenlong Yin, Ying Chen, et al. | Prompt Injection &amp; Jailbreaks, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2604.28157) / [PDF](https://arxiv.org/pdf/2604.28157) |
| 2026-12-30 | **SinhalaSafe: A Human-Verified Benchmark of Language Model Safety in Formal and Romanized Sinhala**<br>K. M. S. S. Kumarasingha, W. B. S. Sameepa, B. C. Palliyaguru, et al. | Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.48917) / [PDF](https://arxiv.org/pdf/2612.48917) |
| 2026-12-30 | **EvoProbe: Evaluation-Driven Benchmark Evolution for Cybersecurity Agents**<br>Qianhong Guo, Wei Xie, Xiaofang Cai, et al. | Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2610.19433) / [PDF](https://arxiv.org/pdf/2610.19433) |
| 2026-12-30 | **HawthorneBench: A Multi-Agent Adversarial Benchmark for Measuring the Hawthorne Effect in LLMs**<br>Snehasis Mukhopadhyay, Basil Labib, Sai Sasank Y, et al. | Agent &amp; Tool Security, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.38990) / [PDF](https://arxiv.org/pdf/2612.38990) |
| 2026-12-30 | **UniCoMark: Unbiased and Robust Multi-bit LLM Watermarking via Co-design of Error-resilient Recovery and Sampling**<br>Yunkai Zhao, Yanxue Jia, Binghui Wang | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.48677) / [PDF](https://arxiv.org/pdf/2612.48677) |
| 2026-12-30 | **Parameter Recovery of Parallel-Residual Transformers under Finite Precision: Attack on Pythia-14M**<br>Yantian Shen, Jiashuo Liu, Yi Chen, et al. | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.13092) / [PDF](https://arxiv.org/pdf/2612.13092) |
| 2026-12-30 | **Task-Bound, Claim-Rich Authentication for Agent-to-Agent Communication**<br>Debora Comparin, Yonatan Arguello, Paul Sydney Orozco, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.48473) / [PDF](https://arxiv.org/pdf/2612.48473) |
| 2026-12-30 | **Probing Privacy Leaks in LLM-based Code Generation via Test Generation**<br>Yifei Ge, Zhenpeng Chen, Weisong Sun, et al. | Privacy &amp; Data Leakage, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2605.15248) / [PDF](https://arxiv.org/pdf/2605.15248) |
| 2026-12-30 | **PrivSpec: Interpretable Privacy Auditing of Text Obfuscation via Sparse Autoencoders**<br>Zixuan Zhang, Jinxin Zuo, Jinxiang Pang, et al. | Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.48374) / [PDF](https://arxiv.org/pdf/2612.48374) |
| 2026-12-30 | **Flipping Minds by Flipping Bits: Decision-Level Cognitive Hijacking of Large Language Models**<br>Yu Yan, Siqi Lu, Yongjuan Wang, et al. | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2607.25227) / [PDF](https://arxiv.org/pdf/2607.25227) |
| 2026-12-30 | **Online Learning Defense against Iterative Jailbreak Attacks via Prompt Optimization**<br>Masahiro Kaneko, Zeerak Talat, Timothy Baldwin | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2510.17006) / [PDF](https://arxiv.org/pdf/2510.17006) |
| 2026-12-30 | **SAGE: Schema-Aware Generation of Differentially Private Synthetic Tabular Data with Small Language Models**<br>Antonio Pelusi, Stefano Braghin, Alberto Trombetta | Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.48084) / [PDF](https://arxiv.org/pdf/2612.48084) |
| 2026-12-30 | **DualEdit: Mitigating Safety Fallback in LLM Backdoor Editing via Affirmation-Refusal Regulation**<br>Houcheng Jiang, Zetong Zhao, Junfeng Fang, et al. | Safety, Alignment &amp; Misuse, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2506.13285) / [PDF](https://arxiv.org/pdf/2506.13285) |
| 2026-12-30 | **CryptoArena: Benchmarking Autonomous Cryptographic Engineering and Analysis for LLM Coding Agents**<br>Mingzhao Zhu, Songlei Wang, Bingzhe Wu, et al. | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.47960) / [PDF](https://arxiv.org/pdf/2612.47960) |
| 2026-12-30 | **Comparing Industries in Automated Web Security Assessments: Measurement, Standardization, and Blinded Archive Audit**<br>Nickita Khylkouski, Karsten Palmer | Other LLM Security | [abstract](https://arxiv.org/abs/2612.47919) / [PDF](https://arxiv.org/pdf/2612.47919) |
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
