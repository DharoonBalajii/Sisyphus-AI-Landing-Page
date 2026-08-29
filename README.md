<div align="center">
  <img src="Logo 3.png" alt="Sisyphus AI Logo" width="120" height="120" />
  <h1>Sisyphus AI</h1>
  <p><strong>The HR Department for Autonomous AI Coding Agents</strong></p>
  <p>Precision-engineered governance, real-time skill evaluation, and automated access revocation for autonomous coding systems.</p>

  <p>
    <a href="#key-features">Key Features</a> •
    <a href="#tech-stack">Tech Stack</a> •
    <a href="#quick-start">Quick Start</a> •
    <a href="#project-structure">Project Structure</a> •
    <a href="#legal--compliance">Legal</a>
  </p>
</div>

---

## 📌 Overview

**Sisyphus** acts as an enterprise governance proxy and supervisor layer for autonomous AI coding agents. Without oversight, modern coding agents burn API budgets on bad skills, redundant retries, and infinite loop hallucinations. 

Sisyphus monitors every tool invocation, scores agent outputs against multi-dimensional quality metrics, executes code inside isolated sandboxes, and **automatically revokes access from consistently underperforming skills** — cutting wasted token consumption by **87%**.

---

## ✨ Key Features

- **🤖 Multi-Agent Skill Governance**: Monitors specialized AI skills and enforces modular behavioral boundaries.
- **📊 Real-Time Output Evaluation**: Scores agent outputs continuously based on code maintainability, security, and test suite results.
- **🛑 Loop Prevention & Token Optimization**: Intercepts circular tool calls, infinite recursion, and runaway agent loops to save up to **87% in wasted API tokens**.
- **🧪 Isolated Sandbox Execution**: Runs generated code and test suites in a secure sandbox before granting repository access.
- **🔄 Surgical Targeted Retries**: Feeds exact error trace context into agent retries rather than blind re-prompts.
- **🖥️ Live Governance Dashboard & Policy Simulator**: Includes an interactive control panel and live policy threshold simulator directly in the landing page.
- **📜 Legal & DPDP Compliance**: Complete interactive Privacy Policy and Terms & Conditions viewer, compliant with India's **Digital Personal Data Protection Act, 2023 (DPDP Act)**.
- **🔀 Model-Agnostic Interoperability**: Proxy integration works seamlessly with Claude, OpenAI Codex, Gemini, Llama, and custom local models.

---

## 🛠️ Tech Stack

- **Core**: HTML5, Modern Vanilla JavaScript (ES6+)
- **Styling**: Tailwind CSS (Utility classes & custom Material color tokens)
- **Typography**: Geist (Headings), Inter (Body), JetBrains Mono (Technical Monospace & Metrics)
- **Icons & Graphics**: Google Material Symbols Outlined & Custom SVG UI elements
- **Architecture**: Single-Page App (SPA) with responsive glassmorphism control panels & interactive document modals

---

## 📂 Project Structure

```text
Sisyphus-AI-Landing-Page/
├── index.html                # Main landing page with Intro Splash, Control Panel, Policy Simulator & Legal Modal
├── code.html                 # Technical implementation & source overview
├── DESIGN.md                 # Technical minimalism design system specifications & color tokens
├── Logo 3.png                # Primary Sisyphus logo & browser favicon
├── Logo 2.jpeg               # Secondary brand asset
├── Logo.jpeg                 # Alternative brand asset
├── Privacy Policy.pdf        # Official Privacy Policy document (DPDP Act 2023 compliant)
├── Terms and Conditions.pdf  # Official Terms & Conditions document
└── .gitignore                # Git configuration excluding temporary system & screenshot files
```

---

## 🚀 Quick Start

To preview the Sisyphus AI Landing Page locally:

### Option 1: Python HTTP Server (Recommended)
```bash
# Clone the repository
git clone https://github.com/DharoonBalajii/Sisyphus-AI-Landing-Page.git
cd Sisyphus-AI-Landing-Page

# Start local server on port 8000
python3 -m http.server 8000
```
Open **`http://localhost:8000`** in your browser.

### Option 2: Open Directly
Simply open `index.html` in any modern web browser.

---

## ⚖️ Legal & Compliance

Developed by **Team NovaStack** for **DevJams '26**.

- **Privacy Policy**: Consistent with the principles of India's *Digital Personal Data Protection Act, 2023 ("DPDP Act")*.
- **Terms & Conditions**: Governs the authorization, acceptable use, and disclaimer bounds for automated AI evaluation.

---

<div align="center">
  <p>© 2026 Sisyphus AI. All rights reserved.</p>
</div>