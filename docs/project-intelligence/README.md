# Project intelligence integration — candidate

The existing Homepage/Universe renderer remains the public presentation layer. The source of proposed engineering metrics and distribution views is [NAVI Core #40](https://github.com/Neguchads/navi-core/issues/40), with initial offline prototype [#41](https://github.com/Neguchads/navi-core/pull/41). [CHAD #9](https://github.com/Neguchads/chad-recomp/issues/9) defines launcher integration review and evidence.

## Integration boundary

Do not import private Control Center state, raw GitHub payloads, logs or model-generated HTML. Consume an approved versioned snapshot with explicit public allowlist, exact source refs, observation time, nullable counts and evidence classifications. The existing Graphify public catalog remains authoritative for editorial membership. Do not infer dependency edges from membership or runtime support from manifest presence.

The first prototype is rendered by Core; no second implementation is introduced here. Use its documented synthetic offline preview before selecting a production adapter. The current Homepage scripts and Universe bundle remain unchanged.

## Acceptance for the next integration

- Review Core #41 and CHAD #8/#9 before selecting immutable source pins.
- Map snapshot rows onto the existing public catalog; reject unapproved repositories, unknown fields and inconsistent revisions.
- Render accessible cards, source-linked metrics and launcher distribution details; show unknown/stale explicitly. Add keyboard/mobile and reduced-motion coverage.
- Preserve existing Graphify/Abyss navigation, theme, card APIs, native tests and public publishing ownership. No arbitrary generated code, model credentials or new external dependencies by default.
- Review actual browser output and existing profile publisher before any public deployment. Do not duplicate the catalog or create a second publisher.

CDOS is the first reference for feature/launcher evidence; CSOTN migration and CCOD public-safe review are tracked separately. No live adapter, browser rendering, new dependency or hosted deployment is claimed by this document.
