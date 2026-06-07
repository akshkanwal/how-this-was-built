# AI-Assisted Portfolio Deployment

## The Problem

5+ years of IT experience across MSP, enterprise, and consulting environments — with no centralized, public-facing documentation of that work.

The knowledge existed. The labs were being built. The TryHackMe notes were being taken. The certifications were earned. But none of it was visible, searchable, or structured in a way that could support a job search targeting senior roles at $140K+.

## The Solution

Used **Claude (Anthropic)** as an AI advisor and deployment agent to:

- Map and audit all existing knowledge, notes, certifications, and experience
- Import and process TryHackMe notes directly from source
- Parse resume and work history data and map it to a structured repo architecture
- Generate professional markdown documentation from raw inputs across 5 repositories
- Deploy everything programmatically via the GitHub API using Anthropic's Cowork environment

## The Workflow

1. **Multi-session context building** — across multiple Claude sessions, built a clear picture of background, goals, and the target audience (technical hiring managers and interviewers for senior IT/cloud roles)
2. **Architecture design** — collaborated with Claude to design a repo structure that is logical to navigate, demonstrates technical depth, and grows naturally as new work is completed
3. **Content generation** — provided raw data (resume, course details, TryHackMe room notes, work history) and Claude generated structured, professional markdown that connects everything to real-world IT work
4. **Automated deployment** — engineered a full deployment prompt that Claude executed as an agent: creating all repos, generating all files, and pushing everything to GitHub via API without manual file creation
5. **Ongoing** — labs, scripts, and ticket case studies are committed as they are completed using Git CLI

## What This Demonstrates

- **AI tool proficiency and agentic workflow design** — directing an AI agent through a complex, multi-step deployment task rather than using it for simple Q&A
- **Systems thinking** — treating a portfolio like an IT project: define the goal, design the architecture, execute the build, document the process
- **Documentation discipline** — structured knowledge management across multiple domains (education, certifications, work history, active learning, labs)
- **Continuous learning mindset** — the portfolio is designed to grow; it is not a static resume but a living record of ongoing skill development

## Tools Used

| Tool | Role |
|---|---|
| Claude AI (Anthropic) | Advisor, content generator, and deployment agent |
| GitHub API | Programmatic repo and file creation via authenticated API calls |
| Cowork (Anthropic) | AI agent execution environment |
| TryHackMe | Source of cybersecurity learning notes |
| ConnectWise | Ticket history source (work experience case studies — in progress) |

## The Bigger Picture

The ability to work effectively with AI agents — to brief them clearly, direct complex multi-step tasks, and verify output — is itself a valuable skill in modern IT. Senior IT professionals who can integrate AI tooling into their workflows are more effective than those who cannot.

This portfolio is evidence of that capability, not just the underlying IT knowledge it documents.

See [the-process.md](./the-process.md) for a detailed walkthrough of how this was built.

---
*This repository was structured and documented with the assistance of Claude AI (Anthropic) as part of an agentic portfolio workflow.*
