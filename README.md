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
**2745 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-07**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 650 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 655 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 434 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 644 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 593 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 795 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 323 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1262 |
| [Other LLM Security](papers.md#other-llm-security) | 183 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-07 | **Controlled Memory Interference in Continual LLM Agents**<br>Ao Ding, Hongzong Li, Shiqin Tang, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2608.07622) / [PDF](https://arxiv.org/pdf/2608.07622) |
| 2026-12-07 | **Cyber Security in the Age of Attack Agents: A Timeline and Analysis of Agentic Offensive Frameworks, 2024 to 2026**<br>Xavier Bellekens | Agent &amp; Tool Security, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.11607) / [PDF](https://arxiv.org/pdf/2612.11607) |
| 2026-12-07 | **Syntheto: Optimizing the Utility of Differentially Private Synthetic Text with Pipeline Search**<br>Anamika Lochab, Sheshera Mysore, Maks Cegielski-Johnson, et al. | Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.11466) / [PDF](https://arxiv.org/pdf/2612.11466) |
| 2026-12-07 | **Careful with your Decisions: Attacking LLMs with Shared-backbone Decision Models**<br>Yusuf Hussein, Kobe Sauwens, Tim Van hamme, et al. | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.11370) / [PDF](https://arxiv.org/pdf/2612.11370) |
| 2026-12-07 | **Unguided Automatic Jailbreaking**<br>Amos Groß, Daniele Lunghi, Jordan Samhi, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.11264) / [PDF](https://arxiv.org/pdf/2612.11264) |
| 2026-12-07 | **Can AI Migrate Us to the Post-Quantum Era? A Survey of Trustworthy Cryptographic Asset Discovery, Migration, and Security Assurance**<br>Vishnu Narayanan Anilkumar, Abhijith Babu, Nandana Thilak | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.11211) / [PDF](https://arxiv.org/pdf/2612.11211) |
| 2026-12-07 | **BarrierSteer: LLM Safety via Learning Barrier Steering**<br>Thanh Q. Tran, Arun Verma, Kiwan Wong, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2602.20102) / [PDF](https://arxiv.org/pdf/2602.20102) |
| 2026-12-07 | **REFORGE: A Laboratory for Benchmarking LLM Reverse Engineering with Auditable Ground Truth**<br>Nicolas Koller, Andreas U. Schmidt | Safety, Alignment &amp; Misuse, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2607.07738) / [PDF](https://arxiv.org/pdf/2607.07738) |
| 2026-12-07 | **Scaling Long-Horizon Cyber Red-Teaming Capabilities for Frontier LLMs**<br>Sheng Guo, Sheng He, Shuo Li, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.11046) / [PDF](https://arxiv.org/pdf/2612.11046) |
| 2026-12-07 | **NXDirection: Bringing the NX-bit to the Residual Stream**<br>Tamás Vörös | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.11013) / [PDF](https://arxiv.org/pdf/2612.11013) |
| 2026-12-07 | **When Routine Chats Turn Toxic: Unintended Long-Term State Poisoning in Personalized Agents**<br>Xiaoyu Xu, Minxin Du, Zi Liang, et al. | Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2605.06731) / [PDF](https://arxiv.org/pdf/2605.06731) |
| 2026-12-07 | **HALO: Jailbreaking Embodied Agents via Hierarchical Abstraction-Level Obfuscation**<br>Zonghao Ying, Huize Luo, Wenxin Zhang, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.10967) / [PDF](https://arxiv.org/pdf/2612.10967) |
| 2026-12-07 | **SentinelSphere: Integrating AI-Powered Real-Time Threat Detection with Cybersecurity Awareness Training**<br>Nikolaos D. Tantaroudas, Ilias Karachalios, Andrew J. McCracken | Software &amp; Vulnerability Security, Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2604.06900) / [PDF](https://arxiv.org/pdf/2604.06900) |
| 2026-12-07 | **When Think-with-Image Meets Safety: What Determines Multimodal Jailbreak Robustness?**<br>Yuan Tian, Bing Hu, Fang Wu, et al. | Prompt Injection &amp; Jailbreaks, Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2605.27932) / [PDF](https://arxiv.org/pdf/2605.27932) |
| 2026-12-07 | **Does LLM Unlearning Really Forget? Auditing Membership via Relative Rank Comparison**<br>Shuai Liu, Yiyou Han, Xin Wang, et al. | Privacy &amp; Data Leakage, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.10811) / [PDF](https://arxiv.org/pdf/2612.10811) |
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
