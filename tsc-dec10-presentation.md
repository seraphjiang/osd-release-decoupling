# Decoupling the OpenSearch Dashboards Release from the Engine
### TSC briefing, December 10, 2026 (15 to 20 minutes, why / what / so-what)
Presenters: Huan Jiang, Peter Zhu. The how lives in RFC #723; this session is the why and the so-what.

---

## 1. Why now (drivers and problem statement) ~5 min

**The coupling is structural, not chosen.** Every OSD release carries the identical version number as the engine, one for one:

| OSD major | Date | Engine | What actually forced the major |
|---|---|---|---|
| 1.0.0 | 2021-07-13 | OpenSearch 1.0 | Fork from Kibana 7.10 / project launch |
| 2.0.0 | 2022-05-26 | OpenSearch 2.0 | Engine: Lucene 9, JDK baseline |
| 3.0.0 | 2025-05-01 | OpenSearch 3.0 | Engine: Lucene 10, JDK 21 |

Every OSD major to date was triggered by an **engine** reason (Lucene, JDK). None was triggered by a reason OSD owns (its runtime, its UI framework, its plugin API). OSD inherits the engine's major boundary whether or not it has a reason of its own, and it cannot declare one when it does.

**The engine major is primarily Lucene.** OS 2.0 was driven by Lucene 9 (#2063, #2480) and OS 3.0 by Lucene 10 (#16935, #16933), with the JDK baseline bump (11 → 17 → 21) riding along. A Lucene major changes the on-disk segment/index format, a breaking index-compatibility boundary. That driver has **zero relevance to OSD**: it is a browser app with no Lucene dependency. Coupling OSD's major to a Lucene-driven boundary is the arbitrariness at the heart of this RFC.

**What that costs us. Security is the top concern; innovation is second.**

**Security (top concern):** coupling makes OSD hold known-vulnerable code it cannot patch on its own timeline.

- **Patch cadence is the engine's, not ours.** The 3.x line releases every **~8 weeks on average** (56 to 68 days measured across 3.4 to 3.10). A security fix that needs a release waits up to ~2 months for the train, or pays the cost of an out-of-band coupled patch. OSD's security surface is dominated by the npm / JavaScript dependency tree, which produces advisories far more frequently than the JVM / Lucene stack behind the engine, so OSD specifically needs faster, independent patching than the shared cadence provides.
- **EOL runtimes carried for years.** React 16.14 flagged EOL on 2023-01-13 (#3275, still open), only upgraded to 18 in the 3.x line (#11080/#11152, Dec 2025 to Jan 2026): ~3 years on an EOL UI runtime. Node 14 to 18 took from 2022-11 to 2025-02 (#2929); Node 18 EOL was raised while still shipping (#8463). Webpack v4 is 5 years stale on insecure md4 (#11080). Each is a breaking bump that can only cross a major boundary owned by the engine.
- **The semver double-bind** (#4993): AngularJS 1.x was EOL with live CVEs and no fix except removal, and the removal breaks some internal APIs. The next major (3.0) was ~18 months out, so OSD could not wait and shipped the breaking removal inside a **minor** (2.11) to get the CVE fix out by end of 2023. Coupling forces a choice between holding a security fix and breaking semver.
- **Routine CVE hygiene is expensive** (#3008): fixes done as "haphazard manual resolutions" because the heavier engine-coupled process makes routine patching costly.

**Innovation (second):** the same coupling that blocks patches also gates capability. Rspack (the rust-based bundler OSD moved to, replacing the 5-year-stale Webpack v4), React 18 (concurrent rendering, modern plugin ecosystem), and OUI 2.0 (the next user-facing UI step) are all modernization OSD wants to drive, but each is a breaking change pinned to the engine's Lucene-driven major boundary. Decoupling lets OSD both patch faster and modernize on its own schedule.

**The one-line why:** security first. OSD cannot ship a security fix or retire an EOL runtime on its own timeline, because its reasons to bump (Node, React, OUI, the bundler, plugin API) are unrelated to the engine's (Lucene, JDK) yet share one version number. Decoupling fixes the security cadence first, and unlocks modernization second.

---

## 2. What changes ~3 min (one slide)

- OSD versions independently, on its own cadence, and **declares** which engine versions each release supports (manifest `opensearchDashboardsVersion` as a real semver range, #13225).
- **Dependency inversion as the rule:** a dependency never blocks the thing that depends on it. Plugins never block OSD, and OSD continues not to block the engine (already true today, preserved here).
- An OSD **major** is reserved for breaking changes OSD owns (plugin-API break, user-facing break like OUI 2.0, or a forced runtime/build-tooling break: Node, React, the bundler). Driven by need and readiness, **not a fixed date**.
- Compatibility is **test-driven**: a compatibility test across supported engine versions, and the published matrix is generated from those results (RFC #723 §7, §4). It is not hand-maintained.
- **This is not a fork.** Same project, same governance, same docs site. Only the version number stops being shared.

---

## 3. So-what: risks and mitigations ~5 min (the part Eric cares most about)

| Risk | Mitigation |
|---|---|
| OSD is seen as drifting into a separate project | Reframe: this is less a risk than a product direction. OSD is already becoming a general analytics UI across many data sources, with OpenSearch one of them; decoupling supports that direction. Shared governance, docs site, and community meeting remain, and the compatibility matrix keeps the engine relationship explicit. A future rebrand is an open question to raise, not a loss to avoid. |
| "Separate cycle = goes dark / uncelebrated" (the MA / clients fear) | Commit a named release owner + automated cadence + release tenets up front, so cadence does not depend on heroics. |
| Release process churn | Automated patch cadence with gates; routine fixes stop inheriting the engine's heavy major process. |
| Docs: one `latest` no longer spans both | Docs already live in a separate `_dashboards` collection and `_config.yml` already carries a distinct `opensearch_dashboards_version`. Start with latest-OSD docs + "introduced in" labels; track the fuller workstream under a meta task; don't block the RFC. |
| Marketing / release-note coordination | Each OSD release owns its notes and announcement; use-case bundles (e.g. observability) are community-owned with their own release bar. |
| Maintainer / cadence friction | OSD already operates with limited engine overlap; the RFC formalizes what is already true rather than creating a new seam. |

---

## 4. Product and ecosystem ramifications ~2 min

- **Users:** upgrade paths get clearer, not murkier. The published compatibility matrix tells them exactly which engine versions an OSD release supports; they stop inferring it from a shared number.
- **Plugin authors:** they target a declared OSD version range. Dev-facing bumps (Node, React, OUI, `@osd/optimizer`) are called out as breaking in release notes so rebuilds are predictable instead of surprising.
- **Managed / self-hosted distributions:** assemble against the matrix; lean standard download plus community-owned use-case bundles.
- **Roadmap:** OSD can finally retire EOL runtimes and land UI modernization on its own schedule, and ship security patches weekly, without waiting for an engine major.

---

## 5. Close

Align the room on the **why** and the **what** today. Then take the detailed threads offline with the right folks (docs, release process/build, community/marketing) and confirm owners there, so this session stays focused and the RFC is not blocked on implementation detail.

---

## Appendix A: Eric's original framing (verbatim, from the Dec 2 email)

> **Drivers & Problem Statement** - Focus on why this change is needed now rather than how it will be built.
> - What pain point, bottleneck, or strategic shift in the OpenSearch ecosystem makes this urgent?
> - What happens if the project does nothing or stays on the current path? Especially, what if we just rev OpenSearch Core to 4.0 next year and you still have 8 instead of 12 releases?
> - Which contributor groups, maintainers, or downstream users feel this problem most acutely?
>
> **Project Risks & Mitigations** - Surface governance, community, and operational exposure early so the TSC can judge whether the blast radius is manageable. This is probably what I care about more.
> - What does this mean for our marketing efforts? What does this mean for release processes? What about how we manage our docs?
> - Where could this create friction across maintainers, working groups, release cadence, or contributor norms? I already feel like OSD is kind of its own project anyway with less overlap with the rest of OpenSearch.
> - Does this mean then that every sub component of OpenSearch moves to its own release cycles? Data Prepper? Migration Assistant (which already does).. My experience with MA and the various language clients is that being on their own release cycle means they either do NOT release, or that their releases aren't celebrated.
>
> **Product & Ecosystem Ramifications** - Evaluate how the proposal shapes OpenSearch from a user, API, and distribution standpoint, without diving into code or architecture.
> - How does this change user workflows, defaults, compatibility expectations, or upgrade paths?
> - What shifts for plugin authors, client/SDK consumers, or managed/self-hosted distributions?
> - What becomes easier or harder on the product roadmap once this lands?

---

## Appendix B: Q&A, each of Eric's questions answered

**Q: What pain makes this urgent?**
OSD cannot ship a breaking change on its own timeline. Concrete: Node 14→18 took 2+ years (#2929), React 16 has sat EOL since 2023 and only upgraded in the 3.x line (#3275, #11080), Webpack v4 is 5 years stale on insecure md4 (#11080). All blocked on an engine-owned major boundary.

**Q: What if we do nothing, or just rev Core to 4.0 next year (8 vs 12 releases)?**
A bigger coupled number does not help. The constraint is lockstep, not the count. Reving Core to 4.0 still would not let OSD ship a weekly security patch or bump for its own React/Node break. More releases on a shared number is more of the same coupling, not relief.

**Q: Who feels it most acutely?**
Plugin authors (React/Node conflicts, #3275), security-sensitive and managed/self-hosted operators carrying EOL runtimes, and OSD maintainers doing "haphazard" manual CVE resolutions (#3008) because routine patching is expensive under the heavy process.

**Q: Marketing, release process, docs?**
Marketing: each OSD release owns its notes and announcement; use-case bundles are community-owned. Release process: automated patch cadence with gates, routine fixes leave the heavy major process. Docs: a separate `_dashboards` collection and a distinct `opensearch_dashboards_version` already exist; start with latest-OSD docs + "introduced in" labels, track the rest under a meta task, don't block the RFC.

**Q: Where could this create friction (OSD already feels like its own project)?**
That perception is exactly why formalizing is low-risk: we are writing down a separation that largely already exists, while keeping shared governance, docs site, and community meeting. The compatibility matrix keeps the engine relationship explicit so "its own project" does not become "a fork."

**Q: Does every subcomponent cascade (Data Prepper, MA)?**
No mandate. This is a per-component decision; OSD is the clearest case because its reasons to bump are wholly unrelated to the engine's. The MA / language-client failure mode (separate cycle -> doesn't release / uncelebrated) is a real risk, and the mitigation is explicit: a named owner, an automated cadence, and release tenets, committed before we decouple, not left to chance.

**Q: User workflows, defaults, compatibility, upgrade paths?**
Clearer, not murkier. Users read supported engine versions off the published matrix instead of inferring from a shared number. Defaults and upgrade paths are unchanged except that OSD can also ship patches between engine releases.

**Q: Plugin authors, client/SDK consumers, distributions?**
Plugin authors target a declared OSD version range (#13225) and get breaking runtime and build-tooling bumps (Node, React, the bundler) flagged in release notes. Distributions assemble against the matrix: lean standard download plus community-owned bundles.

**Q: What gets easier or harder on the roadmap?**
Easier: retiring EOL runtimes, UI modernization (OUI 2.0), and weekly security patches, all on OSD's own schedule. Harder: OSD now owns a compatibility test and matrix it did not maintain before, which is the deliberate cost of the flexibility.

---

*Data sourced from this OSD checkout (git tags, GitHub releases) and issues #2929, #8463, #3275, #11080, #11152, #1560, #4993, #3008 on 2026-12-03. RFC: #723. Manifest range: #13225. Version numbers for OUI 2.0 etc. are illustrative.*
