<div align="center">

  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:2563eb&height=190&section=header&text=CareerPilot%20AI&fontSize=46&fontAlignY=38&desc=AI%20Career%20Suite%20%7C%20ATS%20CV%20Builder%20%7C%20Portfolio%20Generator%20%7C%20Mock%20Interviews&descAlignY=62&descSize=16&fontColor=ffffff" width="100%" alt="CareerPilot AI Header" />

  <p align="center">
    <b>A full-stack AI career acceleration suite empowering developers to craft ATS-ready resumes, generate custom portfolios, audit existing profiles, and practice technical interviews.</b>
  </p>

  <p align="center">
    <img src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
    <img src="https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5" />
    <img src="https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
    <img src="https://img.shields.io/badge/OpenAI-GPT-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-22c55e?style=flat-square" alt="MIT License" /></a>
  </p>

</div>

---

## Core Platform Modules

| Capability | Scope | Output |
| :--- | :--- | :--- |
| **AI Portfolio Generator** | Multi-step workflow capturing technical background, skills, and project highlights with live previews. | Exportable responsive portfolio markup and saved MongoDB records. |
| **ATS-Optimized CV Builder** | Live structured CV editor with ATS keyword guidance and action-verb scoring heuristics. | Print-ready, ATS-friendly resume layouts. |
| **AI Technical Interviewer** | Adaptive interview practice tailored to target role, tech stack, and difficulty level. | Structured interview feedback and evaluation summary. |
| **Profile & Resume Auditor** | Evaluates uploaded PDFs (`pdf-parse`) or pasted profile details for readability and role alignment. | Actionable ATS feedback and inline rewrite suggestions. |
| **Dashboard & Auth** | NextAuth.js authentication supporting Credentials and optional Google OAuth, backed by MongoDB. | Persistent personal workspace tracking generated CVs, portfolios, and sessions. |

---

## Intelligence Pipeline Architecture

```mermaid
flowchart TD
    subgraph Input["User Input & Profile Layer"]
        A["Developer Skills & Experience"]
        B["Target Role & Seniority"]
        C["Uploaded Resume PDF (pdf-parse)"]
    end

    subgraph CoreEngine["Next.js App Router & AI Layer"]
        D["Prompt Builder & Context Aggregator"]
        E["OpenAI Client Gateway\n(with Built-In Mock Fallback)"]
        F["Mongoose Persistence\n(User, CV, Portfolio, Interview)"]
    end

    subgraph Deliverables["Generated Career Deliverables"]
        G["Custom Portfolio Website"]
        H["ATS-Structured Resume"]
        I["Mock Interview & Profile Audit Report"]
    end

    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
    F --> I
```

<details>
<summary><b>Project Structure</b></summary>

```text
Careerpilot-AI/
â”œâ”€â”€ app/
â”‚   â”œâ”€â”€ (dashboard)/
â”‚   â”‚   â”œâ”€â”€ cv-generator/          # ATS resume builder & exporter
â”‚   â”‚   â”œâ”€â”€ dashboard/             # Overview & saved assets
â”‚   â”‚   â”œâ”€â”€ interview/             # Technical interview simulator
â”‚   â”‚   â”œâ”€â”€ portfolio-generator/   # Portfolio builder & live preview
â”‚   â”‚   â””â”€â”€ profile-review/        # Resume & profile auditor
â”‚   â”œâ”€â”€ api/                       # NextAuth & AI REST route handlers
â”‚   â”œâ”€â”€ login/                     # Sign-in page
â”‚   â””â”€â”€ signup/                    # Registration page
â”œâ”€â”€ components/                    # AuthProvider, Sidebar & MobileNav
â”œâ”€â”€ lib/                           # NextAuth config, MongoDB pool & OpenAI proxy
â”œâ”€â”€ models/                        # Mongoose schemas (User, CV, Portfolio, Interview)
â”œâ”€â”€ types/                         # NextAuth & domain TypeScript declarations
â”œâ”€â”€ .env.example
â””â”€â”€ package.json
```

</details>

---

## Getting Started

### Prerequisites
- **Node.js 20+** and **npm**
- **MongoDB** (Atlas URI or local MongoDB instance)

### 1. Clone & Install
```bash
git clone https://github.com/Sh3hann/Careerpilot-AI.git
cd Careerpilot-AI
npm install
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env.local` and update the values:

```bash
cp .env.example .env.local
```

```env
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/careerpilot
OPENAI_API_KEY=your_openai_api_key_here
NEXTAUTH_SECRET=replace-with-a-32-char-random-secret
NEXTAUTH_URL=http://localhost:3000
# Optional Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
```

> **Note:** If `OPENAI_API_KEY` is omitted or left as a placeholder, `lib/openai.ts` automatically falls back to deterministic mock responses for local testing.

### 3. Run & Build
```bash
npm run dev     # Start local dev server at http://localhost:3000
npm run lint    # Run ESLint checks
npm run build   # Create production build
```

---

## License

Released under the [MIT License](LICENSE) Â© 2026 [Akil Shehan](https://github.com/Sh3hann).

<div align="center">

<a href="https://itzshehan.xyz/"><img src="https://img.shields.io/badge/Portfolio-itzshehan.xyz-f59e0b?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/akil-shehan"><img src="https://img.shields.io/badge/LinkedIn-Akil_Shehan-0077b5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/Sh3hann"><img src="https://img.shields.io/badge/GitHub-@Sh3hann-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>

</div>
