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
**3137 papers** across **4 publication years**. Latest arXiv metadata update: **2026-12-31**.

| Topic | Papers |
| --- | ---: |
| [Prompt Injection &amp; Jailbreaks](papers.md#prompt-injection--jailbreaks) | 752 |
| [Agent &amp; Tool Security](papers.md#agent--tool-security) | 738 |
| [Privacy &amp; Data Leakage](papers.md#privacy--data-leakage) | 494 |
| [Safety, Alignment &amp; Misuse](papers.md#safety-alignment--misuse) | 732 |
| [Adversarial ML, Poisoning &amp; Backdoors](papers.md#adversarial-ml-poisoning--backdoors) | 649 |
| [Software &amp; Vulnerability Security](papers.md#software--vulnerability-security) | 891 |
| [Malware, Phishing &amp; Cyber Defense](papers.md#malware-phishing--cyber-defense) | 360 |
| [Evaluation, Benchmarks &amp; Red Teaming](papers.md#evaluation-benchmarks--red-teaming) | 1417 |
| [Other LLM Security](papers.md#other-llm-security) | 225 |
<!-- SECPAPERS:STATS:END -->

## Latest papers

<!-- SECPAPERS:LATEST:START -->
| Updated | Paper | Topics | Links |
| --- | --- | --- | --- |
| 2026-12-31 | **Toward Fine-Grained Forgetting:Attribute Unlearning for Multimodal Large Language Models**<br>Junkai Lin, Junkai Chen, Siqi Hou, et al. | Privacy &amp; Data Leakage, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2608.01008) / [PDF](https://arxiv.org/pdf/2608.01008) |
| 2026-12-31 | **EviFix: Strategy-Constrained Evidence Reasoning for Automated Vulnerability Repair**<br>Fujie Zhou, Yang Wang, Lyuye Zhang, et al. | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.50929) / [PDF](https://arxiv.org/pdf/2612.50929) |
| 2026-12-31 | **Securing Explicit Lossy Verification in Speculative Decoding: Regimes, Post-Refusal Pivots, and Probability Floors**<br>Chao Pan | Safety, Alignment &amp; Misuse | [abstract](https://arxiv.org/abs/2612.50822) / [PDF](https://arxiv.org/pdf/2612.50822) |
| 2026-12-31 | **What Was Known That Day: Point-in-Time Evaluation of Vulnerability Matching and Prioritisation**<br>Yuning Jiang, Xinzhe Chen, Jianguo Ding | Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.50666) / [PDF](https://arxiv.org/pdf/2612.50666) |
| 2026-12-31 | **Exact Router Extraction in Production Mixture-of-Experts LLMs**<br>Jiashuo Liu, Yi Chen, Manman Li, et al. | Other LLM Security | [abstract](https://arxiv.org/abs/2612.50417) / [PDF](https://arxiv.org/pdf/2612.50417) |
| 2026-12-31 | **XTwin: A Zero-Middleware Governance and Reliability Microkernel for Always-On LLM Agents**<br>Zenghui Guan | Agent &amp; Tool Security, Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2612.50241) / [PDF](https://arxiv.org/pdf/2612.50241) |
| 2026-12-31 | **Safety $\\times$ Security: AgentS$^2$Range for Evaluating Long-Horizon Cyber Attacks on Agent-based Systems**<br>Wenjie Xiao, Xinhong Duan, Sicheng He, et al. | Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.50228) / [PDF](https://arxiv.org/pdf/2612.50228) |
| 2026-12-31 | **DARWIN: Evolving Jailbreak Adversary and Guardrail for LLM Safety Evaluation and Protection**<br>Weiwei Qi, Zefeng Wu, Zhilin Guo, et al. | Prompt Injection &amp; Jailbreaks, Safety, Alignment &amp; Misuse, Software &amp; Vulnerability Security, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2607.19829) / [PDF](https://arxiv.org/pdf/2607.19829) |
| 2026-12-31 | **TrustContrast: A Minimal-Contrast Benchmark for Over-Refusal and Trust Boundaries in Multi-Agent LLM Systems**<br>Samed Saka | Agent &amp; Tool Security, Safety, Alignment &amp; Misuse, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.50113) / [PDF](https://arxiv.org/pdf/2612.50113) |
| 2026-12-31 | **CryptoArena: Benchmarking Autonomous Cryptographic Engineering and Analysis for LLM Coding Agents**<br>Mingzhao Zhu, Songlei Wang, Bingzhe Wu, et al. | Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.47960) / [PDF](https://arxiv.org/pdf/2612.47960) |
| 2026-12-31 | **Prefill-Only Inference-Cost Attacks and Defenses in Reasoning RAG via Conflict-Induced Hesitation**<br>Chengliang Liu, Liang-Bo Ning, Wenqi Fan, et al. | Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2612.50090) / [PDF](https://arxiv.org/pdf/2612.50090) |
| 2026-12-31 | **Penny Wise, Pixel Foolish: Bypassing Price Constraints in Multimodal Agents via Visual Adversarial Perturbations**<br>Jiachen Qian, Zhaolu Kang | Adversarial ML, Poisoning &amp; Backdoors, Evaluation, Benchmarks &amp; Red Teaming | [abstract](https://arxiv.org/abs/2604.16515) / [PDF](https://arxiv.org/pdf/2604.16515) |
| 2026-12-31 | **Breaking LLM Weight Fingerprints via Normalization Layers**<br>Hanxiu Zhang, Yue Zheng | Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.50048) / [PDF](https://arxiv.org/pdf/2612.50048) |
| 2026-12-31 | **Defusing the Trigger: Trajectory-Informed Attention Rebalancing for LLM Backdoor Mitigation**<br>Kaisheng Fan, Xunzhu Tang, Yishu Gao, et al. | Adversarial ML, Poisoning &amp; Backdoors | [abstract](https://arxiv.org/abs/2604.24162) / [PDF](https://arxiv.org/pdf/2604.24162) |
| 2026-12-31 | **VulnCage-Web: A Platform for Evaluating Agents on White-Box Web Vulnerability Discovery in a Realistic Setting**<br>Haotian Luo, Linxi Jiang, Xinyou Huang, et al. | Agent &amp; Tool Security, Software &amp; Vulnerability Security | [abstract](https://arxiv.org/abs/2612.49728) / [PDF](https://arxiv.org/pdf/2612.49728) |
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
