# The Process — How This Portfolio Was Built

*Written from Aksh's perspective.*

## Starting Point

I have been working in IT for over five years — across device deployment at Microserve, MSP project delivery and infrastructure at F12.net, and now consulting at ESW IT. I have built real skills: Active Directory, Azure, SonicWall, WatchGuard, M365, project management. I have earned certifications. I completed a 2-year IT diploma at KPU. I have been studying TryHackMe in my own time and building Azure labs to prepare for AZ-104 and the WatchGuard PCNSE.

But none of it was visible. My LinkedIn had a resume. I had notes scattered across Google Drive and OneNote. My labs existed in an Azure subscription but were never documented. My TryHackMe progress was just a progress bar on a website.

The problem was not the experience. It was the lack of organized, public-facing evidence of the experience.

## Why GitHub

GitHub is where technical people show their work. For software developers it is a portfolio of code. For IT professionals it is increasingly a portfolio of documentation — labs, runbooks, notes, configurations. A hiring manager or technical interviewer looking at a well-structured GitHub with real, detailed content gets a fundamentally different impression than one looking at a bullet-pointed resume.

The goal was a GitHub presence that could survive a technical interview — where someone could look at a lab write-up, read the TryHackMe notes, or review the work history and see the depth behind the resume.

## How I Used Claude

I had been using Claude in Anthropic's Cowork environment for various tasks. I realized that with enough context, Claude could function as a deployment agent — not just answering questions, but actually building and pushing content to GitHub via the API.

The process was:

**Step 1: Context building.** Over multiple sessions, I gave Claude a complete picture of my background — work history with specific roles, technologies, and company types; KPU course details; certifications with dates; TryHackMe rooms completed with the actual content of my notes; and the career goal ($140K+ senior IT/cloud role within 1-2 years).

**Step 2: Architecture design.** Claude proposed a 5-repo structure that separated education, work experience, TryHackMe notes, homelab/scripts, and the meta-repo documenting the process itself. I reviewed and approved it. The structure made sense — logical, navigable, and designed to grow.

**Step 3: Prompt engineering.** I built a detailed deployment prompt that specified every file, every folder, every piece of content. I gave Claude the raw data and instructed it to generate professional markdown that connected academic content to real work experience, included real commands and concepts from the TryHackMe rooms, and ended every file with the AI attribution footer.

**Step 4: Deployment.** Claude executed the full deployment via the GitHub API in a single session — creating all five repos and pushing 49+ files across them, each with real content, no placeholders, and consistent structure throughout.

**Step 5: Ongoing.** The repos are now live and I commit to them directly via Git CLI as I complete new labs, finish new TryHackMe rooms, and document work history from ConnectWise ticket exports.

## What I Learned About AI Agents

The key to getting good output from an AI agent is specificity at input time. Vague instructions produce vague output. When I provided exact course names, exact dates, exact technology names, exact role titles, and told Claude specifically how each piece of content should connect to real-world work — the output was professional, detailed, and accurate.

Treating Claude as a colleague who needs a proper brief — rather than a magic box that produces something good from nothing — made all the difference.

## What Is Still In Progress

- **Work experience case studies** — detailed ticket and project documentation from ConnectWise will be added to the work-experience-and-tickets repo as records are exported and organized
- **Lab write-ups** — Azure and WatchGuard labs are being built continuously and will be committed to homelab-and-scripts as they are completed
- **More TryHackMe rooms** — Pre-Security and SEC 101 paths are still in progress; new room notes will be committed as rooms are completed
- **AZ-104 and PCNSE exam results** — certifications pages will be updated when exams are passed

---
*This repository was structured and documented with the assistance of Claude AI (Anthropic) as part of an agentic portfolio workflow.*
