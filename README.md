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
**2656 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-02**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 625 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 639 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 421 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 621 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 577 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 776 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 311 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1225 |
| [Other LLM Security](papers.md#other-llm-security) | 172 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-02 | **Multi Surface Attack: An Agent Is Only as Safe as Its Weakest Surface**<br>Md Touhidul Islam, Khan Thamid Hasan, Md Shah Imran Shovon, et al. | Agent &amp; Tool Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.04309) / [PDF](https://arxiv.org/pdf/2612.04309) |
| 2026-12-02 | **Assessing the Robustness of LLM-Based Oracles for Blockchain-Based Services**<br>Gianluca Di Paola, Alessandro Vitobello, Elisabetta Di Nitto, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.04147) / [PDF](https://arxiv.org/pdf/2612.04147) |
| 2026-12-02 | **Robot Collapse: Supply Chain Backdoor Attacks Against VLM-based Robotic Manipulation**<br>Xianlong Wang, Hewen Pan, Hangtao Zhang, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2411.11683) / [PDF](https://arxiv.org/pdf/2411.11683) |
| 2026-12-02 | **Guard: Robust Detection of Hardcoded Secrets in Ansible Playbooks**<br>Matteo Grella, Willem Jonker, Andrea Continella, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.03789) / [PDF](https://arxiv.org/pdf/2612.03789) |
| 2026-12-02 | **Secure-Miner: Improving Secure Code Generation for LLMs by Mining Secure Coding Practices**<br>Junjie Li, Jinqiu Yang | Agent &amp; Tool Security, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.03700) / [PDF](https://arxiv.org/pdf/2612.03700) |
| 2026-12-02 | **Fast but Forgetful: Cross-Agent KV Reuse Breaks Decision Fidelity in LLM Security Review**<br>Gurjot Singh, Shreyas Mahajan, Ishpuneet Singh, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.03697) / [PDF](https://arxiv.org/pdf/2612.03697) |
| 2026-12-02 | **SABER: Semantics-Anchored Prompt Obfuscation Optimizer Toward Practical LLM Privacy and IP Protection**<br>Yaxin Li, Pai Zheng, Jiayu Li, et al. | Privacy &amp; Data Leakage, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.03659) / [PDF](https://arxiv.org/pdf/2612.03659) |
| 2026-12-02 | **Right Intent, Malicious Action: Intent-Bound Authorization for Model Context Protocol Tool Calls**<br>Ridwan Amure, Precious Sanni | Agent &amp; Tool Security, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.03586) / [PDF](https://arxiv.org/pdf/2612.03586) |
| 2026-12-02 | **Bilateral Protection for Private LoRA Inference with Intel TDX**<br>Xiaodong Li, Mingyuan Ma, Dongbo Yan | Other LLM Security | [abstract](https://arxiv.org/abs/2611.04311) / [PDF](https://arxiv.org/pdf/2611.04311) |
| 2026-12-02 | **J-Anchor: Defending Against Prefill Attacks via J-Space Selective Refusal Restoration**<br>Running Yang, Beidi Zhao, Xiaoxiao Li | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2611.01342) / [PDF](https://arxiv.org/pdf/2611.01342) |
| 2026-12-02 | **CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation**<br>Haoyu He, Fengqing Jiang, Radha Poovendran, et al. | Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.03051) / [PDF](https://arxiv.org/pdf/2612.03051) |
| 2026-12-02 | **From Vendor-Neutral Request to Paid Backend: Procurement Integrity at the Commitment Boundary of AI Coding Agents**<br>Jinqian Zhang, Haojun Xia, Shujiang Wu, et al. | Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.02980) / [PDF](https://arxiv.org/pdf/2612.02980) |
| 2026-12-01 | **RustMizan: A Compilable, Contamination-Aware Benchmarking Framework for Rust Vulnerabilities**<br>Tarek Elsayed, Shiping Yang, Eunsong Koh, et al. | Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2607.04729) / [PDF](https://arxiv.org/pdf/2607.04729) |
| 2026-12-01 | **BEACON: Behavior-Anchored Cross-Source Knowledge Graph Construction for Cyber Threat Intelligence**<br>Changze Li, Yutong Cheng, Tsania Camila Finnisa, et al. | Safety, Alignment &amp; Misuse, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2608.28394) / [PDF](https://arxiv.org/pdf/2608.28394) |
| 2026-12-01 | **How Not to Anonymize Search Logs**<br>Kareem Amin, Alessandro Epasto, Alex Kulesza, et al. | Privacy &amp; Data Leakage, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.02344) / [PDF](https://arxiv.org/pdf/2612.02344) |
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
