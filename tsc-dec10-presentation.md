# OSD Release Decoupling: TSC speaker notes
### December 11, 2026, 15 to 20 minutes. Why / what / so-what. The how lives in RFC #723.
Deck: https://seraphjiang.github.io/osd-release-decoupling/ · Presenters: Huan Jiang, Peter Zhu

---

## Slide 0. Title (~30s)
Set the frame: today is the why, the what, and the so-what. Implementation detail stays in the RFC. Scope is the release version number only; this is not a fork.

## Slide 1. Why: what the RFC calls out (~4 min)
OSD shares one version number with the engine, so it cannot bump for its own reasons. The RFC calls out three classes of change OSD owns that today have nowhere to land except the engine's major boundary. Lead with security.

1. **Forced breaking changes from the runtime and upstream.** Node.js, React, and CVE-driven upgrades are breaking, so taking the fix needs a major. Evidence: React 16 carried EOL ~3 years (#3275), Node 14 to 18 took 2+ years (#2929), and an AngularJS CVE forced a breaking removal into a minor (2.11, #4993) because the next major was ~18 months out. This is the security cost of coupling.
2. **OSD-owned user-facing features.** Workspace, Homepage v2, new visualizations, Explorer as the default. These are OSD product decisions, unrelated to an engine release.
3. **Future roadmap and framework upgrades.** OUI 2.0, Rspack / module federation, microfrontend, a lighter OSD. These should land when ready, not when the engine cuts a major.

The timeline shows OSD majors landing on the engine's dates, and the red bars are how long EOL runtimes sat with nowhere to land the fix.

## Slide 2. Why, in their words (~2 min)
The same problem from two sides. Left is community, right is maintainers.
- Community (external operators): stuck on 2.7 carrying critical CVEs (#6043); OSD 2.18 not compatible with OS 2.15 (#9025); a High libxml2 CVE in the shipped 2.19.0 image (#9453). The point: users cannot get a fix without a full-stack bump, and sometimes cannot bump at all.
- Maintainers: about a two-month minor cadence with no patch release for maintained minors (ananzh #3493); plugins tightly couple versions, hard to maintain independently (Tao Liu #5877); "[RFC] Decoupling the rigid dependency" (AMoo-Miki #3095). First proposed in 2022 (#1099). Lockstep is a recurring maintainability tax.

## Slide 3. What needs to change: the release process (~3 min)
OSD versions and ships on its own cadence. Two relationships get redefined, and neither side blocks the other.
- **With OpenSearch (engine):** OSD declares the engine versions each release supports (manifest semver range, #13225). Independent cadence: OSD can ship a minor or patch with no engine release, and the engine can release without OSD. Dependency inversion, already true, made explicit. Example: OSD 4.x supports the OpenSearch 3.x range, not a 1:1 number match.
- **With plugins:** each plugin declares its supported OSD range. A plugin never blocks an OSD release, and an OSD release never force-rebumps every plugin. First-party bundled plugins ship with OSD; community and use-case bundles own their own line. Breaking runtime or build-tooling bumps are called out in release notes so authors rebuild.

## Slide 4. Compatibility and migration (~3 min)
- **Compatibility matrix (example on slide):** generated from the compatibility test, published to docs and the download page. Numbers on the slide are illustrative; use the real committed range.
- **Work required:** a compatibility test suite across every supported engine version; the matrix generated from those results in the release pipeline as a gate (#723 §7/§4); the manifest semver range enforced at load (#13225).
- **Migration options for customers, framed as tenets:** a script where config or saved-object state must change; an operator SOP (upgrade order, verification, rollback); config-compatible defaults with no silent breakage. Guiding tenet: every breaking change ships with a migration path and a clear notice, so a customer never discovers it at upgrade time.

## Slide 5. What changes vs what does not (~2 min)
Changes: the shared version number goes away; an OSD major is declared for OSD's own reasons; each release publishes a tested matrix; OSD owns a compatibility test it did not before; security patches ship on OSD's cadence.
Does not change: same project, same TSC governance, same docs site (not a fork); the plugin API contract stays stable unless intentionally and announced; customers still get tested, compatible combinations; OSD still never blocks the engine and vice versa; OpenSearch stays the primary, first-class data source.

## Slide 6. How (~1 to 2 min, RFC-scoped)
Mechanics only; implementation is the RFC's job. Branching: main plus per-release branches, so a breaking change lands on the next OSD major instead of a minor (#723 Appendix A). Versioning: manifest semver range (#13225). Compatibility: test automated in the pipeline, matrix published (#723 §7/§4). Patch cadence: automated and gated so a security fix ships without the heavy major process. Distributions: one lean standard download plus community-owned use-case bundles.

## Slide 7. Risks and mitigations (~3 min, the part the TSC should weigh)
- Seen as drifting into a separate project: less a risk than a product direction; OSD is already a general analytics UI across many data sources. Shared governance, docs site, and community meeting remain; the matrix keeps the engine link explicit; a future rebrand is an open question, not a loss.
- "Separate cycle goes dark / uncelebrated" (the MA and clients fear): named release owner plus automated cadence plus release tenets, committed up front, so cadence does not depend on heroics.
- Release-process churn: automated patch cadence with gates; routine fixes leave the heavy major process.
- Docs: one `latest` no longer spans both; a separate `_dashboards` collection and a distinct `opensearch_dashboards_version` already exist, so start with latest-OSD docs plus "introduced in" labels under a meta task.
- Compatibility confusion at upgrade: published tested matrix plus manifest range plus a migration path and notice for every breaking change.

## Slide 8. Q&A
- **Do nothing, or just rev Core to 4.0 (8 vs 12 releases)?** A bigger coupled number does not help; the constraint is lockstep, not count. OSD still could not ship a weekly security patch or bump for its own break.
- **Does every subcomponent cascade (Data Prepper, Migration Assistant)?** No mandate; per-component decision. OSD is the clearest case. The "goes dark" fear is answered by a named owner, automated cadence, and tenets.
- **How do users know what works with what?** Published, test-driven compatibility matrix (#723 §7/§4) plus manifest semver ranges (#13225).
- **Marketing, release notes, docs?** Each OSD release owns its notes; docs start with latest-OSD plus "introduced in" labels as a separate workstream, not a blocker.
- **Is this a fork?** No. Same project, governance, docs site. Only the shared version number goes away; OpenSearch stays the primary data source.

---

## Appendix A: Eric's original framing (verbatim, Dec 2 email)

> **Drivers & Problem Statement** - why this change is needed now rather than how it will be built.
> - What pain point, bottleneck, or strategic shift makes this urgent?
> - What happens if the project does nothing, or just revs OpenSearch Core to 4.0 next year and still has 8 instead of 12 releases?
> - Which contributor groups, maintainers, or downstream users feel this most acutely?
>
> **Project Risks & Mitigations** - governance, community, and operational exposure (what I care about more).
> - What does this mean for marketing, release processes, and docs?
> - Where could this create friction across maintainers, working groups, cadence, or contributor norms? OSD already feels like its own project with less overlap with the rest of OpenSearch.
> - Does every sub component move to its own cycle? Data Prepper? Migration Assistant? My experience is that being on their own cycle means they either do not release, or their releases are not celebrated.
>
> **Product & Ecosystem Ramifications** - user, API, and distribution standpoint, without code or architecture.
> - How does this change user workflows, defaults, compatibility expectations, or upgrade paths?
> - What shifts for plugin authors, client/SDK consumers, or managed/self-hosted distributions?
> - What becomes easier or harder on the product roadmap once this lands?

## Appendix B: Data and references
- Release history and issue dates pulled from the OSD repo (git tags, GitHub releases) and issues #2929, #8463, #3275, #11080, #11152, #1560, #4993, #3008 on 2026-12-03.
- Engine-major driver verified from opensearch-project/OpenSearch: Lucene 9 → OS 2.0 (#2063, #2480), Lucene 10 → OS 3.0 (#16935, #16933).
- Build tooling confirmed as Rspack (@rspack/core 2.0.8, osd-optimizer/src/worker/rspack.config.ts), not Webpack 5.
- RFC: https://github.com/opensearch-project/.github/issues/723 · 2027 schedule #752 · manifest range #13225.
- Compatibility matrix version numbers on slide 3 are illustrative placeholders.
