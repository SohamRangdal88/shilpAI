<div align="center">

# 🪔 Shilp AI

**AI-powered toolkit that helps artisans showcase, describe, price and sell their handmade crafts.**

[![Live Demo](https://img.shields.io/badge/Live-shilp--ai.vercel.app-black?logo=vercel)](https://shilp-ai.vercel.app/)
![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)
![Tailwind](https://img.shields.io/badge/TailwindCSS-3-38B2AC?logo=tailwindcss)
![License](https://img.shields.io/badge/license-MIT-green)

[Live Demo](https://shilp-ai.vercel.app/) · [Report Bug](../../issues) · [Request Feature](../../issues)

</div>

---

## 📑 Table of Contents
1. [About](#-about)
2. [Features](#-features)
3. [Tech Stack](#-tech-stack)
4. [System Architecture](#-system-architecture)
5. [User Flow](#-user-flow)
6. [AI Integration](#-ai-integration)
7. [Data Model](#-data-model)
8. [Project Structure](#-project-structure)
9. [API Reference](#-api-reference)
10. [Getting Started](#-getting-started)
11. [Environment Variables](#-environment-variables)
12. [Deployment](#-deployment)
13. [Roadmap](#-roadmap)
14. [Contributing](#-contributing)
15. [License](#-license)

---

## 📖 About

India has millions of skilled artisans, but many lack the time, language skills or digital know-how to market their work online. **Shilp AI** closes that gap: an artisan uploads a photo of their product and the platform uses generative AI to produce a polished listing (title, story, description, tags, price suggestion and social-media captions) in multiple Indian languages.

**Problem:** Artisans struggle with product photography, copywriting, pricing and reaching buyers.
**Solution:** One-click AI tools that turn a raw photo and a few words (typed or spoken) into a market-ready listing.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🖼️ **Image → Listing** | Upload a product photo; AI identifies the craft, materials and style |
| ✍️ **AI Storytelling** | Generates a product description and the artisan's/craft's cultural story |
| 🌐 **Multilingual** | Output in English, Hindi, Marathi and other Indian languages *(TODO: confirm list)* |
| 🎙️ **Voice Input** | Artisans can describe products by speaking instead of typing *(TODO: confirm)* |
| 💰 **Smart Pricing** | Suggests a fair price range based on material, effort and market |
| 📣 **Social Captions** | Ready-to-post captions and hashtags for Instagram / WhatsApp |
| 🛍️ **Marketplace / Catalog** | Browse and share artisan products *(TODO: confirm)* |
| 🔐 **Authentication** | Artisan accounts and saved listings *(TODO: confirm)* |
| 📱 **Responsive UI** | Works on low-end mobile phones |

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (App Router), React, TypeScript, Tailwind CSS |
| UI Components | `<shadcn/ui / Framer Motion / Lucide icons>` |
| Backend | Next.js API Routes / Server Actions (serverless on Vercel) |
| AI / LLM | `<Google Gemini / OpenAI GPT / Claude>` (text + vision) |
| Speech | `<Web Speech API / Whisper>` |
| Database | `<Firebase Firestore / Supabase / MongoDB>` |
| Auth | `<Firebase Auth / NextAuth / Clerk>` |
| Storage | `<Firebase Storage / Cloudinary / Supabase Storage>` |
| Hosting | Vercel |

---

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Client["🖥️ Client (Browser / Mobile)"]
        UI[Next.js + React UI]
        MIC[Voice Input]
        CAM[Image Upload]
    end

    subgraph Vercel["☁️ Vercel (Serverless)"]
        API[API Routes / Server Actions]
        VAL[Validation & Rate Limiting]
        PROMPT[Prompt Builder]
    end

    subgraph AI["🤖 AI Services"]
        LLM[LLM - Text Generation]
        VISION[Vision Model - Image Analysis]
        STT[Speech-to-Text]
        TRANS[Translation]
    end

    subgraph Data["🗄️ Data Layer"]
        DB[(Database)]
        STORE[(Object Storage)]
        AUTH[Auth Provider]
    end

    UI --> API
    MIC --> API
    CAM --> STORE
    API --> VAL --> PROMPT
    PROMPT --> LLM
    PROMPT --> VISION
    API --> STT
    LLM --> TRANS
    API <--> DB
    API <--> STORE
    UI <--> AUTH
```

**How it fits together**
1. The **client** handles UI, image capture and voice recording.
2. **Serverless API routes** on Vercel keep API keys secret, validate input and build prompts.
3. **AI services** analyse images, convert speech to text and generate content.
4. Results are saved in the **database**; images live in **object storage**.

---

## 🔄 User Flow

```mermaid
flowchart TD
    A([Artisan opens Shilp AI]) --> B{Logged in?}
    B -- No --> C[Sign up / Login]
    C --> D
    B -- Yes --> D[Dashboard]
    D --> E[Create New Listing]
    E --> F[Upload Product Photo]
    F --> G[Add details: text or voice]
    G --> H[Choose output language]
    H --> I[⚡ Generate with AI]
    I --> J[AI returns title, description,<br/>story, tags, price, captions]
    J --> K{Happy with result?}
    K -- No --> L[Edit / Regenerate]
    L --> I
    K -- Yes --> M[Save listing]
    M --> N[Share to marketplace /<br/>Instagram / WhatsApp]
    N --> O([Done ✅])
```

---

## 🤖 AI Integration

### Generation pipeline

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant FE as Frontend
    participant API as /api/generate
    participant V as Vision Model
    participant L as LLM
    participant DB as Database

    U->>FE: Upload image + notes / voice
    FE->>API: POST {imageUrl, notes, language}
    API->>V: Analyse image (craft, material, colours)
    V-->>API: Structured image attributes
    API->>L: Prompt = attributes + notes + language
    L-->>API: JSON {title, description, story, tags, price, captions}
    API->>API: Validate & sanitise JSON
    API->>DB: Save listing
    API-->>FE: Return generated listing
    FE-->>U: Show editable result
```

### Prompt design
The system prompt sets the model up as an e-commerce copywriter specialising in Indian handicrafts and asks for **strict JSON output**:

```ts
const systemPrompt = `
You are an expert copywriter for Indian handmade crafts.
Given product attributes and artisan notes, return ONLY valid JSON:
{
  "title": string,
  "description": string,      // 80-120 words, buyer-focused
  "story": string,            // cultural/heritage context of the craft
  "tags": string[],           // 5-10 SEO keywords
  "priceRange": { "min": number, "max": number, "currency": "INR" },
  "captions": { "instagram": string, "whatsapp": string }
}
Write in: ${language}. Be authentic; do not invent false claims.
`;
```

### Example API call (server-side)

```ts
// app/api/generate/route.ts
import { NextResponse } from "next/server";

export async function POST(req: Request) {
  const { imageUrl, notes, language } = await req.json();

  if (!imageUrl) {
    return NextResponse.json({ error: "imageUrl is required" }, { status: 400 });
  }

  const result = await generateListing({ imageUrl, notes, language }); // wraps the AI SDK
  return NextResponse.json(result);
}
```

### AI safeguards
- 🔑 API keys stay **server-side only** (never exposed to the browser)
- 🧾 Output is parsed and validated as JSON (e.g. with `zod`) before saving
- ⏱️ Rate limiting per user to control cost
- 🔁 Retry with backoff on model errors / timeouts
- 🛡️ Prompts tell the model not to make unverifiable claims about materials or origin

---

## 🗃 Data Model

```mermaid
erDiagram
    USER ||--o{ LISTING : creates
    LISTING ||--o{ IMAGE : has

    USER {
        string id PK
        string name
        string email
        string craftType
        string location
        string preferredLanguage
        datetime createdAt
    }
    LISTING {
        string id PK
        string userId FK
        string title
        text description
        text story
        string[] tags
        int priceMin
        int priceMax
        string language
        datetime createdAt
    }
    IMAGE {
        string id PK
        string listingId FK
        string url
    }
```

---

## 📁 Project Structure

```
shilp-ai/
├── app/
│   ├── page.tsx               # Landing page
│   ├── layout.tsx             # Root layout
│   ├── dashboard/             # Artisan dashboard
│   ├── create/                # New listing flow
│   ├── marketplace/           # Public product catalog
│   └── api/
│       ├── generate/route.ts  # AI listing generation
│       ├── transcribe/route.ts# Speech-to-text
│       └── upload/route.ts    # Image upload
├── components/                # Reusable UI components
├── lib/
│   ├── ai.ts                  # AI client + prompt builders
│   ├── db.ts                  # Database client
│   └── validators.ts          # zod schemas
├── public/                    # Static assets
├── .env.example
├── package.json
└── README.md
```

---

## 📡 API Reference

| Method | Endpoint | Body | Description |
|---|---|---|---|
| `POST` | `/api/upload` | `multipart/form-data` (image) | Uploads image, returns `imageUrl` |
| `POST` | `/api/transcribe` | audio blob | Returns transcribed text |
| `POST` | `/api/generate` | `{ imageUrl, notes, language }` | Returns AI-generated listing JSON |
| `GET` | `/api/listings` | — | Lists the current user's listings |

**Sample response — `/api/generate`**
```json
{
  "title": "Handwoven Paithani Silk Dupatta",
  "description": "A vibrant handwoven dupatta featuring traditional peacock motifs...",
  "story": "Paithani weaving traces its roots to Paithan, Maharashtra...",
  "tags": ["paithani", "handloom", "silk", "maharashtra", "ethnic wear"],
  "priceRange": { "min": 4500, "max": 6500, "currency": "INR" },
  "captions": {
    "instagram": "Woven by hand, worn with pride 🦚 #Paithani #Handloom",
    "whatsapp": "New handwoven Paithani dupatta available! DM to order."
  }
}
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm / pnpm / yarn
- An API key for your AI provider

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/<your-username>/shilp-ai.git
cd shilp-ai

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env.local
# then fill in the values

# 4. Run the dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Production build |
| `npm run start` | Run production build |
| `npm run lint` | Lint the code |

---

## 🔐 Environment Variables

```env
# AI
AI_API_KEY=your_ai_provider_key        # e.g. GEMINI_API_KEY / OPENAI_API_KEY

# Database & Auth (example: Firebase)
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

> ⚠️ Never commit `.env.local`. Only variables prefixed with `NEXT_PUBLIC_` are exposed to the browser.

---

## ☁️ Deployment

The app is deployed on **Vercel**:

```mermaid
flowchart LR
    DEV[Developer] -->|git push| GH[GitHub repo]
    GH -->|webhook| VC[Vercel build]
    VC -->|preview| PR[Preview URL per PR]
    VC -->|main branch| PROD[shilp-ai.vercel.app]
```

1. Push the repo to GitHub
2. Import the project at [vercel.com/new](https://vercel.com/new)
3. Add the environment variables in **Project → Settings → Environment Variables**
4. Deploy. Every push to `main` redeploys automatically.

---

## 🗺 Roadmap

- [x] AI listing generation from photo
- [x] Multilingual output
- [ ] AI background removal / photo enhancement
- [ ] Direct publishing to Instagram, Amazon Karigar, Etsy
- [ ] UPI payments for direct sales
- [ ] Offline-friendly PWA for low-connectivity areas
- [ ] Analytics dashboard for artisans

---

## 🤝 Contributing

1. Fork the repo
2. Create a branch: `git checkout -b feature/amazing-feature`
3. Commit: `git commit -m "Add amazing feature"`
4. Push: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.

---

<div align="center">

Made with ❤️ for India's artisans

**[Your Name](https://github.com/<your-username>)**

</div>
