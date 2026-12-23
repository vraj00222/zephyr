<div align="center">

# Zéphyr

### Papers People Actually Read.

**A multimodal AI research publishing platform that transforms dense academic papers into interactive, beautifully typeset, and source-verified reading experiences.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Zéphyr-3155E7?style=for-the-badge)](https://zephyr-swart-phi.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Source_Code-181717?style=for-the-badge&logo=github)](https://github.com/vraj00222/zephyr)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Mistral](https://img.shields.io/badge/Mistral_AI-FA520F?style=flat-square)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

**435K+ characters processed · 15 reading editions · 117 research figures · 172 factual claims reviewed**

[Overview](#overview) · [Features](#key-features) · [Architecture](#system-architecture) · [AI Pipeline](#multimodal-ai-processing-pipeline) · [Getting Started](#getting-started)

</div>

---

## Overview

Scientific knowledge deserves better than inaccessible, two-column PDFs.

Zéphyr reimagines how researchers, engineers, students, and curious readers interact with academic literature. It transforms research papers into structured digital publications that combine editorial typography, interactive figures, multiple reading depths, conversational AI, and automated factual verification.

Unlike conventional PDF summarization tools, Zéphyr produces persistent, independently readable research editions rather than disposable chatbot responses.

The platform integrates the complete document intelligence lifecycle:

- Academic document ingestion.
- Multimodal optical character recognition.
- Original figure extraction.
- Parallel large language model orchestration.
- Structured content generation.
- Automated factual claim verification.
- Deterministic quotation validation.
- AI-assisted diagram generation and auditing.
- Context-grounded conversational AI.
- Text-to-speech synthesis.
- Interactive frontend rendering.
- Serverless application deployment.

The result is an intelligent digital publishing system that makes scientific research more approachable without deliberately sacrificing its technical substance.

**[Explore Zéphyr →](https://zephyr-swart-phi.vercel.app/)**

---

## Preview

<div align="center">

<img src="./qa2-01-landing-hero.png" alt="Zéphyr research publishing platform landing page" width="100%"/>

<br/>

<img src="./poster-v3-viewport.png" alt="Zéphyr generated research poster" width="85%"/>

</div>

---

## At a Glance

| Metric | Implementation |
|---|---|
| Research papers processed in documented evaluation | 5 |
| Source text processed | 435K+ characters |
| Generated reading editions | 15 |
| Original research figures incorporated | 117 |
| Factual claims reviewed | 172 |
| Parallel content generation tasks | 4 |
| Reading depths | Folio, Octavo, Pamphlet |
| Typical paper processing time | Approximately 2–3 minutes |
| Document ingestion | arXiv URLs and PDF uploads |
| Document intelligence | Mistral OCR |
| Language model orchestration | Mistral Small, Medium and Large |
| Speech synthesis | Voxtral |
| Visual generation | FLUX Kontext |
| GPU-backed image generation | Modal |
| Frontend architecture | Next.js App Router |
| Deployment | Vercel |
| Development methodology | AI-assisted software engineering |

The reported processing metrics describe the documented project workload, not a universal performance guarantee.

---

## The Problem

Academic research is increasingly accessible online, but its presentation remains difficult for many readers.

Traditional research workflows introduce several challenges:

- Dense academic formatting creates unnecessary reading friction.
- Technical figures are frequently separated from the arguments they support.
- Readers must manually decide which sections deserve deeper attention.
- Conventional AI summaries can omit important methodological details.
- Generated explanations may introduce unsupported claims.
- Static PDFs offer limited opportunities for interactive exploration.
- Existing reading workflows rarely integrate visual, textual, and conversational interfaces.

Zéphyr approaches these challenges as a combined document intelligence, AI engineering, and human–computer interaction problem.

---

## Key Features

### 1. Intelligent Research Document Ingestion

Zéphyr accepts research papers through:

- arXiv URLs.
- Academic PDF uploads.
- Drag-and-drop document interaction.

Incoming documents pass through an AI-assisted classification stage before entering the processing pipeline.

The document gatekeeper identifies whether an input resembles an academic research paper and rejects unsuitable documents with contextual feedback.

Accepted papers are processed using multimodal OCR to extract source text and embedded visual material.

This establishes the source document used by subsequent generation and verification stages.

### 2. Three Reading Editions

Zéphyr generates multiple reading experiences from a single source document.

| Edition | Purpose | Reading Depth |
|---|---|---|
| Folio | Comprehensive technical understanding | Full-length |
| Octavo | Focused understanding of the central argument | Intermediate |
| Pamphlet | Rapid assessment of findings and relevance | Concise |

#### Folio

The detailed edition preserves the paper's central argument, methodology, experimental findings, and technical context.

Designed for researchers and engineers seeking substantial understanding without the friction of conventional PDF formatting.

#### Octavo

An intermediate-length edition combines structured explanations with verified source quotations.

Highlighted passages allow readers to distinguish the original authors' words from AI-generated editorial text.

#### Pamphlet

A concise edition presents the research question, key findings, and practical significance for readers assessing whether to study the complete paper.

All three editions originate from the same source document.

### 3. Parallel AI Content Generation

The processing engine orchestrates four concurrent generation tasks:

- Folio edition generation.
- Octavo edition generation.
- Pamphlet edition generation.
- Editorial press notes.

Independent generation stages share the extracted source material.

This architecture reduces sequential dependencies between content generation tasks while supporting distinct editorial objectives.

Generated outputs subsequently undergo validation, correction, and publication.

### 4. Automated Factual Verification

Zéphyr incorporates multiple verification layers to improve the reliability of generated research content.

#### AI-Assisted Proofreading

A dedicated proofreading model compares factual statements in generated editions against the extracted research document.

Potential inconsistencies are identified for targeted correction.

#### Automated Correction

A correction stage applies localized revisions to flagged passages rather than regenerating the entire publication.

This preserves unaffected content while addressing identified problems.

#### Deterministic Quotation Verification

Source quotations are validated through normalized string matching against extracted source text.

Unlike semantic similarity or model-based judgments, this verification mechanism does not require another generative model.

#### Transparent Verification Indicators

The reading interface communicates proofreading results through verification indicators and reviewed-claim counts.

When verification results are insufficiently reliable, the interface avoids displaying an unjustified confidence indicator.

These mechanisms reduce certain factual consistency risks but do not guarantee that generated editions are error-free.

### 5. Original Research Figure Extraction

Zéphyr preserves visual evidence from the source paper.

Mistral OCR extracts original research figures, which are incorporated alongside relevant explanations and experimental findings.

The generation pipeline constrains figure references to the available extracted assets.

This helps prevent references to nonexistent figures and connects visual evidence with the surrounding research discussion.

Supported visual material may include:

- Experimental result plots.
- Architecture diagrams.
- Ablation study figures.
- Performance comparisons.
- Scientific illustrations.
- Data visualizations.

### 6. Interactive Editorial Reading Experience

Zéphyr combines modern web application engineering with editorial design.

The interface includes:

- Responsive reading layouts.
- Dynamic edition switching.
- Inline source quotation highlighting.
- Citation previews.
- Interactive research galleries.
- Contextual text selection.
- Animated transitions.
- Original figure placement.
- Reading-depth controls.
- Verification indicators.
- Printable research artifacts.

The visual system uses typography, whitespace, motion, and visual hierarchy to improve the reading experience.

### 7. Context-Grounded Research Assistant

Readers can ask questions about the paper directly within the edition.

The conversational assistant receives paper-specific context and is instructed to ground its responses in that material.

Example questions include:

- What problem does this paper address?
- Why was this architecture introduced?
- What are the main experimental findings?
- How does the proposed method differ from previous work?
- What are the limitations of this approach?
- What assumptions does the methodology rely on?

Responses are streamed to the frontend, allowing readers to consume answers incrementally.

Paper grounding reduces the likelihood of unrelated answers, although generated responses still require critical evaluation.

### 8. Le Chat — Multimodal Research Companion

Le Chat integrates conversational AI and speech synthesis into the research reading experience.

Capabilities include:

- Context-aware paper questions.
- Streamed conversational responses.
- Keyboard-accessible interaction.
- Text-to-speech playback.
- Voice playback controls.
- Automatic interruption when a new question is submitted.
- Contextual reading prompts.

The companion uses Voxtral speech synthesis to convert generated responses into spoken explanations.

### 9. AI-Generated Research Posters

Each research paper can be presented through a complementary poster experience.

The poster combines:

- Typeset paper titles.
- Structured research findings.
- Editorial composition.
- Original or generated visual material.
- Technical architecture illustrations.
- Print-oriented layouts.

Hero artwork can be generated through FLUX Kontext using GPU-backed infrastructure on Modal.

Poster image generation is separated from the factual research text pipeline.

### 10. Automated Diagram Generation and Auditing

Technical architecture illustrations can be generated as structured SVG diagrams.

A separate auditing stage evaluates generated diagrams against source material and requested specifications.

Incorrect illustrations may be revised or discarded rather than automatically published.

This creates a generation–evaluation–correction workflow for visual AI outputs.

---

## System Architecture

```mermaid
flowchart TD
    A["arXiv URL or PDF Upload"] --> B["Document Classification"]

    B -->|Accepted| C["Mistral OCR"]
    B -->|Rejected| D["Contextual Feedback"]

    C --> E["Extracted Source Text"]
    C --> F["Original Research Figures"]

    E --> G["Parallel Generation Orchestrator"]

    G --> H["Folio"]
    G --> I["Octavo"]
    G --> J["Pamphlet"]
    G --> K["Press Notes"]

    H --> L["Structured Research Editions"]
    I --> L
    J --> L
    K --> L

    L --> M["AI Proofreader"]
    E --> M

    M --> N["Targeted Corrections"]
    N --> O["Deterministic Quote Verification"]

    E --> O
    F --> P["Figure Reference Validation"]
    O --> P

    P --> Q["Published Research Edition"]

    Q --> R["Interactive Next.js Frontend"]
    Q --> S["Context-Grounded AI Assistant"]
    Q --> T["Poster Generation"]

    S --> U["Streaming Text Responses"]
    U --> V["Voxtral Speech Synthesis"]

    T --> W["Diagram Generation"]
    W --> X["Visual Audit"]

    X --> Y["Printable Research Poster"]
```

### Architectural Responsibilities

| Component | Responsibility |
|---|---|
| Document ingestion | Accepts academic PDFs and research URLs |
| Classification layer | Filters unsuitable input documents |
| OCR subsystem | Extracts text and original visual assets |
| Generation orchestrator | Coordinates parallel LLM tasks |
| Editorial models | Produce structured reading editions |
| Proofreader | Evaluates factual consistency |
| Corrector | Revises flagged generated passages |
| Quotation validator | Checks source quotations deterministically |
| Figure validator | Restricts references to available visual assets |
| Publication layer | Produces structured research artifacts |
| Research assistant | Generates paper-grounded answers |
| Voice subsystem | Synthesizes spoken explanations |
| Poster pipeline | Generates complementary visual publications |
| Frontend application | Presents interactive reading experiences |

---

## Multimodal AI Processing Pipeline

Zéphyr uses specialized models for different stages of document understanding, generation, verification, and interaction.

### Model Responsibilities

| Model / Technology | Responsibility |
|---|---|
| Mistral OCR | Document parsing, text extraction and figure extraction |
| Mistral Small | Document classification and factual proofreading |
| Mistral Medium | Edition generation, corrections and contextual Q&A |
| Mistral Large | Technical SVG diagram generation |
| Voxtral | Text-to-speech synthesis |
| FLUX Kontext | Research poster artwork |
| Modal | GPU-backed visual generation infrastructure |
| Deterministic validation | Source quotation and figure-reference checking |

The system delegates specialized responsibilities to different models instead of relying on a single unrestricted generation request.

### Processing Stages

```mermaid
flowchart LR
    A["Receive"] --> B["Classify"]
    B --> C["Read"]
    C --> D["Generate"]
    D --> E["Proofread"]
    E --> F["Correct"]
    F --> G["Validate"]
    G --> H["Publish"]
```

### Stage 1 — Receive and Classify

The system accepts an academic document and determines whether it is suitable for processing.

### Stage 2 — Read

The OCR subsystem extracts document text and original figures.

The extracted content becomes the common source for downstream tasks.

### Stage 3 — Generate

Multiple independent language model requests produce different reading depths and editorial metadata.

### Stage 4 — Proofread

Generated factual content is reviewed against the extracted document.

### Stage 5 — Correct

Flagged passages undergo targeted revisions.

### Stage 6 — Validate

Quotation strings and figure references are checked against available source artifacts.

### Stage 7 — Publish

Validated content is assembled into interactive research editions.

---

## Parallel Processing Architecture

A central engineering decision is the separation of content generation into independent workloads.

```mermaid
flowchart TD
    A["OCR Source Document"] --> B["Task Orchestrator"]

    B --> C["Task 1: Folio"]
    B --> D["Task 2: Octavo"]
    B --> E["Task 3: Pamphlet"]
    B --> F["Task 4: Press Notes"]

    C --> G["Join Results"]
    D --> G
    E --> G
    F --> G

    G --> H["Proofreading"]
    H --> I["Correction"]
    I --> J["Publication"]
```

For sequential generation, the total generation latency can be approximated by:

$$
T_{\text{sequential}} =
\sum_{i=1}^{4} T_i
$$

For concurrent generation, the idealized latency becomes:

$$
T_{\text{parallel}} \approx
\max(T_1,T_2,T_3,T_4)
+
T_{\text{orchestration}}
$$

Actual processing latency also includes OCR, verification, correction, API communication, and provider-side scheduling.

An approximate end-to-end processing model is:

$$
T_{\text{total}} =
T_{\text{OCR}}
+
T_{\text{generation}}
+
T_{\text{verification}}
+
T_{\text{publication}}
$$

The project documentation reports typical paper processing times of approximately two to three minutes.

The parallel architecture reduces avoidable sequential dependencies, but its exact speedup depends on model response times and API constraints.

---

## AI Reliability and Output Validation

Generative AI reliability is a core architectural concern rather than an optional frontend feature.

Zéphyr combines probabilistic generation with deterministic validation and explicit uncertainty handling.

### Layer 1 — Source-Grounded Generation

Generation requests are provided with extracted document content.

The models are instructed to preserve relevant research facts and distinguish editorial explanation from direct quotations.

### Layer 2 — Factual Claim Review

Let the generated edition contain a collection of factual statements:

$$
C=\{c_1,c_2,\ldots,c_n\}
$$

A proofreading model evaluates these claims using the available source document.

Conceptually:

$$
V(c_i,S)
\rightarrow
\{\text{supported},\text{flagged}\}
$$

Where:

- $c_i$ is a generated factual claim.
- $S$ is the extracted source document.
- $V$ represents the verification process.

Flagged statements can be passed to the correction stage.

This formulation describes the conceptual verification architecture, not a formally proven factual entailment model.

### Layer 3 — Deterministic Quotation Matching

Let $q$ represent a generated quotation and $S$ represent extracted source text.

The quotation verification condition is:

$$
\operatorname{Verified}(q,S)=
\begin{cases}
1,&N(q)\text{ occurs in }N(S)\\
0,&\text{otherwise}
\end{cases}
$$

Where $N$ represents text normalization.

This check establishes whether normalized quotation text appears in the extracted source.

It does not establish that the quotation has been interpreted correctly or presented in its original context.

### Layer 4 — Visual Reference Validation

Let the OCR subsystem extract a set of available figures:

$$
F=\{f_1,f_2,\ldots,f_m\}
$$

Generated figure references are constrained to the available set:

$$
R_{\text{generated}}\subseteq F
$$

References to unavailable assets can be rejected.

### Layer 5 — Diagram Auditing

Generated technical illustrations undergo a separate evaluation stage.

```mermaid
flowchart LR
    A["Generate Diagram"] --> B["Audit Against Source"]
    B -->|Accepted| C["Publish"]
    B -->|Flagged| D["Revise"]
    D --> E["Re-audit"]
    E -->|Accepted| C
    E -->|Rejected| F["Discard"]
```

### Layer 6 — Verification Transparency

The application communicates reviewed and flagged claim counts.

The flagged-claim proportion can be expressed as:

$$
r_{\text{flagged}} =
\frac{N_{\text{flagged}}}{N_{\text{reviewed}}}
$$

The documented implementation suppresses the proofreading confidence indicator when more than 40% of reviewed claims are flagged.

This prevents the interface from presenting an overly reassuring verification signal when the review process identifies substantial uncertainty.

---

## Frontend Architecture

Zéphyr is built around a modern TypeScript-based web application using Next.js, React, Tailwind CSS, and Framer Motion.

```mermaid
flowchart TD
    A["Next.js App Router"] --> B["Landing Experience"]
    A --> C["Processing View"]
   
