# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Two audiences, weighted equally:
- Recruiters and hiring managers filling new-grad software engineering roles (Nolan graduates May 2027). They skim fast and should come away able to open the resume and reach out.
- Engineers and interviewers who judge technical depth: they open project details and repos before or during interviews.

## Product Purpose
Personal portfolio for Nolan Mai (Le Khanh Trinh Mai), CS at the University of Utah. It exists to get Nolan shortlisted: make the strongest work impossible to miss, give depth on demand, and make the resume and contact one step away.

## Positioning
Nolan ships things real people use (a live Vietnamese trivia game with 1,200+ players) and has built security-critical AI infrastructure in industry (a HIPAA-aligned healthcare MCP gateway approved for production build-out). Bilingual Vietnamese/English context runs through the work.

## Operating Context
Visitors arrive from a resume link, LinkedIn, or GitHub, usually on a laptop between other candidates, sometimes on a phone. Recruiters skim in under a minute; engineers click into project detail and repos.

## Capabilities and Constraints
- Static site: plain HTML, CSS, and JS (no framework, no build step), hosted on GitHub Pages with a custom domain (CNAME).
- Sections: intro, about, projects (expandable detail), experience timeline, stack, contact.
- Resume PDF at `files/NOLAN MAI Resume.pdf`; every resume link must keep working.
- Some repos are private (Khá Niche, GrimScript, FPT work): link live sites, never private repos.

## Brand Commitments
- Name: Nolan Mai; handle PotBorger on GitHub; linkedin.com/in/nolanmai; nolanmai1811@gmail.com.
- Keep the ASCII/terminal look (commit acebf30); refine it rather than replace it (user decision, 2026-12-04, after two rejected redesigns).

## Evidence on Hand
- Lead work, in the user's chosen order of strength: Khá Niche (khaniche.vercel.app; 1,200+ users, 695 tests, Vietnamese fuzzy matching, Gemini ETL), FPT IS healthcare MCP gateway (internship, no public demo; NestJS, OIDC/JWT, RBAC+ABAC, PHI masking, 95% ungrounded-claim blocking), dorobo (github.com/PotBorger/doroboCLI; Python TUI sending manga to a Kindle).
- Other work: GrimScript (grimscript.com), Typing Dungeon, desktop editor (709 tests, 96% cov), LMS, sParky, TreeTable, sprite editor, Paintify, multiplayer snake.
- Experience: FPT IS (May–Aug 2026), Select Portfolio Servicing (Sep–Dec 2025), SCI Institute (Aug 2024–Dec 2025), InCaria, SENTECHS.
- Images: `images/` holds a favicon photo and two old project screenshots. No screenshots of Khá Niche, GrimScript, or dorobo exist in the repo yet; dorobo's README has a chapters SVG on GitHub.
- No testimonials or press; do not invent any.

## Product Principles
1. Proof over adjectives: numbers, live links, and shipped artifacts carry the page.
2. Skim in seconds, depth on demand: the recruiter path and the engineer path both finish.
3. Lead with the strongest three; the rest stays reachable, never buried.
4. Every claim matches the resume.

## Accessibility & Inclusion
Keep keyboard-operable project expansion, skip link, reduced-motion support, and readable contrast.
