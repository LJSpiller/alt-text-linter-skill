# Alt text linter skill
![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)
![Made with VS Code](https://img.shields.io/badge/Made%20with-VS%20Code-blue?logo=visual-studio-code)
![Agent Skill](https://img.shields.io/badge/Type-Agent%20Skill-purple)

An AI-driven accessibility linter and specification designed for technical documentation repositories and docs-as-code workflows. Codified as a vendor-agnostic Agent Skill (`SKILL.md`), this tool enforces WCAG 2.1/2.2 Non-Text Content (1.1.1) compliance, character budgets, prefix conventions, and functional visual precedence across technical documentation assets.

---
## Key features and rule architecture

* **Contextual outcome validation:** Replaces generic labels ("A screenshot of a dialog box") with explicit, user-facing outcomes.
* **Bounded character budgets:** Enforces a 125-character cap and a 10-character floor, with built-in exemptions for action labels, brand logos, and decorative assets.
* **Hybrid asset tie-breaking:** Resolves UI vs. diagram ambiguities using preceding Markdown context while ignoring non-rendered comments or frontmatter.
* **Interactive element precedence:** Prioritizes link actions over static brand identity for clickable assets (e.g., active logos require navigation targets).
* **Tri-state verdict engine:** Returns explicit `PASS`, `ACTION REQUIRED`, or `NEEDS CONTEXT` audit outcomes to eliminate ambiguous AI inferences.
---
## Quick start guide

### To review the test prompt:
The `skill-prompt.md` file provides sample alt text and expected outcomes to help you understand how the skill evaluates alt text.

1. Open [skill-prompt-readable.md](skill-prompt-readable.md) in GitHub. This GitHub-friendly version uses fenced code blocks to preserve the literal HTML and Markdown image tags for readability. Without these code blocks, GitHub attempts to render images that are not included in the repository.

2. The linter tests the text and syntax of these tags, not the underlying image assets. Use [skill-prompt.md](skill-prompt.md) when running the test.

### To test this linter:
1. Open an LLM workspace (such as Claude, ChatGPT, or Gemini).
2. Attach the `SKILL.md` file to a new chat window.
3. Copy and paste the text from `skill-prompt.md` into the chat window.
4. Review the structured linter audit report.

### To use this linter in production:

#### Option A: Local workspace integration (VS Code / Cursor / Claude Desktop)
1. Store the file in your repository at `.claude/skills/alt-text-validator/SKILL.md`.
2. Supported AI tools will automatically reference the rules when auditing Markdown image tags or writing image descriptions.

#### Option B: Claude projects / workspace knowledge
1. Create a workspace project (e.g., *Docs Accessibility Review*).
2. Upload `SKILL.md` into the **Project Knowledge** section.
3. Set the project system prompt: *"Enforce the accessibility rules defined in SKILL.md whenever reviewing or generating image alt text."*

#### Option C: CI/CD pipeline translation

1. Review the rules in `SKILL.md` and identify those suitable for deterministic validation, such as missing alt attributes, banned prefixes, placeholders, and character limits.
2. Implement the applicable rules using tools such as Vale or Spectral. Rules requiring contextual interpretation may need additional logic or human review.
3. Configure your CI/CD pipeline to run these checks against documentation changes and report violations in pull requests.

---

## Files in this repository

| File name | Purpose |
| :--- | :--- |
| **`SKILL.md`** | Core AI Agent Skill definition and rules engine. |
| **`README.md`** | Project overview and usage documentation. |
| **`skill-prompt.md`** | Final test prompt for skill. |
| **`skill-prompt-readable.md`** | GitHub-friendly version of the test prompt for review. |
| **`LICENSE`** | CC BY-NC-ND 4.0 International License. |

---

## License

This repo and its assets are licensed under the [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License](https://creativecommons.org/licenses/by-nc-nd/4.0/).

You may share this work with attribution for non-commercial purposes, but you may not remix or reuse it in derivative works.
