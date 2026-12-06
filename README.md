<div align="center">

# Shilp AI
### A Multimodal Generative-AI Framework for the Digital Empowerment of Traditional Artisans

**Technical Report & System Documentation**

[![Live](https://img.shields.io/badge/Live-shilp--ai.vercel.app-black?logo=vercel)](https://shilp-ai.vercel.app/)
![Next.js](https://img.shields.io/badge/Next.js-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-blue?logo=typescript)
![License](https://img.shields.io/badge/license-MIT-green)

*<Author Name(s)> · <Institution / Organisation> · December 2026*

</div>

---

## Abstract

Traditional artisans are a large, economically vulnerable part of the creative economy. Their products are culturally rich, yet they remain under-represented in digital marketplaces. The main barriers are not about craft: they are informational, linguistic and technological. Artisans often lack product photography, persuasive copywriting in the buyer's language, a pricing strategy and the know-how to use digital platforms.

This report presents **Shilp AI**, a web-based system that uses **multimodal large language models (LLMs)** to turn an artisan's raw input (a product photograph plus informal notes, typed or spoken, in their own language) into a structured, market-ready product listing. A listing includes a title, description, cultural narrative, search tags, a suggested price range and social-media captions.

We formalise the problem as **conditional structured generation**, describe a staged pipeline (perception → reasoning → generation → validation), and give the system's architecture through context diagrams, multi-level data flow diagrams (DFD L0–L2), workflow, sequence and state models. We also propose an evaluation framework that combines automatic metrics, schema conformance, latency/cost measurements and human evaluation by artisans and buyers.

**Keywords:** Generative AI, Multimodal LLMs, Vision-Language Models, Prompt Engineering, Structured Output, Digital Inclusion, Handicrafts, ICT4D

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Background & Related Work](#2-background--related-work)
3. [Problem Formulation](#3-problem-formulation)
4. [Theoretical Foundations](#4-theoretical-foundations)
5. [System Design & Architecture](#5-system-design--architecture)
6. [Data Flow Analysis](#6-data-flow-analysis)
7. [Workflow & Process Models](#7-workflow--process-models)
8. [AI Pipeline & Algorithms](#8-ai-pipeline--algorithms)
9. [Data Model](#9-data-model)
10. [Implementation](#10-implementation)
11. [Evaluation Methodology](#11-evaluation-methodology)
12. [Discussion](#12-discussion)
13. [Ethical Considerations](#13-ethical-considerations)
14. [Limitations & Future Work](#14-limitations--future-work)
15. [Conclusion](#15-conclusion)
16. [Setup & Reproducibility](#16-setup--reproducibility)
17. [References](#17-references)

---

## 1. Introduction

### 1.1 Motivation

Handicrafts such as handloom textiles, pottery, metalwork, woodcraft and folk painting carry centuries of cultural knowledge and support millions of livelihoods. E-commerce has opened direct-to-consumer channels, but the benefits go mostly to sellers who can already produce *digital representations* of their products: good images, persuasive descriptions, keyword-optimised titles and competitive prices.

This creates an **information asymmetry**. The artisan holds deep tacit knowledge about the product (material, technique, time invested, heritage) but cannot easily encode it in the explicit, standardised, language-specific form that digital markets reward.

### 1.2 Research Questions

| ID | Question |
|---|---|
| **RQ1** | Can a multimodal LLM reliably extract product attributes (craft type, material, motif, colour) from a single photograph of a handmade product? |
| **RQ2** | Can structured prompting produce listings that are factually grounded, culturally appropriate and schema-valid across several Indian languages? |
| **RQ3** | Does an interface designed for low digital literacy (voice-first, minimal steps) reduce the effort and time needed to create a listing? |
| **RQ4** | How do artisans and buyers perceive the quality and authenticity of AI-generated listings compared with manually written ones? |

### 1.3 Contributions

1. A **formal model** of artisan listing creation as conditional structured generation over multimodal input.
2. A **staged AI pipeline** that separates perception, reasoning, generation and validation, improving reliability and debuggability.
3. A **complete system architecture**, documented through context, data flow (L0–L2), workflow, sequence, state and deployment models.
4. A **multi-dimensional evaluation framework** for generative listing systems in low-resource, multilingual settings.

---

## 2. Background & Related Work

### 2.1 Transformer Language Models
The Transformer architecture [1] replaced recurrence with self-attention, so models could be trained on very large corpora. Scaling these models produced **in-context learning** [2]: the ability to perform a task from instructions and examples alone, without retraining. Shilp AI depends on this property, because task behaviour is specified through prompts rather than fine-tuning.

### 2.2 Vision-Language Models
Contrastive pre-training on image-text pairs (e.g. CLIP [3]) aligned visual and textual representations in a shared embedding space. Later multimodal LLMs connect a vision encoder to a language decoder, so a single model can *describe* and *reason about* images. That is the basis of Shilp AI's perception stage.

### 2.3 Prompt Engineering & Reasoning
Chain-of-thought prompting [4] showed that asking models to reason step by step improves performance on multi-step problems. Structured or JSON-mode output turns free-form generation into machine-readable data that downstream software can validate and store.

### 2.4 Retrieval-Augmented Generation
Retrieval-augmented generation (RAG) [5] conditions generation on retrieved documents, which reduces hallucination and grounds output in verified knowledge. Shilp AI's roadmap proposes RAG over a curated craft-heritage knowledge base (Section 14).

### 2.5 ICT for Development & Technology Adoption
The Technology Acceptance Model (TAM) [6] holds that adoption depends on **perceived usefulness** and **perceived ease of use**. For artisans with limited digital literacy, ease of use dominates. This motivates Shilp AI's voice input, native-language output and minimal-step interaction design.

### 2.6 Research Gap
General-purpose AI writing tools assume a literate, English-speaking user who already knows what to write. Existing marketplace tools assume the seller can photograph, describe and price products independently. **No widely adopted system brings image understanding, multilingual generation, cultural storytelling and pricing guidance together in one flow designed for artisans.** Shilp AI targets this gap.

---

## 3. Problem Formulation

### 3.1 Formal Definition

Let an artisan's input be a tuple:

$$
x = (I,\; T,\; \ell,\; c)
$$

where
- $I$ = product image(s)
- $T$ = informal artisan notes (typed, or transcribed from speech $A$ via $T = \text{STT}(A)$)
- $\ell$ = target output language
- $c$ = optional context (craft type, region, cost inputs)

The goal is to produce a structured listing:

$$
y = \{\text{title},\ \text{description},\ \text{story},\ \text{tags},\ \text{price},\ \text{captions}\}
$$

such that $y$ is:

1. **Schema-valid**: $y \in \mathcal{S}$, where $\mathcal{S}$ is the set of all outputs matching the JSON schema
2. **Grounded**: every factual claim in $y$ is supported by $I$, $T$ or $c$
3. **Fluent and persuasive** in language $\ell$
4. **Culturally faithful**: no misattribution of craft, region or technique

### 3.2 Optimisation View

The system seeks

$$
y^* = \arg\max_{y \in \mathcal{S}} \; P_\theta(y \mid x, \pi)
$$

where $P_\theta$ is the LLM with parameters $\theta$ (fixed, not fine-tuned) and $\pi$ is the **prompt policy**: system instructions, schema and constraints. Because $\theta$ is fixed, all task adaptation happens through $\pi$ and through post-hoc validation that restricts output to $\mathcal{S}$.

### 3.3 Design Constraints

| Constraint | Implication |
|---|---|
| Low digital literacy | ≤ 4 user actions per listing; voice input; icon-led UI |
| Low-end devices / bandwidth | Client-side image compression; serverless backend |
| Multilingual | Language as an explicit model condition $\ell$ |
| Cost sensitivity | Single multimodal call where possible; rate limiting |
| Trust | Editable output; artisan has final control |

---

## 4. Theoretical Foundations

### 4.1 Autoregressive Generation

An LLM generates text token by token, factorising the probability of output $y = (y_1, \dots, y_n)$ as:

$$
P_\theta(y \mid x) = \prod_{t=1}^{n} P_\theta(y_t \mid y_{<t},\, x)
$$

Each token is conditioned on the input $x$ (image + notes + prompt) and on all previously generated tokens. **Practical consequence:** the order of fields in the output schema matters. Asking for attributes *before* the description lets the description condition on the model's own attribute analysis, a lightweight form of chain-of-thought.

### 4.2 Self-Attention

At the core of each Transformer layer [1]:

$$
\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V
$$

In a multimodal model, image patches are encoded as tokens that sit alongside text tokens, so attention can link a phrase in the artisan's notes (e.g. "hand-painted") to the relevant region of the image.

### 4.3 Temperature & Decoding

Token probabilities are computed from logits $z_i$ with temperature $\tau$:

$$
P(y_t = i) = \frac{e^{z_i/\tau}}{\sum_j e^{z_j/\tau}}
$$

| Output field | Desired property | Temperature |
|---|---|---|
| Attributes, tags, price | Deterministic, factual | Low ($\tau \approx 0.2$) |
| Description, story, captions | Creative, varied | Moderate ($\tau \approx 0.7$) |

"Regenerate" works by re-sampling at moderate temperature, which gives the artisan alternative phrasings.

### 4.4 Grounding & Hallucination

LLMs can produce fluent but unsupported claims (hallucinations). Shilp AI reduces this with:

1. **Evidence conditioning:** the image and the artisan's notes are the only permitted fact sources
2. **Negative instructions:** explicit prohibition of claims about certifications, origins or materials not present in the input
3. **Separation of concerns:** perception output (attributes) is produced first and reused as the factual basis for generation
4. **Human-in-the-loop:** the artisan reviews and edits before publishing

### 4.5 Pricing Model

Pricing suggestions combine **cost-plus pricing** with a **market adjustment factor**:

$$
P_{\text{base}} = (M + L \cdot w + O)\,(1 + m)
$$

$$
P_{\text{suggested}} = P_{\text{base}} \cdot \alpha_{\text{craft}} \cdot \beta_{\text{channel}}
$$

| Symbol | Meaning |
|---|---|
| $M$ | Material cost |
| $L$ | Labour hours |
| $w$ | Fair hourly wage |
| $O$ | Overheads (tools, packaging, transport) |
| $m$ | Target profit margin |
| $\alpha_{\text{craft}}$ | Craft premium (rarity, GI-tag, intricacy), estimated by the LLM |
| $\beta_{\text{channel}}$ | Channel factor (local market vs. online vs. export) |

The output is a **range** $[P_{\min}, P_{\max}]$ rather than a single point, because the inputs are uncertain. Embedding a fair-wage term $w$ explicitly protects against the common underpricing of artisan labour.

### 4.6 Technology Acceptance

Following TAM [6]:

$$
\text{Intention to Use} = f(\text{Perceived Usefulness},\ \text{Perceived Ease of Use})
$$

Shilp AI's design choices map to these constructs:

| TAM Construct | Design Mechanism |
|---|---|
| Perceived Usefulness | Complete, ready-to-post listing; pricing guidance; social captions |
| Perceived Ease of Use | Voice input, native language, photo-first flow, one-tap generation |

---

## 5. System Design & Architecture

### 5.1 System Context Diagram

```mermaid
flowchart TB
    ART(["👩‍🎨 Artisan"])
    BUY(["🛒 Buyer"])
    ADM(["🛠️ Administrator"])

    SYS[["SHILP AI SYSTEM"]]

    LLM[("🤖 LLM / Vision API")]
    STT[("🎙️ Speech-to-Text")]
    DB[("🗄️ Database")]
    STO[("🖼️ Object Storage")]
    SOC[("📣 Social / Marketplaces")]

    ART -- "photo, notes, voice, language" --> SYS
    SYS -- "generated listing" --> ART
    BUY -- "browse / search" --> SYS
    SYS -- "product catalog" --> BUY
    ADM -- "moderation, config" --> SYS

    SYS <--> LLM
    SYS <--> STT
    SYS <--> DB
    SYS <--> STO
    SYS -- "share links / captions" --> SOC
```

### 5.2 Layered Architecture

```mermaid
flowchart TB
    subgraph L1["① Presentation Layer"]
        P1[Landing Page]
        P2[Artisan Dashboard]
        P3[Listing Creator]
        P4[Marketplace / Catalog]
    end

    subgraph L2["② Application Layer · Serverless API"]
        A1[Auth Middleware]
        A2[Upload Service]
        A3[Transcription Service]
        A4[Generation Orchestrator]
        A5[Listing Service]
    end

    subgraph L3["③ Intelligence Layer"]
        I1[Prompt Builder]
        I2[Vision Analysis]
        I3[Text Generation]
        I4[Output Validator]
    end

    subgraph L4["④ Data Layer"]
        D1[(User Store)]
        D2[(Listing Store)]
        D3[(Image Store)]
    end

    L1 --> L2
    A4 --> I1 --> I2 --> I3 --> I4
    A2 --> D3
    A5 --> D2
    A1 --> D1
    I4 --> A4
```

| Layer | Responsibility | Design Principle |
|---|---|---|
| Presentation | Interaction, capture, display | Accessibility, minimal steps |
| Application | Routing, auth, orchestration | Stateless, serverless scaling |
| Intelligence | Perception, generation, validation | Modular, provider-agnostic |
| Data | Persistence | Separation of structured and binary data |

### 5.3 Component Interaction

```mermaid
flowchart LR
    UI[Client UI] -->|HTTPS| GW[API Routes]
    GW --> AUTH{Authenticated?}
    AUTH -- No --> ERR1[401 Unauthorized]
    AUTH -- Yes --> RL{Within rate limit?}
    RL -- No --> ERR2[429 Too Many Requests]
    RL -- Yes --> ORCH[Generation Orchestrator]
    ORCH --> PB[Prompt Builder]
    PB --> MODEL[Multimodal LLM]
    MODEL --> VAL{Schema valid?}
    VAL -- No --> RETRY[Repair / Retry ≤ 2]
    RETRY --> MODEL
    VAL -- Yes --> SAVE[(Persist Listing)]
    SAVE --> UI
```

### 5.4 Deployment Architecture

```mermaid
flowchart LR
    DEV[Developer] -->|git push| GH[GitHub]
    GH -->|CI webhook| VB[Vercel Build]
    VB --> EDGE[Vercel Edge Network / CDN]
    VB --> FN[Serverless Functions]
    EDGE -->|static assets| USER[End User]
    USER -->|API calls| FN
    FN --> AIAPI[AI Provider API]
    FN --> DBS[(Managed Database)]
    FN --> OBJ[(Object Storage)]
```

---

## 6. Data Flow Analysis

Data flow diagrams follow the Yourdon–DeMarco convention [7]: **external entities** (rectangles), **processes** (rounded), **data stores** (cylinders), and labelled **data flows** (arrows).

### 6.1 DFD Level 0 — Context Level

```mermaid
flowchart LR
    E1[Artisan] -- "product image, notes, voice, language" --> P0(("0.0<br/>Shilp AI<br/>System"))
    P0 -- "structured listing, captions, price range" --> E1
    E2[Buyer] -- "search query" --> P0
    P0 -- "product listings" --> E2
    P0 -- "prompt + image" --> E3[AI Service]
    E3 -- "generated content" --> P0
```

### 6.2 DFD Level 1 — Major Processes

```mermaid
flowchart TB
    ART[Artisan]
    BUY[Buyer]
    AI[AI Service]

    P1(("1.0<br/>Authenticate<br/>User"))
    P2(("2.0<br/>Capture<br/>Input"))
    P3(("3.0<br/>Generate<br/>Listing"))
    P4(("4.0<br/>Review &<br/>Publish"))
    P5(("5.0<br/>Browse<br/>Catalog"))

    D1[("D1 Users")]
    D2[("D2 Images")]
    D3[("D3 Listings")]

    ART -- credentials --> P1
    P1 <--> D1
    P1 -- session token --> P2

    ART -- "image, voice/text, language" --> P2
    P2 -- image file --> D2
    P2 -- "image URL, notes, language" --> P3

    P3 -- prompt --> AI
    AI -- raw output --> P3
    P3 -- draft listing --> P4

    ART -- edits / approval --> P4
    P4 -- final listing --> D3

    BUY -- query --> P5
    D3 -- listings --> P5
    D2 -- images --> P5
    P5 -- results --> BUY
```

### 6.3 DFD Level 2 — Decomposition of Process 3.0 (Generate Listing)

```mermaid
flowchart TB
    IN[/"image URL, notes, language"/]

    P31(("3.1<br/>Pre-process<br/>Input"))
    P32(("3.2<br/>Analyse<br/>Image"))
    P33(("3.3<br/>Build<br/>Prompt"))
    P34(("3.4<br/>Generate<br/>Content"))
    P35(("3.5<br/>Validate &<br/>Repair"))
    P36(("3.6<br/>Compute<br/>Price Range"))

    AI[AI Service]
    D4[("D4 Prompt Templates")]
    OUT[/"draft listing"/]

    IN --> P31
    P31 -- "normalised image + cleaned notes" --> P32
    P32 -- image --> AI
    AI -- "attributes: craft, material, motif, colours" --> P32
    P32 -- attributes --> P33
    D4 -- template --> P33
    P31 -- "notes, language" --> P33
    P33 -- composed prompt --> P34
    P34 <--> AI
    P34 -- raw JSON --> P35
    P35 -- invalid --> P34
    P35 -- "valid fields" --> P36
    P32 -- attributes --> P36
    P36 -- price range --> OUT
    P35 -- "title, description, story, tags, captions" --> OUT
```

### 6.4 Data Dictionary

| Data Flow | Composition | Type |
|---|---|---|
| `product_image` | JPEG/PNG/WebP, compressed client-side to ≤ ~1 MB | Binary |
| `artisan_notes` | Free text in any language | String |
| `voice_input` | Audio blob → transcribed to `artisan_notes` | Binary → String |
| `language` | ISO code (e.g. `en`, `hi`, `mr`) | Enum |
| `attributes` | `{ craft, materials[], motifs[], colours[], technique }` | JSON |
| `draft_listing` | `{ title, description, story, tags[], priceRange, captions }` | JSON |
| `final_listing` | `draft_listing` + edits + `userId`, `createdAt`, `status` | JSON |

---

## 7. Workflow & Process Models

### 7.1 End-to-End User Workflow (Swimlane)

```mermaid
flowchart LR
    subgraph ARTISAN["👩‍🎨 Artisan"]
        A1([Start]) --> A2[Open app & log in]
        A2 --> A3[Tap 'New Listing']
        A3 --> A4[Take / upload photo]
        A4 --> A5[Speak or type details]
        A5 --> A6[Select language]
        A6 --> A7[Tap Generate]
        A10[Review draft] --> A11{Satisfied?}
        A11 -- No --> A12[Edit or Regenerate]
        A11 -- Yes --> A13[Publish / Share]
        A13 --> A14([End])
    end

    subgraph SYSTEM["⚙️ Shilp AI"]
        S1[Compress & upload image]
        S2[Transcribe voice]
        S3[Run AI pipeline]
        S4[Validate output]
        S5[Save listing]
    end

    subgraph AISVC["🤖 AI Service"]
        M1[Vision analysis]
        M2[Text generation]
    end

    A4 --> S1
    A5 --> S2
    A7 --> S3
    S3 --> M1 --> M2 --> S4
    S4 --> A10
    A12 --> S3
    A13 --> S5
```

### 7.2 Sequence Diagram — Listing Generation

```mermaid
sequenceDiagram
    autonumber
    actor U as Artisan
    participant FE as Frontend
    participant API as API Layer
    participant ST as Storage
    participant STT as Speech-to-Text
    participant LLM as Multimodal LLM
    participant DB as Database

    U->>FE: Capture photo
    FE->>FE: Compress image
    FE->>API: POST /upload
    API->>ST: Store image
    ST-->>API: imageUrl
    API-->>FE: imageUrl

    U->>FE: Record voice note
    FE->>API: POST /transcribe
    API->>STT: Audio
    STT-->>API: Text
    API-->>FE: Transcribed notes

    U->>FE: Tap Generate
    FE->>API: POST /generate {imageUrl, notes, lang}
    API->>LLM: Stage 1 · Analyse image
    LLM-->>API: Attributes JSON
    API->>LLM: Stage 2 · Generate listing (attributes + notes + lang)
    LLM-->>API: Listing JSON
    API->>API: Validate schema

    alt Invalid output
        API->>LLM: Repair prompt
        LLM-->>API: Corrected JSON
    end

    API-->>FE: Draft listing
    FE-->>U: Display editable draft
    U->>FE: Approve
    FE->>API: POST /listings
    API->>DB: Insert
    DB-->>API: OK
    API-->>FE: Published
```

### 7.3 State Diagram — Listing Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Empty
    Empty --> InputCaptured: photo + notes added
    InputCaptured --> Generating: Generate tapped
    Generating --> Draft: valid output
    Generating --> Failed: error / timeout
    Failed --> Generating: retry
    Draft --> Generating: regenerate
    Draft --> Edited: manual edit
    Edited --> Draft: save edits
    Draft --> Published: approve
    Edited --> Published: approve
    Published --> Archived: artisan archives
    Published --> Edited: update listing
    Archived --> [*]
```

### 7.4 Error-Handling Flow

```mermaid
flowchart TD
    S([Request received]) --> V1{Input valid?}
    V1 -- No --> E1[Return 400 + friendly message]
    V1 -- Yes --> C[Call AI service]
    C --> T{Response within timeout?}
    T -- No --> R1{Retries < 2?}
    R1 -- Yes --> BO[Exponential backoff] --> C
    R1 -- No --> E2[Return 503 · ask user to retry]
    T -- Yes --> P{Parseable JSON?}
    P -- No --> REP[Send repair prompt] --> C
    P -- Yes --> SC{Matches schema?}
    SC -- No --> REP
    SC -- Yes --> OK([Return listing])
```

---

## 8. AI Pipeline & Algorithms

### 8.1 Pipeline Overview

```mermaid
flowchart LR
    subgraph S1["Stage 1 · Perception"]
        IMG[Image] --> VIS[Vision model]
        VIS --> ATTR[Attributes]
    end
    subgraph S2["Stage 2 · Reasoning"]
        ATTR --> CTX[Context fusion]
        NOTES[Artisan notes] --> CTX
        LANG[Language] --> CTX
    end
    subgraph S3["Stage 3 · Generation"]
        CTX --> GEN[LLM generation]
        GEN --> RAW[Raw JSON]
    end
    subgraph S4["Stage 4 · Validation"]
        RAW --> SCH{Schema check}
        SCH -- fail --> GEN
        SCH -- pass --> OUT[Final listing]
    end
```

**Why staged rather than a single prompt?**

| Property | Single prompt | Staged pipeline |
|---|---|---|
| Debuggability | Low: one opaque output | High: each stage inspectable |
| Grounding | Generation and perception entangled | Attributes fixed before writing |
| Reuse | — | Attributes reused for tags, price, search |
| Cost / latency | Lower | Slightly higher (mitigated by caching) |

### 8.2 Algorithm 1 — Listing Generation

```text
Algorithm 1: GenerateListing
──────────────────────────────────────────────────────────────
Input : image I, notes T, language ℓ, context c
Output: listing y ∈ S  (schema-valid)

1:  I' ← Compress(I)
2:  T' ← Normalise(T)                         ▹ trim, remove noise
3:  A  ← VisionLLM(I', PROMPT_ATTRIBUTES)     ▹ Stage 1: perception
4:  π  ← BuildPrompt(A, T', ℓ, c, SCHEMA)     ▹ Stage 2: fusion
5:  for k ← 0 to MAX_RETRIES do
6:      r ← LLM(π, temperature = τ)           ▹ Stage 3: generation
7:      if Parse(r) succeeds and Validate(r, SCHEMA) then
8:          y ← r
9:          y.priceRange ← EstimatePrice(A, c)  ▹ Eq. 4.5
10:         return y
11:     else
12:         π ← RepairPrompt(π, r, errors)    ▹ Stage 4: repair
13: end for
14: raise GenerationError
```

### 8.3 Algorithm 2 — Price Estimation

```text
Algorithm 2: EstimatePrice
──────────────────────────────────────────────────────────────
Input : attributes A, context c = {M, L, O, channel}
Output: price range [Pmin, Pmax]

1:  w      ← FAIR_WAGE(region)
2:  m      ← DEFAULT_MARGIN                   ▹ e.g. 0.30
3:  Pbase  ← (c.M + c.L · w + c.O) · (1 + m)
4:  α      ← CraftPremium(A)                  ▹ LLM-estimated, bounded [1.0, 2.0]
5:  β      ← ChannelFactor(c.channel)
6:  P      ← Pbase · α · β
7:  return [0.85 · P, 1.15 · P]               ▹ ±15% uncertainty band
```

> If cost inputs are missing, the system falls back to an LLM-estimated market range and clearly labels it as an estimate.

### 8.4 Prompt Architecture

```mermaid
flowchart TB
    SYS["System Prompt<br/>role + rules + safety"] --> FINAL
    SCHEMA["Output Schema<br/>strict JSON definition"] --> FINAL
    ATTR["Extracted Attributes<br/>from Stage 1"] --> FINAL
    NOTES["Artisan Notes<br/>user evidence"] --> FINAL
    LANGI["Language & Tone<br/>instructions"] --> FINAL
    FINAL[["Composed Prompt π"]] --> LLM[LLM]
```

**System prompt (excerpt):**

```text
You are an expert copywriter and cultural curator for Indian handmade crafts.
Use ONLY the attributes and artisan notes provided as factual evidence.
Do NOT invent certifications, origins, awards or materials.
Write warmly and authentically, in {language}.
Return ONLY valid JSON matching the schema. No extra text.
```

**Output schema:**

```json
{
  "title": "string (≤ 80 chars)",
  "description": "string (80–120 words)",
  "story": "string (cultural / heritage context)",
  "tags": ["string (5–10 items)"],
  "priceRange": { "min": "number", "max": "number", "currency": "INR" },
  "captions": { "instagram": "string", "whatsapp": "string" }
}
```

---

## 9. Data Model

```mermaid
erDiagram
    USER ||--o{ LISTING : creates
    LISTING ||--|{ IMAGE : contains
    LISTING ||--o| GENERATION_LOG : "produced by"

    USER {
        string id PK
        string name
        string phone_or_email
        string craft_type
        string region
        string preferred_language
        datetime created_at
    }
    LISTING {
        string id PK
        string user_id FK
        string title
        text description
        text story
        string[] tags
        int price_min
        int price_max
        string language
        enum status "draft|published|archived"
        datetime created_at
        datetime updated_at
    }
    IMAGE {
        string id PK
        string listing_id FK
        string url
        int width
        int height
    }
    GENERATION_LOG {
        string id PK
        string listing_id FK
        string model
        int latency_ms
        int input_tokens
        int output_tokens
        int retries
        boolean schema_valid
    }
```

`GENERATION_LOG` supports the evaluation framework in Section 11 by recording latency, token cost, retries and validity for each generation.

---

## 10. Implementation

### 10.1 Technology Stack

| Layer | Technology | Rationale |
|---|---|---|
| Frontend | Next.js (App Router), React, TypeScript | SSR/SSG performance, type safety |
| Styling | Tailwind CSS | Fast, consistent, responsive UI |
| Backend | Next.js API routes (serverless) | No server management; auto-scaling |
| AI model | `<Gemini / GPT / Claude — to confirm>` | Native multimodal input, JSON output |
| Speech | `<Web Speech API / Whisper — to confirm>` | Voice-first accessibility |
| Database | `<Firestore / Supabase / MongoDB — to confirm>` | Managed, scalable |
| Storage | `<Firebase Storage / Cloudinary — to confirm>` | CDN-backed image delivery |
| Validation | `zod` | Runtime schema enforcement |
| Hosting | Vercel | CI/CD, edge CDN, preview deployments |

### 10.2 Project Structure

```
shilp-ai/
├── app/
│   ├── page.tsx                  # Landing
│   ├── dashboard/                # Artisan workspace
│   ├── create/                   # Listing creation flow
│   ├── marketplace/              # Public catalog
│   └── api/
│       ├── upload/route.ts       # Process 2.0
│       ├── transcribe/route.ts   # Process 2.0 (voice)
│       ├── generate/route.ts     # Process 3.0
│       └── listings/route.ts     # Processes 4.0, 5.0
├── lib/
│   ├── ai/
│   │   ├── vision.ts             # Stage 1
│   │   ├── prompts.ts            # Stage 2
│   │   ├── generate.ts           # Stage 3
│   │   └── validate.ts           # Stage 4
│   ├── pricing.ts                # Algorithm 2
│   └── db.ts
├── components/
└── README.md
```

### 10.3 Schema Validation (Stage 4)

```ts
import { z } from "zod";

export const ListingSchema = z.object({
  title: z.string().max(80),
  description: z.string().min(50),
  story: z.string(),
  tags: z.array(z.string()).min(5).max(10),
  priceRange: z.object({
    min: z.number().positive(),
    max: z.number().positive(),
    currency: z.literal("INR"),
  }).refine(p => p.max >= p.min, "max must be ≥ min"),
  captions: z.object({
    instagram: z.string(),
    whatsapp: z.string(),
  }),
});

export type Listing = z.infer<typeof ListingSchema>;
```

### 10.4 API Reference

| Method | Endpoint | Input | Output | DFD Process |
|---|---|---|---|---|
| POST | `/api/upload` | image (multipart) | `{ imageUrl }` | 2.0 |
| POST | `/api/transcribe` | audio blob | `{ text }` | 2.0 |
| POST | `/api/generate` | `{ imageUrl, notes, language, context? }` | `Listing` | 3.0 |
| POST | `/api/listings` | `Listing` | `{ id }` | 4.0 |
| GET | `/api/listings` | query params | `Listing[]` | 5.0 |

---

## 11. Evaluation Methodology

### 11.1 Evaluation Framework

```mermaid
flowchart TB
    EVAL[["Evaluation"]] --> Q1[Perception Accuracy · RQ1]
    EVAL --> Q2[Generation Quality · RQ2]
    EVAL --> Q3[Usability & Efficiency · RQ3]
    EVAL --> Q4[Human Perception · RQ4]
    EVAL --> Q5[System Performance]

    Q1 --> M1[Attribute precision / recall vs. expert labels]
    Q2 --> M2[Schema validity · grounding rate · fluency]
    Q3 --> M3[Time-to-listing · steps · SUS score]
    Q4 --> M4[Blind A/B preference · Likert ratings]
    Q5 --> M5[p50 / p95 latency · cost per listing · retry rate]
```

### 11.2 Metrics

| Dimension | Metric | Definition |
|---|---|---|
| Perception | Attribute F1 | $F_1 = \frac{2PR}{P+R}$ over predicted vs. expert-labelled attributes |
| Validity | Schema conformance | % outputs passing `ListingSchema` on first attempt |
| Grounding | Hallucination rate | % listings containing ≥ 1 claim unsupported by input |
| Quality | Human rating | Mean 1–5 Likert score for fluency, persuasiveness, authenticity |
| Preference | Win rate | % of blind comparisons where AI listing preferred over manual |
| Usability | SUS | System Usability Scale (0–100) |
| Efficiency | Time-to-listing | Seconds from "New Listing" to "Publish" |
| Performance | Latency | p50 / p95 end-to-end generation time |
| Cost | ₹ / listing | Token cost per successful listing |

### 11.3 Experimental Protocol

1. **Dataset:** $N$ product photos across $K$ craft categories, labelled by domain experts.
2. **Perception test:** compare Stage 1 attributes with expert labels.
3. **Generation test:** generate listings in each supported language; two annotators rate grounding and quality; report inter-annotator agreement (Cohen's κ).
4. **User study:** artisans create listings manually and with Shilp AI (within-subjects, counterbalanced); measure time and SUS.
5. **Buyer study:** buyers rate randomised AI vs. manual listings without being told which is which.

### 11.4 Results

> Fill in after running the experiments. Do not report numbers that have not been measured.

| Metric | Value |
|---|---|
| Attribute F1 | — |
| First-pass schema validity | — |
| Hallucination rate | — |
| Mean quality rating (1–5) | — |
| Time-to-listing: manual vs. Shilp AI | — vs. — |
| SUS score | — |
| p50 / p95 latency | — / — |
| Cost per listing | — |

---

## 12. Discussion

- **Staged generation as an engineering trade-off.** Separating perception from generation costs a little extra latency but makes errors traceable: a wrong description can be traced to a wrong attribute or to a generation fault.
- **Language as a first-class condition.** Generating directly in the target language, rather than translating from English, tends to produce more natural phrasing and keeps culturally specific terms that translation might flatten.
- **The human remains the authority.** Shilp AI is a *drafting assistant*, not an autonomous publisher. Keeping the artisan in the loop maintains authenticity and trust and catches residual hallucinations.
- **Fair pricing as an embedded value.** Putting a fair-wage term into the pricing model turns an ethical goal into a computable default.

---

## 13. Ethical Considerations

| Concern | Mitigation |
|---|---|
| **Cultural misrepresentation** | Grounding rules; artisan review; roadmap for an expert-curated craft knowledge base |
| **Authenticity / disclosure** | Option to label listings as AI-assisted |
| **Data privacy** | Minimal personal data; images used only for listing generation; no training on user data without consent |
| **Over-reliance & deskilling** | Editable outputs encourage the artisan's own voice |
| **Bias** | Evaluate across craft categories, regions and languages to detect uneven quality |
| **Economic harm from mispricing** | Price shown as a labelled range, never auto-applied |

---

## 14. Limitations & Future Work

**Limitations**
- Single-image perception may miss scale, texture or back-side details.
- LLM knowledge of niche regional crafts may be incomplete or wrong.
- Output quality in low-resource languages may lag behind English and Hindi.
- Depends on third-party AI APIs (cost, availability, policy changes).

**Future work**

```mermaid
timeline
    title Research & Development Roadmap
    Phase 1 : Multi-image input : Background removal & photo enhancement
    Phase 2 : RAG over curated craft-heritage knowledge base : GI-tag verification
    Phase 3 : Offline-capable PWA : Low-bandwidth mode
    Phase 4 : Direct marketplace publishing : UPI payments
    Phase 5 : Fine-tuned small model for on-device inference
```

---

## 15. Conclusion

Shilp AI shows that modern multimodal LLMs, combined with structured prompting, schema validation and an interface designed for low digital literacy, can turn an artisan's photograph and informal description into a complete, multilingual, market-ready listing. By framing the task as grounded, conditional structured generation and documenting the system through formal architectural and data flow models, this work offers both a deployable tool and a reproducible blueprint for AI systems aimed at digital inclusion in the creative economy.

---

## 16. Setup & Reproducibility

### Prerequisites
- Node.js 18+
- An API key for the chosen AI provider

### Installation

```bash
git clone https://github.com/<username>/shilp-ai.git
cd shilp-ai
npm install
cp .env.example .env.local
npm run dev
```

### Environment Variables

```env
AI_API_KEY=                 # AI provider key (server-side only)
DATABASE_URL=               # or provider-specific keys
STORAGE_BUCKET=
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### Deployment
Push to GitHub → import into Vercel → add environment variables → deploy. Every push to `main` triggers a production build, and every pull request gets a preview URL.

---

## 17. References

[1] A. Vaswani et al., "Attention Is All You Need," *Advances in Neural Information Processing Systems (NeurIPS)*, 2017.

[2] T. Brown et al., "Language Models are Few-Shot Learners," *NeurIPS*, 2020.

[3] A. Radford et al., "Learning Transferable Visual Models From Natural Language Supervision," *International Conference on Machine Learning (ICML)*, 2021.

[4] J. Wei et al., "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models," *NeurIPS*, 2022.

[5] P. Lewis et al., "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks," *NeurIPS*, 2020.

[6] F. D. Davis, "Perceived Usefulness, Perceived Ease of Use, and User Acceptance of Information Technology," *MIS Quarterly*, 13(3), 1989.

[7] T. DeMarco, *Structured Analysis and System Specification*, Yourdon Press, 1979.

[8] J. Brooke, "SUS: A 'Quick and Dirty' Usability Scale," in *Usability Evaluation in Industry*, Taylor & Francis, 1996.

---

<div align="center">

**Shilp AI** · Made with ❤️ for India's artisans

© 2026 <Author Name> · MIT License

</div>
