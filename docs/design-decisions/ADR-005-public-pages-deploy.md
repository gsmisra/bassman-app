# ADR-005 — Public GitHub Pages deployment of develop preview

Status: approved, 2026-12-19.

Context: Product owner asked for an installable iPad build of the `develop` preview (ADR-004 dependency-free preview, ISS-001). bassman has no native binary; PRD/TECHNICAL-DESIGN specify an HTTPS-installable PWA (Safari "Add to Home Screen"). GitHub Pages does not support private repositories on the current plan.

Decision: Made `gsmisra/bassman-app` public and enabled GitHub Pages from the `develop` branch, root path, to serve the static preview at `https://gsmisra.github.io/bassman-app/`. Added `.nojekyll` so `manifest.webmanifest` and `sw.js` are served verbatim. Approval obtained interactively from product owner before changing repository visibility.

Alternatives considered: (1) keep repo private and wait for GitHub Pro/Team to re-enable private Pages — rejected, blocks iPad verification indefinitely; (2) zip static files for self-hosting — rejected by product owner in favour of a live URL; (3) local server + temporary tunnel — rejected by product owner, ephemeral.

Consequences: Source, docs and issue log are now publicly readable. No secrets or copyrighted/unlicensed audio or tabs exist in the repo (confirmed by AGENTS.md rule 5 at time of this decision); this must be re-checked before any future commit adds media. The deployed content is still the "preview 0.1" described in README.md and ADR-004 — not the approved production React/TypeScript/Vite stack, and most of the 39 backlog stories remain Pending or Partial preview. This deployment is for iPad install/UX verification only and does not constitute release; release still requires migrating to the approved stack, all 39 story acceptance criteria, and physical iPad acceptance testing per docs/TECHNICAL-DESIGN.md. ISS-002 (Playwright browser-policy block) is unaffected by this change — it concerns local automated smoke testing, not the live deployment.
