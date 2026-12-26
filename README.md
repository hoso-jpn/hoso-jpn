# Hoso

**ML / AI Infrastructure Engineer — Secure AI Systems × Agricultural Genomics**

Building reliable AI systems under strict security and operational constraints (closed networks, cloud infrastructure, and offline environments), with a background in plant genetics and crop breeding.

---

## Current Work

ML Engineer working across application development, local AI inference, and cloud/on-premise infrastructure.

- **Cloud & On-Premise AI Infrastructure** — Designing and operating AWS (EKS, Terraform, RDS, S3, KMS, Backup, WAF) and closed-network GPU/CPU environments, from non-functional requirements through disaster recovery drills and soak testing.
- **Local LLM & ASR Evaluation** — Selecting and benchmarking local LLMs (Dense / MoE) and Japanese speech-to-text models across GPU and CPU constraints, balancing latency, accuracy, and resource limits.
- **AI Application & Workflow Platforms** — Improving document-review AI accuracy and building governance features (approval flows, RBAC, plugins) on LLM workflow platforms such as Dify.
- **Verification-First Engineering** — Defining clear design goals before implementation and validating changes through reproducible benchmarks and explicit acceptance criteria.

---

## Public Repositories (Florigen AI)

Long-term independent R&D applying reproducible data pipelines and offline-capable AI to agricultural fieldwork, observation, and breeding trials.

| Repository | Description |
| :--- | :--- |
| [crop-variant-pipeline](https://github.com/hoso-jpn/crop-variant-pipeline) | Reproducible FASTQ-to-cohort-VCF and GS-panel pipeline for diploid crops (validated on adzuki bean public data) |
| [crop-gwas-evidence](https://github.com/hoso-jpn/crop-gwas-evidence) | GWAS evidence and marker evaluation for diploid crops |
| [crop-genomic-selection](https://github.com/hoso-jpn/crop-genomic-selection) | ResNet + linear hybrid experiments for genomic prediction |

---

## Core Tech Stack

- **Infrastructure & Cloud:** AWS (EKS, Terraform, RDS, S3, KMS, WAF), Docker, Kubernetes, Linux
- **AI / ML:** Python, PyTorch, Local LLMs, ASR (Whisper / Cohere / Qwen3-ASR), Dify, RAG, Evaluation
- **Bioinformatics:** Nextflow, BWA, GATK, samtools, bcftools, GWAS, Genomic Selection
- **Web / Dev:** TypeScript, FastAPI, GitHub Actions, AI-assisted development

---

## Background & Links

Previously spent 6 years in Hokkaido researching plant genetics, molecular breeding, and smart agriculture (adzuki bean / soybean).

- **Blog:** https://blog.florigen.ai/
- **ResearchMap:** https://researchmap.jp/hosokawa-yusuke
- **LAPRAS:** https://lapras.com/public/CEV7BBV

---

## 日本語プロフィール（要約）

セキュリティや運用制約のある環境（閉域網・クラウド基盤）でのAIシステム構築・運用を専門とするMLエンジニアです。金融機関向け閉域ローカルLLM基盤の開発・精度改善から、研究データ向けAI基盤のAWSインフラ設計（EKS / Terraform）・復元試験・性能計測、ローカルLLMおよび日本語音声認識モデルの比較検証まで幅広く担当しています。

前職では北海道で6年間、植物の遺伝育種やスマート農業の研究に従事しました。個人研究（Florigen AI）では、公開データを用いた再現性の高い作物ゲノム解析パイプラインの整備や、将来的に農作業・観察・育種試験を支えるオフラインAI技術を探求しています。
