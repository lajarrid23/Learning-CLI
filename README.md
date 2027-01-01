# Getting Started with Gemini CLI (Cloud After Dark)

Welcome! In this hands-on lab, you'll use **Gemini CLI (`gemini`)** inside a pre-configured **GitHub Codespace** to master three layers of AI steering:
1. **Baseline Prompting** (default model behavior)
2. **Always-On Custom Instructions** (`GEMINI.md`)
3. **On-Demand Skills** (`.gemini/skills/*/SKILL.md`)

<details>
<summary><strong>Quick Overview: Custom Instructions Framework</strong></summary>

Your predefined `.lab/GEMINI.md` uses a 4-part structure you can reuse across any AI tool:

| Section | Purpose | In This Lab |
| :--- | :--- | :--- |
| **Role** | Who the AI should act as | Staff DevOps / Platform Engineer |
| **Context** | Background, audience, and goals | Production-focused; Linux, Git, CI/CD, IaC |
| **Constraints** | Guardrails and what to avoid | Direct, no fluff; tag `[STATE CHANGE]` or `[COST]` |
| **Output Format** | How responses are structured | TL;DR → 3 bullets → Operational Check |
</details>

GitHub Actions will automatically guide you step by step inside **Issue #1** and check your work every time you push.

[![Start Lab](https://img.shields.io/badge/Start_Lab-Use_This_Template-025A9C?style=for-the-badge&logo=github)](https://github.com/EmanuelBurgess/Getting-started-with-Gemini-CLI/generate)

*(Tip: Right-click either button → **Open link in new tab**, or middle-click, to keep these instructions open.)*

![Gemini CLI Lab Workflow: Launch, Run & Compare, Push & Verify](assets/lab-workflow.jpeg)

![Setting up your lab... wait ~20–30 seconds](assets/setting-up-lab.svg)

[![Open Issues](https://img.shields.io/badge/Open_Issues-Issue_%231-F97316?style=for-the-badge&logo=github)](../../issues)

*(Tip: Only works after you start the lab by clicking "USE THIS TEMPLATE".)*

---

## How This Lab Works

No local Node, CLI, or terminal setup is required. Everything runs in your browser via **GitHub Codespaces**:

1. **Launch:** Click the **Start Lab** button above (or the green **Use this template** → **Create a new repository** button).
   - Name your repo (e.g., `my-gemini-cli-lab`)
   - Set visibility to **Public** so you don't use up private GitHub Actions minutes
   - Click **Create repository**
2. **Wait ~20–30 seconds** for GitHub Actions to set up your lab.
3. **Open the `Issues` tab** (or click **Open Issues** above) and click **Issue #1** — your interactive instructions and Codespaces launch button will be waiting there.
4. **Complete each step** inside your Codespace by running your prompt, activating `GEMINI.md`, creating a custom `SKILL.md`, and pushing everything to `main`.
5. **Check your feedback:** Each time you push, the bot runs automatically and posts a new comment in **Issue #1** telling you whether you passed or what to adjust.

---

## What You'll Build

- **`GEMINI.md`** — Activated from the predefined `.lab/GEMINI.md` DevOps Engineer custom instructions so Gemini CLI loads them automatically on every turn.
- **`.gemini/skills/<name>/SKILL.md`** — A reusable, on-demand DevOps skill that triggers only when invoked.
- **`results.md`** — A side-by-side comparison of **Output 1 (Default)**, **Output 2 (With `GEMINI.md`)**, and **Output 3 (With Custom Skill)**, plus your takeaway on how each layer steered the model.

<details>
<summary><strong>What's pre-installed in the Codespace?</strong></summary>

This repository includes a `.devcontainer/devcontainer.json` that automatically sets up:
- **Node.js 22**
- **Gemini CLI (`gemini`)** — `@google/gemini-cli`

> **Auth note:** In GitHub Codespaces, skip **"Login with Google"** (browser OAuth can loop with `invalid_grant`). Use a free **Gemini API key** from [aistudio.google.com/apikey](https://aistudio.google.com/apikey) instead—full steps are inside **Issue #1**.
</details>

---

## Troubleshooting & Cleanup

- **Don't see Issue #1 after 30 seconds?**
  Go to **Settings → Actions → General**, make sure **Read and write permissions** is selected under *Workflow permissions*, click **Save**, then go to the **Actions** tab and run the starter workflow manually.
- **Free Tier & Storage Reminder:**
  GitHub Codespaces is free for personal accounts up to **120 core hours/month** (60 hours on a 2-core machine) and **15 GB-month of storage**. When you finish the lab, **delete your Codespace** at [github.com/codespaces](https://github.com/codespaces) so it doesn't count against your monthly storage quota.

---

**Cloud After Dark** • [cloudafterdark.com](https://www.cloudafterdark.com)