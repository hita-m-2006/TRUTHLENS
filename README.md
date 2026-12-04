# 🔍 TruthLens — AI-Powered Digital Forensics & Deepfake Detection System

![Event](https://img.shields.io/badge/Hackathon-Saptha%20Hacks%20'26-6366F1?style=for-the-badge)
![Team](https://img.shields.io/badge/Team-Lace%20Coders-0EA5E9?style=for-the-badge)
![Problem Statement](https://img.shields.io/badge/Problem%20Statement-04-8B5CF6?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Digital%20Forensics%20%26%20Deepfake%20Detection-10B981?style=for-the-badge)

> **The Challenge is Multimodal. The Response Must Be, Too.**  
> **TruthLens** is a unified, AI-powered digital forensics and deepfake detection platform designed to verify the authenticity of images, videos, audio recordings, text documents, and social media video URLs—correlating cross-modal evidence through the **TruthLens Evidence Intelligence Engine (TEIE)** while preserving forensic evidence integrity.

**Keywords:** `Digital Forensics` · `Deepfake Detection` · `Evidence Integrity` · `Multimodal AI` · `Audio Spoofing Detection` · `Text Plagiarism Analysis` · `Social Media Forensics` · `Cross-Modal Correlation` · `TEIE` · `SHA-256`

---

## 📖 Project Description

The rapid proliferation of generative AI has dramatically lowered the barrier to creating highly realistic synthetic media—including manipulated photographs, deepfake videos, cloned voices, and misleading or plagiarized text. Traditional forensic tools are typically fragmented and format-specific, forcing investigators to manually inspect one medium at a time. This isolated workflow requires substantial time and technical expertise, making it difficult to detect subtle manipulations or uncover relationships and inconsistencies across different pieces of evidence.

**TruthLens** addresses this gap by consolidating multimodal forensic analysis into a single, streamlined investigation platform. Built around a modular 5-layer architecture, TruthLens accepts raw digital evidence across multiple formats, validates and cryptographically hashes original files (`SHA-256`) to guarantee chain-of-custody integrity, executes specialized AI/ML detection models for each modality, and synthesizes the findings through **TEIE (TruthLens Evidence Intelligence Engine)**. The result is an investigation-ready interactive dashboard and structured forensic PDF reports that accelerate evidence screening and elevate investigative accuracy.

---

## 🎯 Problem Statement & Objectives

### The Core Challenges
* **Rapid Generative AI Growth:** High-fidelity neural networks make synthetic media increasingly indistinguishable to the naked eye or ear.
* **Rising Volume of Manipulated Media:** Surge in forged images, deepfake videos, synthetic speech, and misleading text across digital platforms.
* **Format-Specific Fragmentation:** Existing forensic tools analyze only a single media type in isolation.
* **High Time & Expertise Barrier:** Manual verification is slow, resource-intensive, and difficult to scale.
* **Disconnected Evidence:** Independent analysis prevents investigators from spotting cross-media patterns and contradictions.

### Six Clear Objectives
1. **Unify Evidence:** Bring image, video, audio, text, and social media URLs into one integrated platform.
2. **Detect Manipulation:** Inspect visual and acoustic media for AI generation, splicing, and tampering indicators.
3. **Analyse Text:** Perform text similarity analysis to identify matching content, plagiarism, and textual inconsistencies.
4. **Correlate with TEIE:** Connect findings across separate analysis modules to build a holistic forensic view.
5. **Protect Evidence:** Preserve original digital assets with cryptographic hashing while generating structured reports.
6. **Speed Investigations:** Improve screening efficiency, clarity, and organization for digital investigators.

---

## 🧩 Proposed Solution & Key Modules

Five specialized analyzers feed into one shared evidence-intelligence layer:

| Module | Core Function | Key Indicators Analyzed |
| :--- | :--- | :--- |
| **🖼️ Image Analysis** | Examines uploaded images for manipulation and synthetic origin. | Editing traces, compression/noise anomalies, AI-generation artifacts, and structural inconsistencies. |
| **🎬 Video Analysis** | Analyzes uploaded video files for synthetic manipulation. | Deepfake indicators, frame-level visual inconsistencies, temporal anomalies, and AI-generated content cues. |
| **🎙️ Audio Analysis** | Inspects audio signals using acoustic features and AI models. | Synthetic speech signatures, voice cloning artifacts, spectral anomalies, and audio spoofing indicators. |
| **📝 Text Analysis** | Evaluates textual evidence for authenticity and originality. | Text similarity scoring, matching content detection, potential plagiarism, and suspicious textual inconsistencies. |
| **🔗 Social Media Video Analysis** | Retrieves and evaluates supported social media video links. | Automated content retrieval followed by AI-generation and manipulation screening. |
| **🧠 TruthLens Evidence Intelligence Engine (TEIE)** | Shared cross-modal intelligence layer. | Aggregates scores and indicators across all modules to identify cross-modal relationships, corroborations, and inconsistencies. |

---

## 🏗️ Detailed System Architecture

TruthLens is engineered as **five interconnected, modular layers** that transform raw digital evidence into investigation-ready forensic output.

### High-Level Architecture Diagram

```mermaid
flowchart TB
    subgraph L1["1. INPUT LAYER (Accept Evidence)"]
        direction LR
        I1[Images]
        I2[Videos]
        I3[Audio]
        I4[Text]
        I5[Social Media Video URLs]
    end

    subgraph L2["2. PREPROCESSING & INTEGRITY LAYER (Prepare Evidence)"]
        direction LR
        P1[File & URL Validation]
        P2[Original Preservation & SHA-256 Hashing]
        P3[Content Retrieval & Media Normalization]
    end

    subgraph L3["3. AI ANALYSIS LAYER (Specialized Modality Analyzers)"]
        direction LR
        A1[Image Analyzer<br/>OpenCV / PyTorch]
        A2[Video & URL Analyzer<br/>Frame Extraction / DL]
        A3[Audio Analyzer<br/>Librosa / Acoustic ML]
        A4[Text Analyzer<br/>Transformers / NLP]
    end

    subgraph L4["4. INTELLIGENCE LAYER (Correlate Findings)"]
        TEIE[TEIE — TruthLens Evidence Intelligence Engine<br/>Cross-Modal Pattern & Inconsistency Correlation]
    end

    subgraph L5["5. OUTPUT LAYER (Present Results)"]
        direction LR
        O1[Interactive Application Dashboard]
        O2[Structured Forensic PDF Report Generator]
    end

    L1 --> L2
    L2 --> L3
    L3 --> L4
    L4 --> L5
```

### Layer-by-Layer Breakdown

#### 1. Input Layer (*Accept Evidence*)
* Acts as the unified ingestion interface for investigators via the React web frontend.
* Supports multi-format uploads including **images**, **videos**, **audio clips**, **text documents/snippets**, and **supported social media video URLs**.
* Enforces initial client-side format checks and clean modal-based upload workflows.

#### 2. Preprocessing & Integrity Layer (*Prepare Evidence*)
* **Validation:** Verifies file types, structural integrity, size bounds, and URL accessibility before passing data downstream.
* **Evidence Integrity:** Immediately preserves the untouched original artifact and computes a cryptographic **SHA-256 hash** to establish a tamper-evident fingerprint.
* **Content Retrieval & Extraction:** Fetches accessible video streams from supported social media links, extracts video frames (via OpenCV), extracts acoustic features/spectrograms (via Librosa), and tokenizes/normalizes text inputs for model consumption.

#### 3. AI Analysis Layer (*Individual AI/ML Models*)
* Runs modular, modality-specific inference pipelines independently so each evidence format is evaluated by the right specialized model:
  * **Image Pipeline:** Detects pixel-level editing traces, synthetic generation patterns, and visual artifacts.
  * **Video Pipeline:** Evaluates extracted frames and temporal consistency to surface deepfake and synthetic video cues.
  * **Audio Pipeline:** Processes acoustic features to distinguish genuine human speech from neural vocoder outputs and spoofed audio.
  * **Text Pipeline:** Uses Transformer-based NLP models to measure text similarity, identify overlapping/plagiarized segments, and flag textual inconsistencies.

#### 4. Intelligence Layer (*TEIE — TruthLens Evidence Intelligence Engine*)
* The core architectural innovation of TruthLens. Rather than presenting isolated scores, **TEIE** ingests the structured outputs from all active modality analyzers.
* Performs **cross-module correlation** to uncover relationships across evidence sources (e.g., matching suspicious audio synthesis with visual lip-sync/frame artifacts in a video, or linking manipulated media with misleading text claims).
* Produces a unified risk profile and consolidated forensic perspective.

#### 5. Output Layer (*Present Results*)
* **Application Dashboard:** Visualizes per-modality verdicts, confidence scores, detected manipulation indicators, and TEIE correlation insights in a clean, scannable interface.
* **Forensic PDF Report Generation:** Compiles case metadata, SHA-256 file hashes, module-wise findings, and TEIE correlation summaries into a structured, downloadable forensic PDF report suitable for documentation and review.

---

## ⚙️ End-to-End Working Workflow

```mermaid
flowchart LR
    S1["1. Evidence Upload /<br/>Social Media URL"] --> S2["2. File Validation &<br/>Content Retrieval"]
    S2 --> S3["3. Preprocessing &<br/>SHA-256 Hashing"]
    S3 --> S4["4. Individual AI/ML<br/>Analysis"]
    S4 --> S5["5. TEIE Evidence<br/>Correlation"]
    S5 --> S6["6. Results<br/>Dashboard"]
    S6 --> S7["7. Forensic PDF<br/>Report Generation"]
```

1. **Evidence Upload / Social Media URL:** The investigator uploads digital evidence files (image, video, audio, text) or submits a supported social media video URL.
2. **File Validation & Content Retrieval:** The backend validates file integrity and MIME types, or retrieves accessible media content from the submitted URL.
3. **Preprocessing:** Original files are preserved and hashed (`SHA-256`); media is decoded and transformed into model-ready tensors, frames, spectrograms, or text embeddings.
4. **Individual AI/ML Analysis:** Specialized PyTorch, Hugging Face, OpenCV, Librosa, and Transformer pipelines analyze each evidence item.
5. **TEIE Evidence Correlation:** The TruthLens Evidence Intelligence Engine correlates indicators across modules to detect cross-modal patterns and inconsistencies.
6. **Results Dashboard:** Findings, confidence metrics, and forensic indicators are rendered interactively on the dashboard.
7. **Forensic PDF Report Generation:** A structured forensic report containing hashes, module findings, and correlated conclusions is exported as a PDF.

---

## 🛡️ Security & Evidence Integrity

Digital forensics demands that analysis never alters the underlying evidence. TruthLens embeds integrity into its core pipeline:
* **Strict Upload Validation:** Rejects malformed or unsupported payloads before processing.
* **Original Asset Preservation:** All preprocessing and inference run on working copies so original evidence remains unmodified.
* **Cryptographic Hashing (SHA-256):** Generates a deterministic SHA-256 digest upon ingestion and embeds it into the final forensic PDF report to verify that the analyzed file matches the original submission.

---

## 🛠️ Technology Stack (Modular by Design)

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, HTML5, CSS3, JavaScript |
| **Backend** | Python, FastAPI |
| **AI / Machine Learning** | PyTorch, Hugging Face |
| **Media & NLP Processing** | OpenCV, Librosa, Transformers |
| **Intelligence Engine** | TEIE (Cross-Module Correlation Engine) |
| **Integrity & Reporting** | SHA-256 Cryptographic Hashing, Structured PDF Generation |

---

## 📊 Platform Capabilities & Impact

* **One Integrated Investigation Platform:** Eliminates switching between disconnected single-format forensic utilities.
* **Faster Initial Evidence Screening:** Automates first-pass triage across images, videos, audio, text, and social links.
* **Cross-Media Pattern Visibility:** TEIE highlights correlations and contradictions that single-modality checks miss.
* **Organized, Defensible Reporting:** Combines SHA-256 integrity verification with clean, structured PDF reports.

---

## 🚀 Future Enhancements & Roadmap

TruthLens is architected to evolve from a hackathon prototype into a production-grade forensic suite across four strategic pillars:

### Phase 1: Advanced Deepfake Models & Explainable AI (XAI)
* **Next-Gen Multimodal Detectors:** Integrate state-of-the-art Vision Transformers (ViT), frequency-domain PRNU/DCT artifact analyzers, and diffusion-specific detectors to keep pace with newer generative models.
* **Explainable AI (XAI) Overlays:** Move beyond black-box confidence scores by rendering **Grad-CAM heatmaps** for images/videos, **anomaly-highlighted Mel-spectrograms** for audio, and **token-level attribution** for text so investigators can see *why* a file was flagged.
* **C2PA Content Credentials:** Add native parsing and verification of cryptographic C2PA provenance manifests embedded by modern cameras and AI platforms.

### Phase 2: Manipulated-Region Identification & Granular Localization
* **Pixel-Level Forgery Masks:** Pinpoint exact spliced, inpainted, or face-swapped regions inside images and individual video frames rather than issuing only a whole-file verdict.
* **Timestamped Audio/Video Pinpointing:** Highlight exact second-by-second intervals where voice splicing, vocoder transitions, or temporal deepfake glitches occur.

### Phase 3: Real-Time Audio/Video Streams & Regional Language Support
* **Live Stream & Call Verification:** Extend the inference pipeline with low-latency streaming analysis to flag synthetic voices and live deepfake video feeds in real time.
* **Multilingual & Regional Language Forensics:** Expand audio spoofing and text plagiarism/consistency models to support Indian regional languages and code-mixed speech/text.

### Phase 4: Cloud Scale & Forensic Ecosystem Integrations
* **Distributed Cloud Architecture:** Containerize each analyzer module (Docker/Kubernetes) with asynchronous job queues (Celery/Redis) and GPU autoscaling for high-throughput batch investigations.
* **Chain-of-Custody & Case Management:** Add role-based access control (RBAC), immutable audit logs, and multi-evidence case workspaces for investigative teams.
* **External Forensic Integrations:** Provide REST APIs, browser extensions for one-click social media verification, and export compatibility with standard digital forensics suites and SIEM tools.

---

## 💻 Getting Started

### Prerequisites
* Node.js (v18+)
* Python (3.10+)

### 1. Clone the Repository
```bash
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Backend Setup (Python / FastAPI)
```bash
cd backend
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

### 3. Frontend Setup (React)
```bash
cd frontend
npm install
npm run dev
```

### 4. Environment Variables
Create a `.env` file in the root or respective service directory:
```env
VITE_API_BASE_URL=http://localhost:8000
# Add any model API keys if applicable
```

---

## 👥 Team — Lace Coders

Built for **Saptha Hacks '26** at **Sapthagiri NPS University** (*Problem Statement No: 04*).

* **Team Name:** Lace Coders
* **Contributors:** Chinamyi M, Abhishek S Halemani

---

## 📄 License

This project is developed for educational and hackathon purposes. See the `LICENSE` file for details.
