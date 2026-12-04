<div align="center">

<a href="https://tivrin.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tivrin/.github/main/profile/assets/tivrin-logo-white-2400.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tivrin/.github/main/profile/assets/tivrin-logo-2400.png" />
    <img alt="Tivrin: AI Job Search & Hiring" src="https://raw.githubusercontent.com/tivrin/.github/main/profile/assets/tivrin-logo-on-ink-2400.png" width="280" />
  </picture>
</a>

<h3>Apply to any job in 1 click. Never fill out a career portal again.</h3>

<p>
  <strong>Tivrin: AI Job Search &amp; Hiring</strong> — <strong>600,000+ open opportunities</strong> across <strong>33,000+ employers</strong> spanning Global Remote, US, UK, Europe, UAE/GCC, Singapore, and India.
</p>

<p>
  <a href="https://tivrin.com"><img src="https://img.shields.io/badge/Website-tivrin.com-111111?style=for-the-badge&logo=googlechrome&logoColor=FACC15" alt="Tivrin Website" /></a>
  <a href="https://chromewebstore.google.com/detail/ai-job-copilot-by-tivrin/lgbahmiopiikenffpkiddgokmfojeljo"><img src="https://img.shields.io/badge/Chrome_Extension-1--Click_Apply-111111?style=for-the-badge&logo=googlechrome&logoColor=FACC15" alt="Chrome Extension" /></a>
  <a href="https://apps.apple.com/in/app/id6831881624"><img src="https://img.shields.io/badge/iOS-App_Store-111111?style=for-the-badge&logo=apple&logoColor=white" alt="iOS App" /></a>
  <a href="https://play.google.com/store/apps/details?id=com.highlisted.app"><img src="https://img.shields.io/badge/Android-Google_Play-111111?style=for-the-badge&logo=googleplay&logoColor=white" alt="Android App" /></a>
  <a href="https://tivrin.com/connector"><img src="https://img.shields.io/badge/MCP_Server-v1.2.0_Live-111111?style=for-the-badge&logo=anthropic&logoColor=FACC15" alt="Tivrin MCP Server" /></a>
  <a href="https://t.me/tivrinjobs"><img src="https://img.shields.io/badge/Telegram-@tivrinjobs-111111?style=for-the-badge&logo=telegram&logoColor=38BDF8" alt="Telegram Channel" /></a>
</p>

<br />

<a href="https://tivrin.com">
  <img src="https://raw.githubusercontent.com/tivrin/.github/main/profile/assets/tivrin-og-1200x630.png" alt="Tivrin: AI Job Search & Hiring" width="760" />
</a>

</div>

---

## What We Build

Tivrin is an AI-first job search and hiring platform engineered for speed and precision:

