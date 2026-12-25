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
**3050 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-24**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 728 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 722 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 482 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 712 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 635 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 868 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 353 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1381 |
| [Other LLM Security](papers.md#other-llm-security) | 219 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-24 | **Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses**<br>Muchan Deng, Xiaoyu Zhang, Shuai Wang, et al. | Agent &amp; Tool Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.41397) / [PDF](https://arxiv.org/pdf/2612.41397) |
| 2026-12-24 | **One Fabrication Is Enough: A Fake News Article Changes the Forecasts of LLM Forecasting Systems**<br>Zeyu Zhang, Bradly C. Stadie | Other LLM Security | [abstract](https://arxiv.org/abs/2611.15102) / [PDF](https://arxiv.org/pdf/2611.15102) |
| 2026-12-24 | **Utility-Guided Knowledge Sharing for Efficient and Privacy-Preserving Edge-Cloud Collaboration**<br>Kaixuan Sun, Kangkang Sun, Xiuzhen Chen, et al. | Privacy &amp; Data Leakage, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.41260) / [PDF](https://arxiv.org/pdf/2612.41260) |
| 2026-12-24 | **Divide and Conquer: A Hybrid Strategy Defeats Multimodal Large Language Models**<br>Yanxu Mao, Peipei Liu, Tiehan Cui, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2412.16555) / [PDF](https://arxiv.org/pdf/2412.16555) |
| 2026-12-24 | **ReQOR: Operator-Discrepancy Subspace Repair for Quantization-Conditioned Backdoors in Large Language Models**<br>Wonjune Seo, Minkyung Park, Saerom Park | Other LLM Security | [abstract](https://arxiv.org/abs/2611.32755) / [PDF](https://arxiv.org/pdf/2611.32755) |
| 2026-12-24 | **TRIDENT: Enhancing Large Language Model Safety with Tri-Dimensional Diversified Red-Teaming Data Synthesis**<br>Xiaorui Wu, Xiaofeng Mao, Fei Li, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2505.24672) / [PDF](https://arxiv.org/pdf/2505.24672) |
| 2026-12-24 | **Proposed ROI: A Novel Tool for Identifying Personal Data Recipients in Organisations Leveraging LLMs**<br>Oula Mardawi, Hany F. Atlam, Linda Abbas | Privacy &amp; Data Leakage | [abstract](https://arxiv.org/abs/2612.41037) / [PDF](https://arxiv.org/pdf/2612.41037) |
| 2026-12-24 | **Public Key Encryption from Subexponential Worst-Case Hardness of $n^\{1/2-\\varepsilon\}$-GapSVP, which is NP-Complete**<br>Isaac M Hair, Amit Sahai | Other LLM Security | [abstract](https://arxiv.org/abs/2612.40922) / [PDF](https://arxiv.org/pdf/2612.40922) |
| 2026-12-24 | **Stop Fixating on Prompts: Reasoning Hijacking and Constraint Tightening for Red-Teaming LLM Agents**<br>Yanxu Mao, Peipei Liu, Tiehan Cui, et al. | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2604.05549) / [PDF](https://arxiv.org/pdf/2604.05549) |
| 2026-12-24 | **QSPrompt: Quotient-Spectral Soft Prompt for Jailbreak Defense in Vision-Language Models**<br>Ziyang Dou, Ao Liu, Linjing Li, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.40649) / [PDF](https://arxiv.org/pdf/2612.40649) |
| 2026-12-24 | **Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth**<br>Li Shi, Shipei Qu, Xuangan Xiao, et al. | Prompt Injection &amp; Jailbreaks | [abstract](https://arxiv.org/abs/2612.40648) / [PDF](https://arxiv.org/pdf/2612.40648) |
| 2026-12-24 | **CineSubBench: Evaluating How LLMs Understand Films Across Tasks, Languages, and Cultures**<br>Mir Tafseer Nayeem, Susmoy Chakraborty, Davood Rafiei | Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2609.36218) / [PDF](https://arxiv.org/pdf/2609.36218) |
| 2026-12-24 | **Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory**<br>Cheng Liu, Xingyu Li, Xiaolei Liu | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.40629) / [PDF](https://arxiv.org/pdf/2612.40629) |
| 2026-12-24 | **Ask2Attack: Manipulating LLM Tool Selection through Self-Reported Preferences**<br>Zhiwei Xu, Xiaolin Peng, Xuyang Liu, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.40575) / [PDF](https://arxiv.org/pdf/2612.40575) |
| 2026-12-24 | **ScamWeb: A Multimodal Benchmark for Grounded Understanding of Cyber-enabled Fraud Webpages**<br>Nan Li, Zhihua Wang, Ziyang Chen, et al. | Malware, Phishing &amp; Cyber Defense, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.01254) / [PDF](https://arxiv.org/pdf/2612.01254) |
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
