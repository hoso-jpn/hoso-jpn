# Hoso

**Robust AI Infrastructure × Plant Genetics × Agricultural AI**

I am a software/AI engineer specializing in **secure, offline-first AI infrastructure** and a researcher building a long-term portfolio around **agricultural AI**. My work bridges the gap between high-security, constraint-heavy AI environments (closed networks, on-premise) and field-oriented agricultural technology.

| | |
|---|---|
| **Work** | Secure, offline-first AI infrastructure for environments with strict security and network constraints — [details](#-professional-engineering-robust-ai-infrastructure) |
| **R&D** | Florigen AI, a long-term research and engineering initiative for offline-first agricultural AI *(in development)* — [details](#-rd-portfolio-florigen-ai-in-development) |
| **Public repos** | [crop-variant-pipeline](https://github.com/hoso-jpn/crop-variant-pipeline) · [crop-gwas-evidence](https://github.com/hoso-jpn/crop-gwas-evidence) · [crop-genomic-selection](https://github.com/hoso-jpn/crop-genomic-selection) |
| **Background** | Plant genetics and molecular breeding research in Hokkaido, Japan |
| **Links** | [GitHub](https://github.com/hoso-jpn) · [ResearchMap](https://researchmap.jp/hosokawa-yusuke) · [LAPRAS](https://lapras.com/public/CEV7BBV) · [Blog](https://blog.florigen.ai/) |

---

## 🏢 Professional Engineering: Robust AI Infrastructure

Currently at an AI engineering company, I specialize in delivering robust AI systems for environments with strict security and network constraints, such as financial institutions and local governments.

- **Offline-First & On-Premise AI** — Architecting and deploying AI pipelines (Local LLMs, Whisper, pyannote) on on-premise GPU systems (e.g., NVIDIA DGX Spark) completely isolated from external networks, managing local model caches and GPU optimization.
- **Secure LLM Platforms** — Building secure infrastructure for production LLM/RAG platforms (like Dify) in closed networks, implementing audit logs, granular RBAC (Role-Based Access Control), and custom offline-compatible plugins.
- **LLM Quality Assurance (QA)** — Moving AI outputs from "black-box" to "auditable" by designing regression testing frameworks, automated scoring systems, and baseline comparison pipelines to establish quantitative service-in criteria.
- **High-Velocity AI-Assisted Development** — Working with AI coding agents (Claude, Codex) as co-authors on roughly 20% of commits overall and over 40% in peak delivery months. This enabled 240+ PRs and 200+ structured, team-ready issues within a 6-month period.

---

## 🌱 R&D Portfolio: Florigen AI *(in development)*

**Florigen AI** is my independent, long-term research and engineering initiative for offline-first agricultural AI. It leverages my hands-on experience in secure, offline AI infrastructure to build agricultural systems that keep working even in fields without internet access.

> Building agricultural infrastructure that works while the farmer sleeps.

### Public Research & Engineering

Reproducible analysis of public crop genomic datasets, including WGS-to-variant pipelines, GWAS re-analysis, and genomic prediction experiments.

| Repository | Description | Status |
|---|---|---|
| [crop-variant-pipeline](https://github.com/hoso-jpn/crop-variant-pipeline) | Reproducible FASTQ-to-cohort-VCF variant calling and GS-panel pipeline for diploid crops, validated on adzuki bean public data | Public / active |
| [crop-gwas-evidence](https://github.com/hoso-jpn/crop-gwas-evidence) | GWAS evidence and marker evaluation for diploid crops | Public |
| [crop-genomic-selection](https://github.com/hoso-jpn/crop-genomic-selection) | ResNet + linear hybrid experiments for genomic prediction | Public |

These repositories demonstrate reproducible crop-genomics engineering on public data.

<details>
<summary><b>Private Product Development</b></summary>

Audit-oriented workflows for checking whether genotype, phenotype, sample metadata, and reference information are consistent enough to support downstream analysis without silently repairing ambiguous data.

| Project | Description | Status |
|---|---|---|
| Breeding Genomics Readiness Audit | Offline-first assessment workflow for evaluating whether breeding-genomics data is ready for downstream analysis | Pre-alpha / Private |

Product-specific decision logic, calibration, delivery workflows, and customer-sensitive assets are developed privately.

</details>

<details>
<summary><b>Long-term Direction: Agricultural Physical AI</b></summary>

Field robotics, ROS2 / Nav2-based autonomous navigation, LiDAR/camera sensor fusion, and edge AI deployment for offline agricultural environments (e.g., autonomous weeding robots).

| Area | Status |
|---|---|
| ROS2 / Isaac Sim / Nav2 | In development |
| YOLO-based crop and weed perception | In development |
| Edge AI on embedded hardware | Planned |
| Field robotics for adzuki bean weeding | Planned |

</details>

---

## ⚙️ Engineering Principles

- **Offline-first** — Sensitive data (proprietary, research, or customer) should not require external SaaS or cloud upload.
- **Auditable & No silent repair** — Record counts, decision rules, and AI outputs should be traceable. Ambiguous data should be surfaced, not silently rewritten.
- **Reproducible** — Analysis and AI builds must be rerunnable from explicit inputs, versions, and configurations.
- **Evidence over claims** — Supported scale, accuracy, and readiness should be backed by measured evidence and explicit testing frameworks.

---

## 🔐 Open Science & IP Policy

<details>
<summary>What is open and what is closed / controlled</summary>

**Open**

- Reproducible pipelines based on public data
- Generic methods intentionally extracted from product development
- Technical benchmarks

**Closed / Controlled**

- Customer data
- Proprietary SNP panel designs
- Product-specific decision logic
- Production calibration
- Customer-specific adapters
- Commercial delivery workflows

</details>

---

## 🛠 Technical Areas

**AI / Machine Learning Infrastructure**  
PyTorch · Local LLMs · Whisper · pyannote · Dify · Secure AI · Offline inference · E2E AI Evaluation

**Bioinformatics and Genomics**  
BWA · GATK · samtools · bcftools · Nextflow · GWAS · QTL analysis · Genomic selection

**Physical AI and Robotics**  
ROS2 · Isaac Sim · Nav2 · YOLO · Edge AI · Jetson

**Software Engineering**  
Python · TypeScript · Docker / GPU Containers · CI/CD · RAG Architecture

---

## 📖 Background

- Plant genetics and molecular breeding research in Hokkaido, Japan (SNP calling, GWAS, flowering-time genetics for adzuki bean and soybean).
- Translating biological domain knowledge and rigorous QA practices into robust AI engineering.

---

## 🇯🇵 プロフィール要約（About Me in Japanese）

**高信頼・高セキュリティAIインフラ × 農業AI**

外部ネットワークに依存できない制約環境（金融機関の閉域網、自治体オンプレミス、電波の届かない農業現場）において、高セキュリティ・オフラインファーストなAIインフラを構築・運用するエンジニアです。直近の実務では、DGXS実機やDify基盤でのローカルLLM/音声処理パイプライン構築、AI出力の厳格な品質保証（回帰テスト・採点器設計）、AI協業による高速な機能デリバリーを主導してきました。

長期的には、この技術基盤をライフワークであるアグリテックへ展開する研究開発プロジェクト「Florigen AI」を推進しています。北海道での植物遺伝学・分子育種研究の知見を活かし、機密ゲノムデータを手元で安全に解析できる育種データ基盤や、夜間の圃場で自律稼働する除草ロボット（ROS2/エッジAI）、育種家の観察を昼夜問わず代替できる管理ロボットの社会実装を目指しています。

- **専門領域:** オフライン/オンプレミスAIインフラ、ローカルLLM、バイオインフォマティクス（GWAS/WGS解析パイプライン）、物理AI/ロボティクス（ROS2/Nav2）
- **開発姿勢:** 曖昧なデータを暗黙修正しない厳格なデータ監査（No silent repair）、測定可能な根拠に基づく品質評価
