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
**3010 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-22**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 717 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 710 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 476 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 706 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 628 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 862 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 350 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1366 |
| [Other LLM Security](papers.md#other-llm-security) | 209 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-22 | **Agentic Backdoors via Pretraining Poisoning**<br>Xinyan Hu, Pingbang Hu, Chloe Loughridge, et al. | Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2610.37741) / [PDF](https://arxiv.org/pdf/2610.37741) |
| 2026-12-22 | **PurpAgent: Integrating Security Reasoning into Coding Agents**<br>Yifeng Ding, Zhe Wang, Haoyu Zhai, et al. | Adversarial ML, Poisoning &amp; Backdoors, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.37651) / [PDF](https://arxiv.org/pdf/2612.37651) |
| 2026-12-22 | **About Them, Without Them: Understanding Third-Party Privacy in LLM-Based Conversational Agents**<br>Dimitri Staufer, Meira Gilbert, Mareike Lisker, et al. | Privacy &amp; Data Leakage, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.37647) / [PDF](https://arxiv.org/pdf/2612.37647) |
| 2026-12-22 | **Multi-Turn LLM Evaluation via Dynamic Budget Allocation**<br>Shai Feldman, Yaniv Romano | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2605.06605) / [PDF](https://arxiv.org/pdf/2605.06605) |
| 2026-12-22 | **Defeating the Backdoor-Defense Playbook: Can an LLM Weave an Unremovable Weight-Space Backdoor?**<br>Mohaiminul Al Nahian, Adnan Siraj Rakin | Safety, Alignment &amp; Misuse, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.37432) / [PDF](https://arxiv.org/pdf/2612.37432) |
| 2026-12-22 | **Digital Nudges for Secure Development: A Controlled Experiment on LLM-Assisted Coding**<br>Nicolás E. Díaz Ferreyra, Fatemeh Fard, Mohamed Gamal, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.37424) / [PDF](https://arxiv.org/pdf/2612.37424) |
| 2026-12-22 | **From Detection to Fixing: A Root-Cause-Driven Agentic Repair Framework for RTL Power Side-Channel Leakage**<br>Yingjie Xia, Hao Tong, Li Kuang, et al. | Agent &amp; Tool Security | [abstract](https://arxiv.org/abs/2612.37414) / [PDF](https://arxiv.org/pdf/2612.37414) |
| 2026-12-22 | **Evaluating Confidence Scores for LLM Entity Extraction from Cyber Threat Reports**<br>Jiahong Qian, Mingzhe Du, Jiayu Qian, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2610.20417) / [PDF](https://arxiv.org/pdf/2610.20417) |
| 2026-12-22 | **Memory Backdoor Attacks on Neural Networks**<br>Eden Luzon, Guy Amit, Roy Weiss, et al. | Privacy &amp; Data Leakage, Adversarial ML, Poisoning &amp; Backdoors, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2411.14516) / [PDF](https://arxiv.org/pdf/2411.14516) |
| 2026-12-22 | **S3C2 Summit 2026-02: Industry Secure Supply Chain Summit**<br>Ranindya Paramitha, Michel Cukier, William Enck, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.37007) / [PDF](https://arxiv.org/pdf/2612.37007) |
| 2026-12-22 | **SRCode: Learning to Generate Secure Code via Token-Level Rewards**<br>Jiazheng Quan, Xiaodong Li, Bin Wang, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2602.23407) / [PDF](https://arxiv.org/pdf/2602.23407) |
| 2026-12-22 | **InsightLeak: Shared Reasoning Traces Reveal Private Tasks in Multi-Agent Federation**<br>Rui Sun, Elizabeth Lui, Zehua Cheng, et al. | Agent &amp; Tool Security, Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.36803) / [PDF](https://arxiv.org/pdf/2612.36803) |
| 2026-12-22 | **When Text Dominates: Understanding and Designing Dual-Key Backdoors in MLLMs**<br>Chenqing Zhu, Yanbo Dai, Junhao Dong, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.34403) / [PDF](https://arxiv.org/pdf/2612.34403) |
| 2026-12-22 | **AGENTGUARD: Authenticated Delegation and Just-in-Time Policy Synthesis for Securing LLM Agents**<br>Radouane Bouchekir, Damir Safin, Dian Balta | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.36688) / [PDF](https://arxiv.org/pdf/2612.36688) |
| 2026-12-22 | **Who Modulates Verbatim Memorization? Identifying One Single Neuron to Reduce It yet Preserve LLM Capability**<br>Zeyu Zhang, Yutong Ke, Yansu Wang, et al. | Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.36559) / [PDF](https://arxiv.org/pdf/2612.36559) |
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
