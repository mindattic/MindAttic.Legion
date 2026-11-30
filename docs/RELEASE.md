---
layer: release
status: living
---
# MindAttic.Legion — Release charter

> The one finish line this repo is working toward. Every open ticket in this repo sits under one of the epics
> below, and every epic is part of the milestone. Work that does not fit is out of scope until this milestone is
> reached (owner, 2026-11-27, MAT-T319).

## 1. What this is
A portable .NET 10 library plus the `legion.exe` CLI that turns a panel of LLMs (13 provider connections, a
trusted default set of nine) into one answer by voting, deciding and scoring with quorum, failover and personas,
for the MindAttic apps and coding agents that need a decision they cannot afford to get wrong.

## 2. The milestone: MindAttic.Legion 28 stable release {#milestone}
- **Milestone:** MS-18, "MindAttic.Legion 28 stable release"
- **Published means:** the `MindAttic.Legion` 28.x package on nuget.org and in `C:\LocalNuGet`, and `legion.exe`
  deployed through the shared run menu to `R:\MindAttic\Apps\MindAttic.Legion\{Debug,Release}`.
- **The natural stopping point:** the repo is at 28.0.0 but nuget.org still has 26.0.0 and the consumers are spread
  over 22 to 28. When 28 is published, its core voting logic (tally, refill, judge, decide, circuit breaker) is
  proven by offline tests, the default panel reports its health correctly and the docs describe 28 as it is, Legion
  is a stable, documented library its consumers can move to. That is a sensible place to stop adding to it.

## 3. Done when (acceptance checks)
Each line is also a `tickets milestone check` on MS-18.
1. build — `MindAttic.Legion.slnx` builds clean on main.
2. exists — `MindAttic.Legion` 28.x is listed on nuget.org.
3. exists — `R:\MindAttic\Apps\MindAttic.Legion\Release\legion.exe`.
4. signoff — the owner runs `legion health` and a `legion ask`; every trusted-nine provider answers.

## 4. Epics, in priority order
| Priority | Epic (ticket) | What it delivers | Features |
|---|---|---|---|
| 900 | M.LEGN-T62 Legion is trustworthy | Voting core proven offline, a truthful health report, every credential from Vault | M.LEGN-T65 Panel health reported truthfully (990), M.LEGN-T6 Voting arithmetic proven (980), M.LEGN-T64 Decisions and breaker proven (970), M.LEGN-T129 Credentials only from Vault (900) |
| 800 | M.LEGN-T63 Legion 28 released | The closing epic: 28 on nuget.org with current docs; legion.exe from the run menu | M.LEGN-T66 Published to nuget.org (890), M.LEGN-T67 legion.exe on the run menu (880) |

Tasks: M.LEGN-T60 (health check MISSING KEY for resolver keys; fix staged, not committed), M.LEGN-T26 (Mistral 429)
under T65; M.LEGN-T52, T53, T54 under T6; M.LEGN-T5, T9, T7 under T64; M.LEGN-T72 (README pointer), then M.LEGN-T20
(overview/BIBLE for 28), then M.LEGN-T68 (publish to nuget.org) under T66; M.LEGN-T58 under T67 (also part of the
cross-repo MAT-T290).

After this milestone, the release sequence in [SPEC.md](SPEC.md) §7 continues with **MS-133, "MindAttic.Legion 29:
every surface proven, finished library"**: M.LEGN-T114 Full offline coverage (700) and M.LEGN-T124 Legion 29 polish
and release (600). That is the finished product.

## 5. Out of scope (not before this milestone)
- Test coverage beyond the voting core (runtime-config resolver, document input, psychometric assessor,
  psychometrics command, CLI dispatch, DI registration): planned in MS-133 (M.LEGN-T114).

Permanent rejections (more providers, keys outside the trusted nine, MindAttic.Log from the library, repeat sweeps,
consumer upgrades) are on the **Never in the product** list in [SPEC.md](SPEC.md) §2.2.

## 6. Current verified state
- Version 28.0.0 in `MindAttic.Legion/MindAttic.Legion.csproj`; nuget.org lists 2.1.0 to 2.6.0 and 26.0.0 (checked
  2026-11-27). Legion 28 depends on `MindAttic.Vault` 7.0.0, which is not on nuget.org yet (it has 0.3.0).
- Grounded judging, usage tracking and the LlmPriceTable shipped in 8064beb (M.LEGN-T50); the Claude dated-snapshot
  thinking fix in be4cafe (M.LEGN-T59).
- 2026-11-27 Legion votes for the portfolio reset returned 9/9 ballots, but only cohere and xai answered; the other
  seven seats were refills. This is the health problem the "Default panel health" feature covers.

## 7. Decision record
- 2026-11-27 — charter drafted from README/BIBLE/git log/tickets; Legion vote: **Approve**, 8 of 9 (Plurality,
  quorum reached). Dissent (cohere): name `legion tiers` under default-panel health. Not applied: the signoff check
  already requires every trusted provider to answer.
- Triage (M.LEGN-T61): 36 open → done 0, duplicate 0, wont-do 25, kept 10 tasks + M.LEGN-T6 kept as a feature;
  new: 2 epics, 4 features, 1 task (M.LEGN-T68).
- 2026-11-30 — MAT-T360 consolidation: 19 open → done 0, superseded 0, wont-do 0, kept 19 (M.LEGN-T61, the reset job
  ticket, left alone); spec: built 29, active 13 tasks, next milestones 9 stories (MS-133).
- 2026-11-30 — MAT-T462 source-to-sea pass (MAT-T463): epics renamed to outcomes; M.LEGN-T129 Credentials only from Vault joins E8; M.LEGN-T60 superseded by M.LEGN-T131; MS-133's single-feature epic M.LEGN-T124 folded into M.LEGN-T114.
