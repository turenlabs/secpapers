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
**2804 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-10**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 666 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 668 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 442 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 652 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 603 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 810 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 332 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1287 |
| [Other LLM Security](papers.md#other-llm-security) | 190 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-10 | **Towards a Zero-Trust Communication Plane for Networked LLM Agent Systems**<br>Md Tahmid Rashid, Md Jawad Siddique | Agent &amp; Tool Security, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.17184) / [PDF](https://arxiv.org/pdf/2612.17184) |
| 2026-12-10 | **Who Pays the Price? Stakeholder-Centric Prompt Injection Benchmarking for Real-world Web Agents**<br>Zihao Wang, Yiming Li, Yutong Wu, et al. | Prompt Injection &amp; Jailbreaks, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2606.13385) / [PDF](https://arxiv.org/pdf/2606.13385) |
| 2026-12-10 | **Controlled Memory Interference in Continual LLM Agents**<br>Ao Ding, Hongzong Li, Shiqin Tang, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2608.07622) / [PDF](https://arxiv.org/pdf/2608.07622) |
| 2026-12-10 | **An Autonomous AI Agent for Validating External Attack-Surface Exploitability**<br>Ralph Elsaghbini, Omran Berjawi, Walid Fahs, et al. | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.17044) / [PDF](https://arxiv.org/pdf/2612.17044) |
| 2026-12-10 | **Characterizing Malicious MCP Server Packages: Observable Signals and Security Scanner**<br>Kim Anh-Do Thi, Amber Bennoui, Thanh M. Truong-Le, et al. | Agent &amp; Tool Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.16868) / [PDF](https://arxiv.org/pdf/2612.16868) |
| 2026-12-10 | **From Malware Functions to MITRE ATT&amp;CK Tactics: Evaluating the Capability of Large Language Models**<br>Anagha S Nair, Vignesh Kumar Kembu, K V Riya, et al. | Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.16746) / [PDF](https://arxiv.org/pdf/2612.16746) |
| 2026-12-10 | **Agentic Fault Analysis: Autonomous Key Recovery on Cryptographic Devices**<br>Xhani Marvin Saß, Jean-Pierre Seifert | Agent &amp; Tool Security | [abstract](https://arxiv.org/abs/2612.16737) / [PDF](https://arxiv.org/pdf/2612.16737) |
| 2026-12-10 | **What You Scan Is Not What You Consume: Charset-Induced Smuggling in LLM Application Pipelines (Extended Version)**<br>Zhongpu Chen, Rujin Liang, Zhenzhu Chen, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.10582) / [PDF](https://arxiv.org/pdf/2612.10582) |
| 2026-12-10 | **Cutting Tokens, Creating Threats: Evaluating Token Compression-Induced Vulnerabilities in Large Vision-Language Models**<br>Xiaomei Zhang, Zhaoxi Zhang, Leo Yu Zhang, et al. | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2601.12042) / [PDF](https://arxiv.org/pdf/2601.12042) |
| 2026-12-10 | **Efficient Phishing Website Detection with Typed Decision Models**<br>Georg Goldenits, Sebastian Raubitzek, Ahmad Mohsin, et al. | Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.16558) / [PDF](https://arxiv.org/pdf/2612.16558) |
| 2026-12-10 | **LLM Trojans that Increase Response Lengths and Cost**<br>Zhengxing Li, Guangmingmei Yang, Nader Alfares, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2610.24784) / [PDF](https://arxiv.org/pdf/2610.24784) |
| 2026-12-10 | **Efficient Three-Party Function Secret Sharing for Secure Transformer Inference**<br>Yizhen Jiang, Lin Liu, Zhuotao Liu, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.16294) / [PDF](https://arxiv.org/pdf/2612.16294) |
| 2026-12-10 | **BadRoute: Content-Agnostic Backdoor Attacks on Vision-Language Retrieval-Augmented Generation**<br>Abdullah Arafat Miah, Navid Khoshavi, Yu Bi | Adversarial ML, Poisoning &amp; Backdoors, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.16247) / [PDF](https://arxiv.org/pdf/2612.16247) |
| 2026-12-10 | **SnapClaw: Enforcing Stepwise Least Privilege via Permission-Flow Control for Tool-Using LLM Agents**<br>Yifei Wang, Kaiyao Hou, Junqin Huang, et al. | Prompt Injection &amp; Jailbreaks, Privacy &amp; Data Leakage, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.16134) / [PDF](https://arxiv.org/pdf/2612.16134) |
| 2026-12-10 | **Polaris-Mist: Fast Reversible Privacy Gateways for Enterprise Cloud LLM and Agent Workflows**<br>Jinyuan Liu, Zhicheng Zhao, Xinyi Han, et al. | Prompt Injection &amp; Jailbreaks, Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.00074) / [PDF](https://arxiv.org/pdf/2612.00074) |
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
