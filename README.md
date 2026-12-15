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
**2831 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-11**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 675 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 673 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 450 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 661 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 606 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 813 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 336 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1299 |
| [Other LLM Security](papers.md#other-llm-security) | 193 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-11 | **Privacy Practices of Browser Agents**<br>Alisha Ukani, Hamed Haddadi, Ali Shahin Shamsabadi, et al. | Agent &amp; Tool Security, Privacy &amp; Data Leakage, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2512.07725) / [PDF](https://arxiv.org/pdf/2512.07725) |
| 2026-12-11 | **Text Preprocessing for Red Teaming of Large Language Models**<br>Erion Çano, Ivan Habernal | Prompt Injection &amp; Jailbreaks, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.18946) / [PDF](https://arxiv.org/pdf/2612.18946) |
| 2026-12-11 | **Everyone can See, Few can Read: A Zero-Cost Encrypted Escape Channel for Large Language Models**<br>Wenchao Du, Yiming Wei, Peisheng Xu, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.18866) / [PDF](https://arxiv.org/pdf/2612.18866) |
| 2026-12-11 | **Argox: A Framework for Securing Large Language Models from Model Inversion Attacks**<br>Mansi Krishnakant Modi, Robert Hortua Leal, Maryam Tanha, et al. | Prompt Injection &amp; Jailbreaks, Privacy &amp; Data Leakage, Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.18849) / [PDF](https://arxiv.org/pdf/2612.18849) |
| 2026-12-11 | **Distinguishing Abstraction from Withholding in LLM Agent Privacy Evaluation**<br>Yi-Kai Yang, Pei-Cing Huang, Ci-Siang Chen, et al. | Agent &amp; Tool Security, Privacy &amp; Data Leakage, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.18837) / [PDF](https://arxiv.org/pdf/2612.18837) |
| 2026-12-11 | **Automated Brand Impersonation Detection through Proactive Domain Discovery and AI-Assisted Classification**<br>Bence Korpa, Gergely Zsolt Kovács, Richard A. Dubniczky | Prompt Injection &amp; Jailbreaks, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.18826) / [PDF](https://arxiv.org/pdf/2612.18826) |
| 2026-12-11 | **No Words Needed: Automated Semantic Prompt Injection via Text-Free Images**<br>Chih Yang, Jia-Hong Wang, Jiahao Peng, et al. | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.18611) / [PDF](https://arxiv.org/pdf/2612.18611) |
| 2026-12-11 | **Who Punishes LLM Alignment? User Characteristics and the Evaluation of Ethical Response Refusals**<br>Stefan Pasch, Min Chul Cha | Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.18514) / [PDF](https://arxiv.org/pdf/2612.18514) |
| 2026-12-11 | **ResGate: A Category Firewall for Selectively Serving Abliterated Language Models**<br>Kai Ni, Jiaming Li | Safety, Alignment &amp; Misuse, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.18498) / [PDF](https://arxiv.org/pdf/2612.18498) |
| 2026-12-11 | **How Humans Could Tame AI Agents: Contract-Based, Ontology-Grounded and Verifiable Governance of LLM Agents**<br>Yannis Tzitzikas, Grigorios Tsagkatakis | Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.18321) / [PDF](https://arxiv.org/pdf/2612.18321) |
| 2026-12-11 | **DiagChain: A Diagnostic Benchmark for Evaluating LLM Agents on Evidence-Grounded Attack Chain Reconstruction**<br>Xuyang Liu, Yibin Han, Zhenwei Zhang, et al. | Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2608.03591) / [PDF](https://arxiv.org/pdf/2608.03591) |
| 2026-12-11 | **CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery**<br>Yiyang Chen, Longfei Chen, Junjie Li, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.18102) / [PDF](https://arxiv.org/pdf/2612.18102) |
| 2026-12-11 | **SLAE: Sparse Locality-Aware Editing for Safety-Aligned MLLMs**<br>Jiaqing Li, Shide Zhou, Tianlong Yu, et al. | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.05336) / [PDF](https://arxiv.org/pdf/2612.05336) |
| 2026-12-11 | **RefCompiler: Compiling Declarative Specifications over Opaque Data References for Tool-Augmented LLM Agents**<br>Xiangcheng Zhan, Zile Chen | Prompt Injection &amp; Jailbreaks, Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.18054) / [PDF](https://arxiv.org/pdf/2612.18054) |
| 2026-12-11 | **When LLM Decompilers Recompile More and Preserve Less**<br>Chang Liu, Edward Raff, Kristopher Micinski | Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2609.05370) / [PDF](https://arxiv.org/pdf/2609.05370) |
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
