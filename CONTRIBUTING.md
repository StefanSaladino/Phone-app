# Contributing to Together

Treat source review separately from private user data. Preserve couple membership, recipient-only state, hidden bet/wheel privacy and server-only notification credentials. Use synthetic users and a disposable database; do not deploy migrations or send notifications to a live personal workspace for documentation work. See [architecture](docs/ARCHITECTURE.md) and [validation](docs/VALIDATION.md).

## Comments and documentation

- Explain why non-obvious behavior exists: invariants, ownership, ordering, units, failure modes, security, accessibility and compatibility. Avoid narrating syntax.
- Use concise JSDoc for public contracts only when names and types do not convey the behavior; document side effects and failure paths where relevant.
- Keep one current reference per topic. Update it with changes to the contract. Link instead of duplicating instructions; preserve dated checkpoint evidence separately.
- Preserve license notices, compiler directives, generated files and applied database migrations. Correct stale rationale at the owning source rather than rewriting history.
- Use actionable follow-ups instead of vague TODOs. Do not commit credentials, real private data, workstation paths or unredacted provider responses.
