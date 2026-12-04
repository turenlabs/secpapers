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
**2675 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-03**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 631 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 644 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 423 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 625 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 581 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 780 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 313 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1232 |
| [Other LLM Security](papers.md#other-llm-security) | 174 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-03 | **Reinforcement Building: Toward Self-Improving Harnesses for Defensive Software Security Agents**<br>Amine Lbath, Aurelien Delaitre, Vadim Okun, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2611.36559) / [PDF](https://arxiv.org/pdf/2611.36559) |
| 2026-12-03 | **SoK: Mapping LLM Agent Guardrails Against Real-World Incidents**<br>Yipu Dou | Agent &amp; Tool Security, Privacy &amp; Data Leakage, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.06023) / [PDF](https://arxiv.org/pdf/2612.06023) |
| 2026-12-03 | **AGENTCAP: Capability-Based Runtime Authorization for Secure LLM Agent Execution**<br>Aravinda Kashyap Kabbinamakki Suresh, Peng Gao | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.00729) / [PDF](https://arxiv.org/pdf/2611.00729) |
| 2026-12-03 | **CortexCTI: From Knowledge Repositories to Agent-Native Knowledge Infrastructure for Cyber Threat Intelligence**<br>Yutong Cheng, Hao Fu, Changze Li, et al. | Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2608.18613) / [PDF](https://arxiv.org/pdf/2608.18613) |
| 2026-12-03 | **Enhanced Two-Phase Membership Inference Attacks on Large Language Models**<br>Ahmad Mohammadi, Ivan Habernal | Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.05728) / [PDF](https://arxiv.org/pdf/2612.05728) |
| 2026-12-03 | **Safety-Critical Parameters in LLMs and MLLMs: Identification, Characterization, and Intervention**<br>Zefeng Wu, Weiwei Qi, Wei Gu, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.05693) / [PDF](https://arxiv.org/pdf/2612.05693) |
| 2026-12-03 | **Same Request, Another Script, Opposite Verdicts: LLM Safety Judges on Script-Swapped Jailbreaks**<br>Sarthak Senapati, Parijat Chatterjee, Sutanshu Saksena Raj, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.05682) / [PDF](https://arxiv.org/pdf/2612.05682) |
| 2026-12-03 | **The Detour Is the Danger: Workflow Security Downgrades in LLM Agent Recovery**<br>Boyang Ma, Jinku Li, Hao Wu, et al. | Prompt Injection &amp; Jailbreaks, Agent &amp; Tool Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2611.33605) / [PDF](https://arxiv.org/pdf/2611.33605) |
| 2026-12-03 | **The Binary Speaks: Fine-Tuning a Vision-Language Model to Identify and Describe Malware from its Bytes**<br>Saraga Sakthidharan, Naveen P J, Nandakrishna Giri, et al. | Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors, Malware, Phishing &amp; Cyber Defense | [abstract](https://arxiv.org/abs/2612.05620) / [PDF](https://arxiv.org/pdf/2612.05620) |
| 2026-12-03 | **SoK: Understanding the Gap Between Jailbreak Evaluation Scores and Attack Effectiveness**<br>Yuanwei Wu, Kanye Ye Wang, Yicheng Li, et al. | Prompt Injection &amp; Jailbreaks, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.05583) / [PDF](https://arxiv.org/pdf/2612.05583) |
| 2026-12-03 | **SteelYourHeart: Catching LLMs Taking Shortcuts in Vulnerability Detection**<br>Run Hao, Zhuoran Tan | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.05531) / [PDF](https://arxiv.org/pdf/2612.05531) |
| 2026-12-03 | **Autonomous Parameter Surgery: How LLMs Implant Selective Backdoors into Language Models**<br>Xuyang Liu, Zhiwei Xu, Zirui Li, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2611.27920) / [PDF](https://arxiv.org/pdf/2611.27920) |
| 2026-12-03 | **Can LLM Agents Program Model Safety? Exploring Autonomous Safety Control in Weight Space**<br>Junchi Chen, Changtao Miao, Zhenchao Jin, et al. | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.05484) / [PDF](https://arxiv.org/pdf/2612.05484) |
| 2026-12-03 | **Privacy-Preserving Classification of German Thoracic CT Reports Under Resource Constraints Using Large Language Models and Fine-Tuned Encoders**<br>Franziska Weber, Tri-Thien Nguyen, Nadine Bayerl, et al. | Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.05382) / [PDF](https://arxiv.org/pdf/2612.05382) |
| 2026-12-03 | **SLAE: Sparse Locality-Aware Editing for Safety-Aligned MLLMs**<br>Jiaqing Li, Shide Zhou, Tianlong Yu, et al. | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.05336) / [PDF](https://arxiv.org/pdf/2612.05336) |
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
