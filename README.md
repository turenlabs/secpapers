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
**3027 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-23**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 721 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 714 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 479 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 709 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 633 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 867 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 351 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1371 |
| [Other LLM Security](papers.md#other-llm-security) | 213 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-23 | **Positional Inference for Stronger Attacks on Language Models**<br>Chia Wei Fong, Matthew Wicker | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.39591) / [PDF](https://arxiv.org/pdf/2612.39591) |
| 2026-12-23 | **Measuring LLM Agent Defenses by Layer: Layer-Resolved Measurement and Envelope-LLM-Agent Tri-Layer Framework**<br>Yuelin Han | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.23844) / [PDF](https://arxiv.org/pdf/2611.23844) |
| 2026-12-23 | **BabelTox: A Multilingual Benchmark of Tool-Poisoning Defenses and Where They Fail**<br>Aravind S, Harsh Kasyap | Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.39352) / [PDF](https://arxiv.org/pdf/2612.39352) |
| 2026-12-23 | **Some Things Are Best Left Remembered: The Privacy Cost of Forgetting in AI Agents**<br>Igor Santos-Grueiro | Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.39085) / [PDF](https://arxiv.org/pdf/2612.39085) |
| 2026-12-23 | **Resource Cloaking: Injecting Content to Trigger Safeguards and Deny Agentic Auditing**<br>Abhishek Mishra | Agent &amp; Tool Security, Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.39062) / [PDF](https://arxiv.org/pdf/2612.39062) |
| 2026-12-23 | **HawthorneBench: A Multi-Agent Adversarial Benchmark for Measuring the Hawthorne Effect in LLMs**<br>Snehasis Mukhopadhyay, Basil Labib, Sai Sasank Y, et al. | Agent &amp; Tool Security, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.38990) / [PDF](https://arxiv.org/pdf/2612.38990) |
| 2026-12-23 | **A Critical Appraisal and Motivated Intruder Test of A Search Dataset Anonymised for the Purposes of the EU Digital Markets Act**<br>Ghislain d'Entremont, Lisa Pilgram, Sophie Stalla-Bourdillon, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2611.21689) / [PDF](https://arxiv.org/pdf/2611.21689) |
| 2026-12-23 | **Pruning Awakens the Jailbreak: Training-Free Pruning-Activated Backdoors in Safety-Aligned Language Models**<br>Ziyad Fahoum, Ameen Ali, Lior Wolf, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.38785) / [PDF](https://arxiv.org/pdf/2612.38785) |
| 2026-12-23 | **Stopping Is Not the Limit: Understanding and Eliciting Agent Capability in Long-Horizon Vulnerability Exploitation**<br>Deokhyung Kang, Minjae Gwon, Sangdon Park | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2611.22888) / [PDF](https://arxiv.org/pdf/2611.22888) |
| 2026-12-23 | **IndicDetX: A Suite of Detection Benchmarks for Indian-Language Text Pipelines**<br>Sudalai Rajkumar, Sairaam Varadarajan | Prompt Injection &amp; Jailbreaks, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.38423) / [PDF](https://arxiv.org/pdf/2612.38423) |
| 2026-12-23 | **Stable-GFlowNet: Toward Diverse and Robust LLM Red-Teaming via Contrastive Trajectory Balance**<br>Minchan Kwon, Sunghyun Baek, Minseo Kim, et al. | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2605.00553) / [PDF](https://arxiv.org/pdf/2605.00553) |
| 2026-12-23 | **Evaluating Confidence Scores for LLM Entity Extraction from Cyber Threat Reports**<br>Jiahong Qian, Mingzhe Du, Jiayu Qian, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2610.20417) / [PDF](https://arxiv.org/pdf/2610.20417) |
| 2026-12-23 | **What Verifiers Miss and What They Must Tolerate in Sharded LLM Inference**<br>Wenxin Xu, Taotao Wang, Weizhi Meng, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.38215) / [PDF](https://arxiv.org/pdf/2612.38215) |
| 2026-12-23 | **TopicGate: Data Minimization through Knowledge Delegation for Remote LLM Inference**<br>Yuyang Xia, Ruixuan Liu, Liang Zhao, et al. | Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.38175) / [PDF](https://arxiv.org/pdf/2612.38175) |
| 2026-12-23 | **Verifiable Disclosure Necessity for Tool-Using Agents via Zero-Knowledge Proofs**<br>Mohammad M Maheri, Alberto Centelles Hidalgo, Hamed Haddadi, et al. | Privacy &amp; Data Leakage, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.38128) / [PDF](https://arxiv.org/pdf/2612.38128) |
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
