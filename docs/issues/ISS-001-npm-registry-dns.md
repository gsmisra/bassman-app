# ISS-001 — npm registry DNS unavailable
Status: open (workaround only), 2026-12-12. Environment: build container, Node 22.16.0, npm 10.9.2.
Repro: `npm ping --fetch-retries=0 --fetch-timeout=5000`.
Expected: registry responds. Actual: EAI_AGAIN getaddrinfo registry.npmjs.org.
Root cause: DNS resolution failure in this environment; underlying network policy or resolver configuration not independently established. No package install attempted after failed probe.
Workaround: dependency-free preview with native ES modules and Node built-in test runner. Production fix required: run on network-enabled machine or approved registry mirror, verify npm ping, install pinned dependencies and commit lockfile, migrate UI and persistence per ADR-002. Verification: registry probe failed; preview tests recorded separately. Prevention: preflight registry access before planning dependency installation.