- **1-Click Autofill Everywhere**: Autofill applications across Workday, Greenhouse, Lever, Ashby, Google Forms, and every company's careers site from a single profile with the [AI Job Copilot Extension](https://chromewebstore.google.com/detail/ai-job-copilot-by-tivrin/lgbahmiopiikenffpkiddgokmfojeljo).
- **AI Resume Fit & Tailoring**: Instant fit scoring, shortlist signals, role-specific resume tailoring, grounded cover letters, and verified skill proofs through graded job simulations and domain certifications.
- **Global Verified Job Index**: **600,000+ open opportunities** from **33,000+ employers** across Global Remote, US, UK, Europe, UAE/GCC, Singapore, and India — synced directly from official company career portals with live stated-pay benchmarks.
- **Native AI Assistant Integration (MCP)**: Live Model Context Protocol endpoints for Claude, ChatGPT, Cursor, Windsurf, VS Code Copilot, Cline, Zed, and Gemini CLI — instant read-only access at `https://tivrin.com/mcp/public` and full OAuth 2.1 personal & recruiter workflows at `https://tivrin.com/mcp`.
- **Hiring Autopilot for Employers**: AI talent search, Bot Shield applicant verification, structured scorecards, and AI-screened finalists at [tivrin.com/employers](https://tivrin.com/employers).

---

## Tivrin Open-Source Ecosystem

### AI, MCP & Developer Infrastructure

| Repository | Focus | Automation / Spec |
| :--- | :--- | :--- |
| [**`tivrin/tivrin-mcp-server`**](https://github.com/tivrin/tivrin-mcp-server) | Official Tivrin MCP Server (`io.github.Tivrin/tivrin-mcp-server`), `tivrin-mcp` CLI bridge & 8-client auto-configurator (`init`, `doctor`, `search`, `salary`), plus ready-to-run **n8n**, **Raycast**, **VS Code**, and **Slack/Discord** job-alert bot templates. | Live E2E CI + Official MCP Registry |
| [**`tivrin/global-salary-benchmarks-2026`**](https://github.com/tivrin/global-salary-benchmarks-2026) | Open **2026 Global Tech, AI & Finance Stated-Salary Benchmark Dataset** (CSV, JSON, Hugging Face Dataset Card & Kaggle Manifest, CC-BY-4.0, zero PII) computed strictly from live employer-stated pay. | Weekly auto-refresh (Mon 07:00 UTC) |
| [**`tivrin/awesome-ai-job-search`**](https://github.com/tivrin/awesome-ai-job-search) | Curated developer & job-seeker guide covering ATS resume standards, portal autofill playbooks, compensation calculators, interview prep frameworks, and AI career agents. | Curated + CI verified |

### Daily Auto-Updating Open-Source Job Boards (Markdown + JSON + CSV)

| Repository | Market & Role Focus | Daily Sync |
| :--- | :--- | :---: |
| [**`tivrin/ai-ml-engineering-jobs-2026`**](https://github.com/tivrin/ai-ml-engineering-jobs-2026) | Global **AI, ML, LLM, MLOps & Data Engineering** roles across US, UK, Remote Worldwide, UAE/GCC & India. | `05:00 UTC` |
| [**`tivrin/global-remote-jobs-2026`**](https://github.com/tivrin/global-remote-jobs-2026) | Verified **Global Remote Worldwide, UAE/GCC & International Visa-Sponsored** roles across engineering, product, design & finance. | `04:30 UTC` |
| [**`tivrin/tech-internships-2026`**](https://github.com/tivrin/tech-internships-2026) | Verified **Global & Remote Software, AI/ML, Data, Quant, Product & Finance Internships**. | `05:30 UTC` |
| [**`tivrin/gulf-uae-dubai-jobs-2026`**](https://github.com/tivrin/gulf-uae-dubai-jobs-2026) | Direct employer career-site openings across **UAE (Dubai & Abu Dhabi), Saudi Arabia (Riyadh/NEOM), Qatar, Bahrain, Oman & Kuwait**. | `06:00 UTC` |
| [**`tivrin/finance-ca-consulting-jobs-2026`**](https://github.com/tivrin/finance-ca-consulting-jobs-2026) | Verified **Global, Remote, GCC & India Finance, Investment Banking, FP&A, Audit, Accounting, CA/CPA & Management Consulting** roles. | `06:30 UTC` |
| [**`tivrin/india-fresher-off-campus-jobs-2026`**](https://github.com/tivrin/india-fresher-off-campus-jobs-2026) | Verified **India Fresher, Off-Campus & Graduate** roles across Software, AI, Data, Finance, Business & Core Engineering. | `04:00 UTC` |

---

## Connect Tivrin in Your AI Assistant (5 Seconds)

Add Tivrin's live MCP server to **Claude Code**:

```bash
# Full personal & recruiter tools (OAuth 2.1)
claude mcp add --transport http tivrin https://tivrin.com/mcp

# Instant read-only job search & salary benchmarks (zero sign-in)
claude mcp add --transport http tivrin-public https://tivrin.com/mcp/public
```

Or auto-configure **Claude Desktop, Cursor, Windsurf, VS Code, Cline, Zed, or Gemini CLI** with one command:

```bash
npx tivrin-mcp init cursor --write
npx tivrin-mcp doctor
```

Explore full setup guides and **n8n / Raycast / VS Code / Slack & Discord** templates inside [**`tivrin/tivrin-mcp-server`**](https://github.com/tivrin/tivrin-mcp-server) or at [tivrin.com/connector](https://tivrin.com/connector).

---

## Quick Links

| Platform | Link |
| :--- | :--- |
| **Web App** | [tivrin.com](https://tivrin.com) · [Browse Jobs](https://tivrin.com/jobs) · [Remote Worldwide](https://tivrin.com/remote) · [Internships](https://tivrin.com/internships) · [UAE & GCC](https://tivrin.com/ae/jobs) |
| **Browser Extension** | [AI Job Copilot by Tivrin (Chrome Web Store)](https://chromewebstore.google.com/detail/ai-job-copilot-by-tivrin/lgbahmiopiikenffpkiddgokmfojeljo) · [Extension Hub](https://tivrin.com/extension) |
| **Mobile Apps** | [iOS App Store](https://apps.apple.com/in/app/id6831881624) · [Google Play](https://play.google.com/store/apps/details?id=com.highlisted.app) |
| **Career Tools** | [ATS Resume Score](https://tivrin.com/tools/resume-score) · [Salary Calculator](https://tivrin.com/tools/salary-calculator) · [Job Authenticity Checker](https://tivrin.com/check) · [Job Simulations](https://tivrin.com/simulations) · [Courses & Certifications](https://tivrin.com/courses) |
| **AI & Agent Discovery** | [MCP Server Card](https://tivrin.com/.well-known/mcp/server-card.json) · [llms.txt](https://tivrin.com/llms.txt) · [A2A Agent Card](https://tivrin.com/.well-known/agent-card.json) · [OJCP Manifest](https://tivrin.com/.well-known/ojcp.json) |
| **Telegram** | [Job Alerts Channel (@tivrinjobs)](https://t.me/tivrinjobs) · [Telegram Bot (@TivrinJobsBot)](https://t.me/TivrinJobsBot) |
| **Community** | [LinkedIn](https://www.linkedin.com/company/tivrin) · [YouTube](https://www.youtube.com/@tivrin) · [Wellfound](https://wellfound.com/company/tivrin) · [Product Hunt](https://www.producthunt.com/products/tivrin) |
| **Contact** | [team@tivrin.com](mailto:team@tivrin.com) · [support@tivrin.com](mailto:support@tivrin.com) |
