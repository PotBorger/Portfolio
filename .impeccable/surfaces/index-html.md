---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Surface brief: portfolio home (index.html)

Scope: the single-page portfolio. Mode: Experience (the work leads early).
Audience: recruiters skimming for new-grad SWE roles and engineers judging depth, equally.
Action: read the lead projects, then open the resume or get in touch. Proof: Khá Niche, FPT healthcare MCP gateway, dorobo lead; the rest stays reachable.
Constraints: static HTML/CSS/JS on GitHub Pages; resume path unchanged; private repos never linked as repos.
History: the two-pane file manager world was rejected by the user as "too extra and hard to see" (2026-12-04). The minimal ASCII-tree rewrite was rejected as "lame"; the user asked to keep the old design (commit acebf30) and refine it (2026-12-04).

## Direction contract

THESIS: The original terminal-portfolio design, kept intact: figlet name, typewriter terminal window, [+]/[-] project list, cream panels with hard offset shadows. Refinement only; no new structure.

OWN-WORLD: Midnight + amber. Deep navy ground (#0d1224) with a faint grid and soft amber/blue glows; warm cream panels (#f7f4ec) with navy ink; amber (#ffb547) for prompts, CTAs, section rules and offset shadows; navy (#1f3a93) for in-panel links. IBM Plex Mono throughout.

STORY: Name and live terminal intro, three actions (view work, open resume, say hi), then about, selected work, experience, stack and contact, each announced by a dark title bar.

FIRST VIEWPORT: Unchanged from the old design: status bar, nav with resume.pdf, figlet name, typing terminal, the three action buttons.

FORM: seed: the old design (pinned). User's words: "I really like my old design, I just need sections to stand out a bit more and maybe change the color theme to something more impressive". Section emphasis comes from full-bleed dark title bars (.section-head: shell command left, "# title" right, 3px amber underline). Signature interaction: [+]/[-] project toggles. Motion: typewriter intro and reveal-on-scroll, both off under reduced motion.

FINISH: themed and captured at 390 and 1440; DESIGN.md still describes the rejected minimal world and needs a refresh.
