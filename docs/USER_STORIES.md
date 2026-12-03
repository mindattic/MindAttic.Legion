---
codex: 1
project: MindAttic.Legion
code: M.LEGN
layer: stories
status: living
updated: 2026-10-03
---
<!-- GENERATED from MindAttic.Tickets/data/Tickets.db by `tickets db render`. Do not edit: this file is rewritten from the database; change stories and tickets with the tickets CLI. -->

# MindAttic.Legion — User Stories

> ✅ done (shipped & tested) · 🟡 partial · ⬜ planned. Every ✅ cites the test that proves it.
> "Verified" here means an **offline** NUnit test (fakes via `TestSupport/FakeLlmHandlers.cs`) proves the logic without live keys, unless noted. Stories that can only be proven with live provider keys are marked 🟡 (logic proven offline; end-to-end unproven in this environment).

## Epic A — Consensus voting

- **M.LEGN-US-A1 ✅** As an integrator, I can ask a panel a question under a quorum and get a consensus or an explicit "no quorum", so I never act on a split panel. *Given a free-form question, When a single voter answers under a loose quorum, Then quorum is reached; When strict quorum can't be met, Then `QuorumReached==false`.* *(verified by `VoteAsync_FreeForm_SingleVoter_ReachesAnyQuorum`, `VoteAsync_FreeForm_NoNarrativeSynthesis_FailsStrictQuorum`, `VoteAsync_NoVoters_ReturnsQuorumNotReached`.)*
- **M.LEGN-US-A2 ✅** As an integrator, I can rely on exact quorum thresholds, so a 2-of-4 tie never counts as a majority and a 2-of-3 always clears two-thirds. *Given vote tallies, When evaluated, Then integer arithmetic decides the boundary exactly.* *(verified by `SimpleMajority_RejectsExactTie`, `TwoThirds_IsSatisfiedBy_AdmitsTwoOfThree_RejectsOneOfTwo`, `Plurality_IsSatisfiedBy_NeedsAtLeastOne`, `Unanimous_IsSatisfiedBy_NeedsEveryVoter`, `IsSatisfiedBy_ZeroTotal_AlwaysFalse`.)* (See [M.LEGN-LAW-3](BIBLE.md#M.LEGN-LAW-3).)
- **M.LEGN-US-A3 🟡** As an integrator, I can run a real multi-provider vote end-to-end against live keys. *Logic proven offline; live path is gated under category `LiveApi` (`LiveApiIntegrationTests`) and not asserted here without keys.*

## Epic B — Decisions & scoring

- **M.LEGN-US-B1 🟡** As an automated workflow, I can call `DecideAsync(question, options)` to pick one option with confidence and reasoning, so my code doesn't hard-code a branch. *Logic exercised via the voting-service tests; dedicated decision assertions are 🟡 pending a named `Decide*` offline test.*
- **M.LEGN-US-B2 🟡** As a reviewer, I can score content across rubric dimensions (1–10) and receive failing dimensions + improvement directives. *Exercised through `LlmVotingServiceTests`; mark ✅ once a dedicated `Score*` offline test is named.*

## Epic C — Providers, tiers & catalog

- **M.LEGN-US-C1 ✅** As an integrator, I can request a model by tier and survive vendor model-id rotation, so my callers never name a drifting model id. *(verified by `BuildHighTierModelOverrides_*`, `BuildTierModelOverrides_*`, `BlankModel_FallsBackToProviderDefaultModel`.)* (See [M.LEGN-LAW-4](BIBLE.md#M.LEGN-LAW-4).)
- **M.LEGN-US-C2 ✅** As an integrator, I get a stable provider catalog with the expected provider count and known ids. *(verified by `All_HasExpectedProviderCount`, `All_KnownIds`.)*
- **M.LEGN-US-C3 ✅** As an integrator, a provider counts as active only with a non-empty key and membership in the allowed set (default: the nine-provider trusted set in `LlmProviderCatalog.DefaultIds`). *(verified by `ActiveProviderIds_DefaultAllowedSet_IsTheTrustedProviders`, `ActiveProviderIds_BlankKey_IsNotActive`, `ActiveProviderIds_KeyForUntrustedProvider_IsFilteredOut`, `ActiveProviderIds_NoKeys_ReturnsEmpty`.)* (See [M.LEGN-LAW-5](BIBLE.md#M.LEGN-LAW-5).)
- **M.LEGN-US-C4 ✅** As an operator, I can discover a provider's live model list and parse vendor-specific shapes. *(verified by `LlmModelDiscoveryExtractTests` / `LlmModelDiscoveryTests`, e.g. `AnthropicShape_DataArrayWithIdProperty`, `CohereShape_ModelsArrayWithNameProperty`, `BareArray_OfStrings_Works`.)*

## Epic D — Transport & resilience

- **M.LEGN-US-D1 ✅** As an integrator, `LegionClient.CallAsync` dispatches the correct wire shape per vendor (headers + payload), so each provider is called correctly. *(verified by `Claude_SendsXApiKeyHeader_AndAnthropicVersion`, `Claude_SystemPrompt_PostedAsTopLevelSystemField`, `CallAsync_ExplicitKey_DispatchesOpenAiShape`, `CallAsync_ExplicitKey_DispatchesGeminiShape`, `CallAsync_ExplicitKey_DispatchesCohereShape`, `Cohere_HitsV2Endpoint_AndExtractsMessageContent`.)*
- **M.LEGN-US-D2 ✅** As an integrator, missing/unknown providers fail clearly and HTTP errors propagate. *(verified by `CallAsync_MissingKey_Throws`, `CallAsync_UnknownProvider_Throws`, `CallAsync_HttpError_Propagates`, `CallAsync_BlankModel_FallsBackToDefault`.)*
- **M.LEGN-US-D3 ✅** As an integrator, a sick provider trips a shared circuit breaker so calls fail fast and reset on recovery. *(verified by `CircuitBreaker_OpensAfterThreshold`, `CircuitBreaker_ResetsOnSuccess`, `CircuitBreakerOpenException_IsCircuitOpen`.)* (See [M.LEGN-LAW-7](BIBLE.md#M.LEGN-LAW-7).)
- **M.LEGN-US-D4 ✅** As an operator, a failed key gives an actionable diagnosis pointing at the right dashboard/keys URL. *(verified by `ActionableDiagnosis_LinksToCorrectUrl`, `AuthInvalid_TellsUserToGenerateNewKey`, `CircuitOpen_TellsUserToUseDifferentProvider`, `CheckOneAsync_*` health-check tests.)*
- **M.LEGN-US-D5 ✅** As an integrator, transient transport faults unwrap and classify correctly. *(verified by `AggregateException_UnwrapsToFirstInner`, `ArgumentException_IsBadRequest`, and `ResilienceTests`.)*

## Epic E — Personas & panels

- **M.LEGN-US-E1 ✅** As an integrator, I get exactly 1024 personas with unique ids and names. *(verified by `All_PersonasHaveUniqueIds`, `All_PersonasHaveUniqueNames`, `PersonaLibraryShapeTests`.)* (See [M.LEGN-LAW-9](BIBLE.md#M.LEGN-LAW-9).)
- **M.LEGN-US-E2 ✅** As an integrator, `VoterFactory` spreads N voters round-robin across providers with distinct personas, reproducibly with a seed. *(verified by `AssignRoundRobin_HundredVoters_FourProviders_TwentyFiveEach`, `AssignRoundRobin_OneProvider_AllVotersGoThere`, `AssignRoundRobin_PreservesOrderForReproducibility`, `AssignRoundRobin_ResolvesTierModelPerAssignment`.)*
- **M.LEGN-US-E3 ✅** As an integrator, persona profiles round-trip and align by index/id. *(verified by `AllDetails_AlignWithAllByIndexAndId`, `PersonaStoreTests`.)*

## Epic F — Psychometrics

- **M.LEGN-US-F1 ✅** As an analyst, the five instruments parse in-character answers and score deterministically in code. *(verified by `PsychometricInstrumentsTests`, `PsychometricAnswerParsingTests`, `PsychometricScorerTests`, `PsychometricModelTests`.)* (See [M.LEGN-LAW-8](BIBLE.md#M.LEGN-LAW-8).)
- **M.LEGN-US-F2 🟡** As an analyst, I can score the whole library against live models. *Gated under category `LivePsychometrics` (`PsychometricLiveTests`); not asserted here without keys.*

## Epic G — CLI (`legion.exe`)

- **M.LEGN-US-G1 ✅** As a shell/CI user, `legion.exe ask` returns a consensus and `poll` returns a sorted distribution + plurality winner. *(verified by `Ask_SmokeTest_ReturnsConsensusAtLowTier`, `PollCommandTests` aggregation tests `Aggregate_SortsByDescendingCount`, `Aggregate_GroupsCaseInsensitively`, `Aggregate_SkipsFailedAndEmptyOutcomes`, `Aggregate_AllFailed_ReturnsEmpty`.)*
- **M.LEGN-US-G2 ✅** As a shell user, `ask` auto-collects `CLAUDE.md`/README context and frames voters as architects. *(verified by `CollectAutoContextAsync_IncludesClaudeMdAndReadmeWhenPresent`, `CollectAutoContextAsync_NoFiles_ReturnsEmpty`, `BuildArchitectFraming_ContainsTheFiveHeuristics`.)*
- **M.LEGN-US-G3 ✅** As a shell user, `generate` fans out per-provider batches and `tiers` probes the (provider, tier) matrix. *(verified by `GenerateCommandTests`, `TiersCommandTests`.)*

## Epic H — Credentials (via MindAttic.Vault)

- **M.LEGN-US-H1 ✅** As an integrator, keys resolve through the documented order and the Vault-backed config store contributes when registered. *(verified by `MindAtticCredentialStoreConfigurationTests`, `VotingConfigurationTests`, `ActiveProviderIds_SharedCredentialsEnabled_StoreContributes`, `ActiveProviderIds_SharedCredentialsDisabled_OnlyExplicitKeysCount`.)* (See [M.LEGN-LAW-2](BIBLE.md#M.LEGN-LAW-2).)

## Priority backlog

1. **M.LEGN-US-B1** — add a dedicated offline `Decide*` test and promote to ✅.
2. **M.LEGN-US-B2** — add a dedicated offline `Score*` rubric test and promote to ✅.
3. **M.LEGN-US-A3 / F2** — wire a CI secret-bearing job (or documented local run) so the live categories can be exercised and reported, promoting these from 🟡.


## Epic J — Grounded judging
- **M.LEGN-US-J1 ⬜** As an app grading free-text answers, I get per-criterion scores that cite the evidence they used, every voter's verdict, an agreement measure and the call's token usage.

## Tickets
> Permanent log of every change and fix — this repo's ticket system. Rows are append-only: never
> delete or reword one; only move its Status (open → closed / wont-do) and fill in Ref. Status is
> a word, not a glyph, so tickets don't count toward the story index. Keep this section last.

| ID | Date | Type | Status | Summary | Ref |
|---|---|---|---|---|---|
| M.LEGN-T1 | 2026-10-12 | docs | closed | Start the permanent ticket log in USER_STORIES.md | — |
| M.LEGN-T2 | 2026-10-13 | fix | closed | Restore LlmProviderCatalog to live-verified model ids (all 13 providers) and expand the default trusted/voting set from 4 to 9 providers | M.LEGN-LAW-5, ActiveProviderIds_DefaultAllowedSet_IsTheTrustedProviders, AskCommandTests.TrustedProviderIds_MatchesCatalogDefaultSet |
| M.LEGN-T3 | 2026-10-14 | chore | closed | NUnit tests for LegionConfig (Models/LegionConfig.cs): LoadFromDirectory walks up parent dirs to find legion.json (stops after 12 levels, null when absent or path invalid), LoadFromFile tolerates comments/trailing commas/case-insensitive keys and returns null on malformed JSON, ApplyTo replaces AllowedProviderIds only when voters is non-empty (case-insensitive set), sets JudgeProviderId only when non-blank, merges models/apiKeys skipping blank keys or values, applies maxConcurrency; this is how every project declares its voter panel and the CLI vote command depends on it | MindAttic.Legion.Tests/LegionConfigTests.cs (cdea439) |
| M.LEGN-T4 | 2026-10-14 | chore | wont-do | NUnit tests for LlmProviderRuntimeConfigurationResolver (Services/LlmProviderRuntimeConfiguration.cs): Get lowercases/trims the provider id, reads type/model/maxTokens from providers.json raw entries, ignores non-string type/model and non-number maxTokens, swallows malformed or non-object JSON without throwing, returns null fields for unknown providers, HasApiKey false for blank keys, GetModel returns the override; use a temp credential dir like MindAtticCredentialStoreConfigurationTests so the status board never crashes on a bad providers.json | portfolio reset: audit nice-to-have test, off the core voting path |
| M.LEGN-T5 | 2026-10-14 | chore | open | NUnit tests for LlmVotingService.DecideAsync and CreatePanel: DecideAsync throws ArgumentException on null/empty options, defaults to Plurality, maps Consensus/NarrativeSummary/ConsensusStrength/QuorumReached/DissenterReasons into DecisionResult, Choice is empty when quorum fails, Options echo the ballot; CreatePanel spreads over GetActiveProviderIds and backfills the fallback provider; use FakeLlmHandlers, DecideAsync is the public decision API with zero coverage today | — |
| M.LEGN-T6 | 2026-10-14 | chore | open | Tally, refill and judge behave correctly, proven by offline tests | — |
| M.LEGN-T7 | 2026-10-14 | chore | open | NUnit tests for LegionClient Claude thinking helpers: ClaudeModelDefaultsAdaptiveThinking (true for claude-sonnet-5*/claude-haiku-5* and higher majors, false for fable/mythos, opus, sonnet-4, null/blank) and ClaudeModelRequiresBetweenToolsThinking (true for sonnet/haiku 5-5 and later incl. dated suffixes and 6-x, false for bare claude-sonnet-5 or non-numeric segments), plus a wire test via FakeLlmHandlers asserting the Claude payload sends thinking type disabled vs between_tools vs omitted; a wrong answer here yields 400s or empty replies from new Claude models | — |
| M.LEGN-T8 | 2026-10-14 | chore | wont-do | NUnit tests for LegionClient.CallWithDocumentAsync and ExtractDocumentText: argument validation (blank apiKey throws InvalidOperationException, empty bytes or blank prompt throw ArgumentException), blank model falls back to the claude default, PDF is sent as a base64 document block with the pdfs beta header, text/* is UTF-8 decoded with BOM stripped, DOCX reads word/document.xml with tags stripped (empty when missing), EPUB concatenates .xhtml/.html entries in name order, temperature omitted for models that deprecate it; build small zip fixtures in-memory and capture the request with a fake handler | portfolio reset: audit nice-to-have test, document input is a side feature |
| M.LEGN-T9 | 2026-10-14 | chore | open | NUnit tests for CircuitBreaker (Services/CircuitBreaker.cs) as a unit: stays closed below threshold, opens at threshold and ThrowIfOpen throws CircuitBreakerOpenException carrying ProviderId and positive TimeUntilProbe, closes again after the cooldown elapses, provider ids are case-insensitive, RecordSuccess and Reset clear failure count and open state, unknown providers are never open, per-provider isolation, concurrent RecordFailure counts are exact; existing ResilienceTests only exercise it indirectly through LegionClient | — |
| M.LEGN-T10 | 2026-10-14 | chore | wont-do | NUnit tests for LlmPsychometricAssessor.AssessAsync without a live API (fake HttpMessageHandler behind LlmVotingProvider): one call per PsychometricInstruments instrument at temperature 0 with the tier model pinned, persona markdown in the system prompt (generic prompt when blank), throws InvalidOperationException when fewer than half the items parse (refusal/prose/truncated reply) instead of persisting a midpoint profile, RawAnswers keyed by instrument, profile records provider/model/timestamp; currently only covered by the live PsychometricLiveTests | portfolio reset: audit nice-to-have test, assessor already partly covered |
| M.LEGN-T11 | 2026-10-14 | chore | wont-do | NUnit tests for PsychometricsCommand (Cli/PsychometricsCommand.cs) against a temp --store dir: no args returns 1 and help returns 0, unknown subcommand returns 1, init seeds the store, score rejects untrusted --provider and missing API key with exit 1, show/history usage errors and missing persona return 1, show --json emits the profile, stats returns 1 when empty and aggregates MBTI/DISC/Enneagram counts and mean OCEAN/HEXACO, diff rejects non-integer run ids and runs with no shared personas and reports mean absolute drift and type-change percentages for seeded runs | portfolio reset: audit nice-to-have CLI test |
| M.LEGN-T12 | 2026-10-14 | chore | wont-do | NUnit tests for LegionCli top-level dispatch (Cli/LegionCli.cs): no args/help prints usage and returns 0, unknown command returns 1, an exception inside a subcommand returns 2, models with no arg or unknown provider returns 1, personas rejects a non-integer count, panel rejects missing count and parses --diverse/--store/provider positionals (diverse with an empty store returns 1), status rejects bad --timeout, vote parses --options/--quorum/--max-tokens/--no-narrative, fails with 1 on unreadable --context-file and when no provider has a key, and applies a legion.json found above the cwd; capture Console output | portfolio reset: audit nice-to-have CLI test |
| M.LEGN-T13 | 2026-10-14 | chore | wont-do | NUnit tests for ServiceCollectionExtensions DI registration: AddLLMVoting(config) and AddLLMVoting(factory) both resolve LlmVotingService, LlmVotingProvider, LegionClient and LlmHealthCheck from a built ServiceProvider, LlmHealthCheck and LegionClient are transient (not captured singletons), and the LegionClient key resolver prefers VotingConfiguration.ApiKeys, falls back to the shared store only when UseSharedCredentials is true, and returns null otherwise; AddLegionClient alone resolves LegionClient and LlmHealthCheck without voting types | portfolio reset: audit nice-to-have DI test |
| M.LEGN-T14 | 2026-10-15 | chore | closed | Remove duplicate command copies (/deploy, /quickload, /quicksave) now centralized at the user level (~/.claude/commands) | M.FLOW-T14 |
| M.LEGN-T15 | 2026-10-16 | chore | closed | Tracked .githooks/commit-msg runs the shared MindAttic commit rule: every commit names an existing workflow ticket | M.FLOW agent-standard commit hook |
| M.LEGN-T16 | 2026-10-16 | chore | closed | install.ps1 adds this repo's 8 .prose/commands stubs for the shared global commands, so any LLM client finds them | mindattic-agent-standard/install.ps1 run 2026-10-16 |
| M.LEGN-T17 | 2026-10-16 | chore | wont-do | Bug hunt: run an exhaustive /bughunt over the whole repo and fix every real bug found (each fix under its own fix ticket), then hunt again; close this only when a full pass finds nothing | portfolio reset: repeat-until-clean bughunt loop; its open child M.LEGN-T60 moved under M.LEGN-T65 |
| M.LEGN-T18 | 2026-10-16 | chore | wont-do | Run the full unit test suite and fix every failure (each under its own fix ticket) until it passes; put the passing run in --ref. No test project: close this wont-do saying so | portfolio reset: continuous run-tests loop |
| M.LEGN-T19 | 2026-10-16 | chore | wont-do | Clean up code and docs: remove dead code, stale comments and outdated or duplicated docs, and simplify where behaviour doesn't change (/simplify); tests stay green | portfolio reset: speculative cleanup sweep |
| M.LEGN-T20 | 2026-10-16 | docs | open | docs/overview.md and docs/BIBLE.md describe Legion 28 as it is: version and package source (nuget.org has 26 until M.LEGN-T68), provider/tier tables, CLI commands, BIBLE Sec. 6 verified state; README stays the generated pointer (M.LEGN-T72) | user request 2026-10-16: approved repo sweep |
| M.LEGN-T21 | 2026-10-16 | feature | wont-do | Log to MindAttic.Log (3.0.0): every app/CLI entry point writes to the standalone MindAttic.Log.db Vault assigns this app (VaultPaths.LoggingDbPath, MindAttic.Vault 6.0.0) through Serilog's WriteToMindAtticLog, tagged with its Component; log startup, user actions that change data, failures and unhandled exceptions (UI thread, AppDomain, unobserved tasks); tests point the log at a temp file. Pattern: MindAttic.Workflow WorkflowLog (M.FLOW-T92), MindAttic.Orchestrator OrchestratorLog | portfolio reset: library must not take an app logging dependency (LAW-1) |
| M.LEGN-T22 | 2026-10-16 | docs | closed | Update USER_STORIES.md | — |
| M.LEGN-T23 | 2026-10-17 | fix | wont-do | Renew Groq API key: legion health returns 401 Invalid API Key against api.groq.com/openai/v1 as of 2026-10-17 | portfolio reset: provider outside the trusted default set |
| M.LEGN-T24 | 2026-10-17 | fix | wont-do | Renew OpenRouter API key: legion health returns 401 User not found against openrouter.ai/api/v1 as of 2026-10-17 | portfolio reset: provider outside the trusted default set |
| M.LEGN-T25 | 2026-10-17 | fix | wont-do | Renew Kimi (Moonshot AI) API key: legion health returns 401 Invalid Authentication against api.moonshot.cn/v1 as of 2026-10-17 | portfolio reset: provider outside the trusted default set |
| M.LEGN-T26 | 2026-10-17 | fix | open | Mistral (trusted-nine) returned 429 on every call in October; its key validated again on 2026-11-30 (models call 200): confirm a real call answers, else drop mistral from LlmProviderCatalog.DefaultIds and the LAW-5 text | legion health |
| M.LEGN-T27 | 2026-10-17 | chore | wont-do | Add a Perplexity API key to the shared credential store: legion health reports missing-key, never configured | portfolio reset: provider outside the trusted default set |
| M.LEGN-T28 | 2026-10-17 | feature | wont-do | Add Cerebras Cloud as a Legion provider: OpenAI-compatible API, add to LlmProviderCatalog + credential store + health check | portfolio reset: new providers out of scope, 13 already |
| M.LEGN-T29 | 2026-10-17 | feature | wont-do | Add SambaNova Cloud as a Legion provider: OpenAI-compatible API, add to LlmProviderCatalog + credential store + health check | portfolio reset: new providers out of scope, 13 already |
| M.LEGN-T30 | 2026-10-17 | feature | wont-do | Add DeepInfra as a Legion provider: OpenAI-compatible API, add to LlmProviderCatalog + credential store + health check | portfolio reset: new providers out of scope, 13 already |
| M.LEGN-T31 | 2026-10-17 | feature | wont-do | Add Hyperbolic as a Legion provider: OpenAI-compatible API, add to LlmProviderCatalog + credential store + health check | portfolio reset: new providers out of scope, 13 already |
| M.LEGN-T32 | 2026-10-17 | feature | wont-do | Add Novita AI as a Legion provider: OpenAI-compatible API, add to LlmProviderCatalog + credential store + health check | portfolio reset: new providers out of scope, 13 already |
| M.LEGN-T33 | 2026-10-17 | feature | wont-do | Add AI21 Labs (Jamba) as a Legion provider: OpenAI-compatible chat API, add to LlmProviderCatalog + credential store + health check | portfolio reset: new providers out of scope, 13 already |
| M.LEGN-T34 | 2026-10-17 | feature | wont-do | Add Zhipu AI / GLM direct API as a Legion provider: OpenAI-compatible endpoint, add to LlmProviderCatalog + credential store + health check | portfolio reset: new providers out of scope, 13 already |
| M.LEGN-T35 | 2026-10-17 | feature | wont-do | Add Alibaba Qwen (DashScope International) as a Legion provider: OpenAI-compatible endpoint, add to LlmProviderCatalog + credential store + health check | portfolio reset: new providers out of scope, 13 already |
| M.LEGN-T36 | 2026-10-17 | feature | wont-do | Add Nebius AI Studio as a Legion provider: OpenAI-compatible API, add to LlmProviderCatalog + credential store + health check | portfolio reset: new providers out of scope, 13 already |
| M.LEGN-T37 | 2026-10-17 | feature | wont-do | Add Reka AI as a Legion provider: own chat-completions API, add to LlmProviderCatalog + credential store + health check | portfolio reset: new providers out of scope, 13 already |
| M.LEGN-T38 | 2026-10-18 | docs | closed | Update USER_STORIES.md | — |
| M.LEGN-T39 | 2026-10-19 | chore | wont-do | Convert tracked source files to LF line endings via .gitattributes, per HOUSE-LAW-13 (low priority) | — |
| M.LEGN-T40 | 2026-10-20 | docs | closed | Publish MindAttic.Legion docs to GitHub Pages via the shared Toolkit DocFX pipeline: run adopt-docs-site.ps1 (README.md as home page, docs/*.md as articles, API reference only where the code builds in CI), enable Pages with build_type=workflow, set the repo homepage URL, retire tools/build-readme.ps1 and README.htm, confirm the docs Actions run is green and https://mindattic.github.io/MindAttic.Legion/ returns 200. Depends on MAT-T8. | 9e0b218 |
| M.LEGN-T41 | 2026-10-20 | chore | closed | Republish MindAttic.Legion to nuget.org: api.nuget.org/v3-flatcontainer showed a stale minor-version lineage (2.1.0, 2.2.0, 2.4.0, 2.5.0, 2.6.0) predating the repo's whole-number versioning switch, never republished at the current major (26.0.0 in MindAttic.Legion/MindAttic.Legion.csproj). Not a '26 parsed as 2.6' bug -- five sequential minor releases rule that out. | Pushed MindAttic.Legion.26.0.0.nupkg + .snupkg to nuget.org via dotnet nuget push (Created 201 for both package and symbolpackage endpoints) |
| M.LEGN-T42 | 2026-10-20 | chore | closed | Update docs pipeline reference from MindAttic.Toolkit to its new name MindAttic.Agency | — |
| M.LEGN-T43 | 2026-10-22 | docs | closed | Update USER_STORIES.md | — |
| M.LEGN-T44 | 2026-10-31 | feature | closed | LAMP: move MindAttic.Legion's app-level settings and keys to MindAttic.Vault.Desktop (manifest, LoadOrSeed, shared named keys, cog opens Vault) | e918147 LampKeyTests (suite 495/495, live tests excluded) |
| M.LEGN-T45 | 2026-10-31 | docs | closed | Update USER_STORIES.md | — |
| M.LEGN-T46 | 2026-11-02 | fix | closed | Bughunt sweep, two passes: find and fix real bugs across tracked source (user request 2026-11-02) | — |
| M.LEGN-T47 | 2026-11-02 | fix | closed | Command pointer in .agent/commands said a literal $source instead of its legacy path (install.ps1 escaping bug fixed in MAT-T84); point it at the real source, or the global command when the project copy is gone | — |
| M.LEGN-T48 | 2026-11-02 | fix | closed | Fix the open items the 2026-11-02 bughunt left for decision (legion panel defaults to the trusted set, must-answer fallbacks honour --providers) | — |
| M.LEGN-T49 | 2026-11-10 | chore | closed | Crash recovery: commit the command-catalog sync (.agent/commands/*.md) and regenerated docs/USER_STORIES.md left uncommitted by the session crash | — |
| M.LEGN-T50 | 2026-11-20 | feature | closed | Legion grounded judging: rubric scoring that takes evidence passages, returns per-criterion scores with cited passage ids, per-voter verdicts, an agreement measure and token usage | 8064beb |
| M.LEGN-T51 | 2026-11-20 | fix | closed | OpenAI's Low tier resolves to gpt-4.1-nano, which OpenAI has retired (400 model_not_found: 'The model gpt-4.1-nano has been deprecated'); every Low-tier call to openai fails. Found running gadfly exam --single-voter openai --tier low (GAD-T38). | d51532f |
| M.LEGN-T52 | 2026-11-22 | chore | open | NUnit tests for LlmVotingService TallyChoiceVote: case-insensitive grouping, dissenter reasoning, blank Consensus when quorum fails, all-failed returns EmptyResult with votes attached | — |
| M.LEGN-T53 | 2026-11-22 | chore | open | NUnit tests for RefillFailedVotersAsync: round-robin replacement with a different surviving provider, same provider only if sole, respects AllowedProviderIds, strips persona, keeps original error if refill fails | — |
| M.LEGN-T54 | 2026-11-22 | chore | open | NUnit tests for the free-form judge path (agreement_count clamped 0..N, garbage reply falls back to first answer with agreement 1) and GetJudgeProviderId (configured judge with key, else first active, else claude) | — |
| M.LEGN-T55 | 2026-11-22 | docs | closed | 2026-11-22 morning | — |
| M.LEGN-T56 | 2026-11-24 | fix | wont-do | Hunt the whole repo for real bugs with no time limit and fix every confirmed one | portfolio reset: repeat bughunt loop, outside the Legion 28 milestone |
| M.LEGN-T57 | 2026-11-25 | feature | wont-do | Add run.ps1 and a generated run.bat to MindAttic.Legion over the shared deploy-lib.ps1 for its CLI: Redeploy publishes Debug and Release to R:\MindAttic\Apps\MindAttic.Legion\{Debug,Release}, Run Debug/Release start it. Outcome: both builds exist and the Release exe runs self-contained | duplicate of MAT-T290 (double-run filing by the planner, 2026-11-25) |
| M.LEGN-T58 | 2026-11-25 | feature | open | Add run.ps1 and a generated run.bat to MindAttic.Legion over the shared deploy-lib.ps1 for its CLI: Redeploy publishes Debug and Release to R:\MindAttic\Apps\MindAttic.Legion\{Debug,Release}, Run Debug/Release start it. Outcome: both builds exist and the Release exe runs self-contained | — |
| M.LEGN-T59 | 2026-11-26 | fix | closed | Dated Claude snapshot ids (claude-opus-4-20250514, claude-sonnet-5-20260301) parse the datestamp as a minor version, so temperature is wrongly dropped and thinking is wrongly set to between_tools | be4cafe |
| M.LEGN-T60 | 2026-11-26 | fix | wont-do | LlmHealthCheck.CheckOneAsync reports MISSING KEY for providers whose key comes from the LegionClient's keyResolver | MAT-T462: superseded by M.LEGN-T131 (health check resolves keys through Vault's probe) |
| M.LEGN-T61 | 2026-11-27 | chore | closed | Portfolio reset (MAT-T324): release charter (docs/RELEASE.md, one milestone), bible, and triage of every open ticket into epic>feature>task for: MindAttic.Legion, ThinkTank | charter landed: 8a23c1e (MAT-T378) |
| M.LEGN-T62 | 2026-11-27 | feature | open | Legion is trustworthy: its votes, refills, judgements, decisions and circuit breaker are proven correct offline, its health report tells the truth, and it gets every credential from Vault | — |
| M.LEGN-T63 | 2026-11-27 | feature | open | Legion 28 is released: on nuget.org and C:\LocalNuGet with docs that match it, and legion.exe installed from the shared run menu | — |
| M.LEGN-T64 | 2026-11-27 | feature | open | DecideAsync, panel creation, the circuit breaker and Claude thinking defaults behave correctly, proven by offline tests | — |
| M.LEGN-T65 | 2026-11-27 | feature | open | legion health reports every trusted-nine provider correctly, including keys from the keyResolver, and every trusted provider answers | — |
| M.LEGN-T66 | 2026-11-27 | feature | open | MindAttic.Legion 28.x on nuget.org and C:\LocalNuGet, with README and BIBLE matching it | — |
| M.LEGN-T67 | 2026-11-27 | feature | open | legion.exe deploys through run.ps1 over deploy-lib.ps1 to R:\MindAttic\Apps\MindAttic.Legion\{Debug,Release} | — |
| M.LEGN-T68 | 2026-11-27 | chore | open | Pack MindAttic.Legion 28.x and push it to nuget.org and C:\LocalNuGet; needs MindAttic.Vault 7.x on nuget.org first (nuget.org has Vault 0.3.0), so confirm that or record the blocker for the owner; verify the package page lists 28 | — |
| M.LEGN-T69 | 2026-11-27 | feature | wont-do | MS-18 check #2 (exists) fails: MindAttic.Legion 28.x is listed on nuget.org | portfolio reset: covered by the milestone's own tasks; the check passes when they are done (steward does not re-propose a declined check ticket) |
| M.LEGN-T70 | 2026-11-27 | feature | wont-do | MS-18 check #3 (exists) fails: legion.exe Release deploy exists | portfolio reset: covered by the milestone's own tasks; the check passes when they are done (steward does not re-propose a declined check ticket) |
| M.LEGN-T71 | 2026-11-29 | feature | closed | Replace the README-rendered GitHub Page with a marketing brochure (.github/brochure.json, shared Agency generator, MAT-T356) | 8559b7c |
| M.LEGN-T72 | 2026-11-29 | chore | open | README.md becomes the standard short pointer to the repo's MindAttic docs wiki page; its full content moves to docs/overview.md, the wiki front page (MAT-T355) | — |
| M.LEGN-T73 | 2026-11-30 | feature | closed | Vote, decide, score and judge across a panel of providers with exact quorum and voter refill | built: Services/LlmVotingService.cs |
| M.LEGN-T74 | 2026-11-30 | feature | closed | Parallel panel votes with consensus, reasoning, dissent, exact quorum and refill | built: Services/LlmVotingService.cs |
| M.LEGN-T75 | 2026-11-30 | feature | closed | As a host app, I want VoteAsync to call every active provider in parallel and return consensus, reasoning and dissent, so that I get a panel answer instead of one model's guess | built: LlmVotingService.VoteAsync |
| M.LEGN-T76 | 2026-11-30 | feature | closed | As a caller, I want Plurality, SimpleMajority, TwoThirds and Unanimous computed with integer arithmetic and an empty consensus when quorum fails, so that a tie never passes as agreement | built: Models/Quorum.cs, LAW-3, LAW-6 |
| M.LEGN-T77 | 2026-11-30 | feature | closed | As a caller, I want failed voters replaced round-robin from surviving providers, so that an outage does not drop the panel below quorum | built: LlmVotingService.RefillFailedVotersAsync |
| M.LEGN-T78 | 2026-11-30 | feature | closed | Pick one option, score against a rubric, and judge with cited evidence | built: LlmVotingService.cs, LlmVotingService.Judge.cs |
| M.LEGN-T79 | 2026-11-30 | feature | closed | As a host app, I want DecideAsync(question, options) to return one option with reasoning and confidence, so that code can branch on a panel decision | built: LlmVotingService.DecideAsync |
| M.LEGN-T80 | 2026-11-30 | feature | closed | As a host app, I want ScoreAsync to score 1-10 per dimension with aggregate, failing dimensions and improvement directives, so that I can grade and improve generated work | built: LlmVotingService.ScoreAsync |
| M.LEGN-T81 | 2026-11-30 | feature | closed | Thirteen providers behind one resilient transport with tiered model selection | built: Services/LegionClient.cs, LlmProviderCatalog.cs |
| M.LEGN-T82 | 2026-11-30 | feature | closed | Catalog of 13 providers, a trusted default set, tiers and live model discovery | built: Services/LlmProviderCatalog.cs |
| M.LEGN-T83 | 2026-11-30 | feature | closed | As a caller, I want to ask for Low..Highest and get the concrete model per provider, climbing down when a tier is missing, so that vendor model churn never breaks me | built: Models/ModelTier.cs, GetTieredModel, LAW-4 |
| M.LEGN-T84 | 2026-11-30 | feature | closed | As an operator, I want a provider's live model list fetched, so that I can see which ids are current | built: Services/LlmModelDiscovery.cs |
| M.LEGN-T85 | 2026-11-30 | feature | closed | One client for every provider with retry, fallback, circuit breaking and document input | built: Services/LegionClient.cs |
| M.LEGN-T86 | 2026-11-30 | feature | closed | As a host app, I want CallAsync, CallWithFallbackAsync and multi-turn chat over every provider's wire shape, so that one client reaches every vendor | built: LegionClient.cs, LegionClientWireTests.cs |
| M.LEGN-T87 | 2026-11-30 | feature | closed | As a host app, I want transient failures retried with backoff and a process-wide per-provider breaker, so that a dead provider fails fast for everyone | built: Services/CircuitBreaker.cs, LAW-7 |
| M.LEGN-T88 | 2026-11-30 | feature | closed | As a caller, I want to send a document with the prompt, so that the panel can answer about a file | built: LegionClient.CallWithDocumentAsync |
| M.LEGN-T89 | 2026-11-30 | feature | closed | Keys from MindAttic Vault and an actionable health report per provider | built: MindAtticCredentialStore.cs, LlmHealthCheck.cs |
| M.LEGN-T90 | 2026-11-30 | feature | closed | Keys resolve through MindAttic Vault with per-voter overrides | built: Services/MindAtticCredentialStore.cs, LAW-2 |
| M.LEGN-T91 | 2026-11-30 | feature | closed | As a host app, I want keys resolved per-voter override, then configuration, then the shared Vault store, so that each host controls its own keys | built: LlmVotingProvider.cs, MindAtticCredentialStore.cs, KeyRotationTests.cs |
| M.LEGN-T92 | 2026-11-30 | feature | closed | Probe each provider and classify failures with the URL that fixes them | built: Services/LlmHealthCheck.cs, LlmHealthDiagnosis.cs |
| M.LEGN-T93 | 2026-11-30 | feature | closed | As an operator, I want each provider probed and its failure classified (missing key, 401, 429, model gone) with a dashboard or keys URL, so that I know exactly what to fix | built: LlmHealthCheck.cs, LlmHealthDiagnosis.cs, tests |
| M.LEGN-T94 | 2026-11-30 | feature | closed | A 1024-persona library, persona panels and deterministic psychometric profiles | built: Services/PersonaLibrary.cs, Services/Psychometrics |
| M.LEGN-T95 | 2026-11-30 | feature | closed | Trait-diverse panels drawn from a fixed persona library | built: PersonaLibrary.cs, VoterFactory.cs |
| M.LEGN-T96 | 2026-11-30 | feature | closed | As a caller, I want 1024 personas with unique ids and names, so that I can build trait-diverse panels | built: PersonaLibrary.cs, LAW-9 |
| M.LEGN-T97 | 2026-11-30 | feature | closed | As a caller, I want VoteWithPersonasAsync and VoteWithProfilesAsync to vote as sampled characters spread across providers without repeats, so that the panel holds many worldviews | built: LlmVotingService.cs, VoterFactory.cs |
| M.LEGN-T98 | 2026-11-30 | feature | closed | Five instruments administered in character and scored in code | built: Services/Psychometrics |
| M.LEGN-T99 | 2026-11-30 | feature | closed | As a researcher, I want OCEAN, HEXACO, MBTI-, Enneagram- and DISC-style profiles scored deterministically from in-character answers and saved per persona, so that persona traits are measured, not asserted | built: PsychometricScorer.cs, PersonaStore.cs, LAW-8 |
| M.LEGN-T100 | 2026-11-30 | feature | closed | As a researcher, I want votes analysed against voters' profiles, so that I can see how traits shape answers | built: PsychometricVoteAnalysis.cs |
| M.LEGN-T101 | 2026-11-30 | feature | closed | The same engine from the command line with no .NET host | built: MindAttic.Legion.Cli |
| M.LEGN-T102 | 2026-11-30 | feature | closed | Diagnostics, voting, persona and psychometrics commands | built: MindAttic.Legion.Cli |
| M.LEGN-T103 | 2026-11-30 | feature | closed | As an operator, I want health, ping, status, providers, models and tiers, so that I can see the panel's state from a terminal | built: LegionCli.cs, TiersCommand.cs |
| M.LEGN-T104 | 2026-11-30 | feature | closed | As a coding agent, I want vote, ask, poll and generate, so that I can get a panel decision without writing .NET | built: AskCommand.cs, PollCommand.cs, GenerateCommand.cs |
| M.LEGN-T105 | 2026-11-30 | feature | closed | As a researcher, I want personas, panel and psychometrics commands, so that I can build and score panels from a terminal | built: LegionCli.cs, PsychometricsCommand.cs |
| M.LEGN-T106 | 2026-11-30 | feature | closed | As a coding agent, I want legion.json found by walking up from the project directory, so that each repo sets its own panel defaults | built: Models/LegionConfig.cs, M.LEGN-T3 |
| M.LEGN-T107 | 2026-11-30 | feature | closed | Provider-reported token usage and host-priced cost | built: Usage/LegionUsage.cs (8064beb) |
| M.LEGN-T108 | 2026-11-30 | feature | closed | Token usage per call and a host-supplied price table | built: Usage/ |
| M.LEGN-T109 | 2026-11-30 | feature | closed | As a host app, I want provider-reported token usage sent to an IUsageSink through LegionUsage.Track, so that I can account for every call | built: Usage/LegionUsage.cs |
| M.LEGN-T110 | 2026-11-30 | feature | closed | As a host app, I want to supply an LlmPriceTable, so that usage turns into cost without Legion hard-coding prices | built: Usage/LlmUsage.cs |
| M.LEGN-T111 | 2026-11-30 | feature | closed | Drop-in package with DI wiring, a nuget.org lineage and a project page | built: ServiceCollectionExtensions.cs, nuget 26.0.0 |
| M.LEGN-T112 | 2026-11-30 | feature | closed | DI registration, nuget.org package and the brochure page | built |
| M.LEGN-T113 | 2026-11-30 | feature | closed | As a host app, I want AddLLMVoting and AddLegionClient, so that one line wires Legion into DI | built: ServiceCollectionExtensions.cs |
| M.LEGN-T114 | 2026-11-30 | feature | open | Legion 29, the finished library: every public surface proven offline, then polished, published and signed off | — |
| M.LEGN-T115 | 2026-11-30 | feature | open | Offline tests for the runtime-config resolver, document input and DI registration | — |
| M.LEGN-T116 | 2026-11-30 | feature | open | As a maintainer, I want LlmProviderRuntimeConfigurationResolver covered offline (id normalisation, overrides, defaults), so that a config change cannot silently reroute a provider | — |
| M.LEGN-T117 | 2026-11-30 | feature | open | As a maintainer, I want CallWithDocumentAsync and ExtractDocumentText covered offline (argument validation, wire shape per provider), so that document calls keep working | — |
| M.LEGN-T118 | 2026-11-30 | feature | open | As a maintainer, I want AddLLMVoting (config and factory) and AddLegionClient proven to resolve their services, so that a host's one-line wiring never breaks | — |
| M.LEGN-T119 | 2026-11-30 | feature | open | Offline tests for the psychometric assessor and the psychometrics command | — |
| M.LEGN-T120 | 2026-11-30 | feature | open | As a maintainer, I want LlmPsychometricAssessor.AssessAsync covered behind a fake handler (one call per instrument, scoring from answers), so that profiles stay correct without live keys | — |
| M.LEGN-T121 | 2026-11-30 | feature | open | As a maintainer, I want PsychometricsCommand covered against a temp --store (help, unknown subcommand, run and show), so that the CLI surface is proven | — |
| M.LEGN-T122 | 2026-11-30 | feature | open | Offline tests for legion.exe top-level dispatch | — |
| M.LEGN-T123 | 2026-11-30 | feature | open | As a maintainer, I want LegionCli dispatch covered (usage on no args, 1 on unknown command, exceptions mapped to exit codes), so that every command is reachable | — |
| M.LEGN-T124 | 2026-11-30 | feature | wont-do | Fit and finish, docs current and Legion 29 published: the finished library | MAT-T462: single-feature epic; its polish-and-release feature M.LEGN-T125 moved to M.LEGN-T114 |
| M.LEGN-T125 | 2026-11-30 | feature | open | Docs current, 29 on nuget.org and C:\LocalNuGet, owner sign-off | — |
| M.LEGN-T126 | 2026-11-30 | feature | open | As a consumer, I want docs/overview.md and BIBLE Sec. 6 to describe 29 exactly (providers, tiers, commands, verified state), so that what I read is what ships | — |
| M.LEGN-T127 | 2026-11-30 | feature | open | As a consumer, I want MindAttic.Legion 29.0.0 on nuget.org and C:\LocalNuGet with legion.exe 29 on R:\MindAttic\Apps, so that every repo can move to the finished library | — |
| M.LEGN-T128 | 2026-11-30 | feature | open | As the owner, I want to run legion health and a legion ask on 29 and see every trusted provider answer, so that the finished product is accepted (owner-only step) | — |
| M.LEGN-T129 | 2026-11-30 | feature | open | Legion resolves every provider key through Vault only and checks key health through Vault's probe instead of its own | — |
| M.LEGN-T130 | 2026-11-30 | feature | closed | Remove LegionClient's caller-supplied key-lookup override and any env/config fallback; MindAtticCredentialStore reads Vault only; fix Kimi base URL api.moonshot.cn -> api.moonshot.ai to match Vault | children done |
| M.LEGN-T131 | 2026-11-30 | feature | open | LlmHealthCheck.cs calls Vault's catalog-driven probe and verdicts (M.VALT-T207/T208) instead of its own per-provider checks | — |
| M.LEGN-T132 | 2026-11-30 | feature | open | When one key of a provider is rejected or rate limited, Legion moves to the next key Vault holds for that provider | — |
| M.LEGN-T133 | 2026-11-30 | feature | open | As an app, I want Legion to try my provider's other Vault keys when one fails, so that one dead key never stops my work | — |
| M.LEGN-T134 | 2026-11-30 | feature | open | A fake provider host apps can point Legion at, so their end-to-end tests run without spending | — |
| M.LEGN-T135 | 2026-11-30 | feature | open | As an app maintainer, I want Legion to answer from a scripted fake provider in tests, so that end-to-end runs cost nothing | — |
| M.LEGN-T136 | 2026-11-30 | feature | open | Generated speech, image and video, and calls from any language, all go through Legion with Vault credentials | — |
| M.LEGN-T137 | 2026-11-30 | feature | open | Legion calls speech, image and video generation providers through the same client and Vault keys as chat | — |
| M.LEGN-T138 | 2026-11-30 | feature | open | As an app, I want to generate speech, images and video through Legion, so that I keep no provider client of my own | — |
| M.LEGN-T139 | 2026-11-30 | feature | open | Programs that are not .NET call Legion through a local HTTP or command-line front | — |
| M.LEGN-T140 | 2026-11-30 | feature | open | As a device such as Claudia's Pi, I want to call Legion over the network, so that I hold no provider keys myself | — |
| M.LEGN-T141 | 2026-11-30 | feature | open | Docs current, Legion 30 published, owner sign-off | — |
| M.LEGN-T142 | 2026-11-30 | feature | open | As the owner, I want Legion 30 published with docs current, so that every app can move its media and device calls onto it | — |
| M.LEGN-T143 | 2026-11-30 | fix | closed | The pre-commit live LLM key check refuses docs-only commits while any trusted key is dead, so specs and charters can't land; skip it when every staged file is under docs/, Markdown or .githooks/, keep it for every code change | 7de466e |
| M.LEGN-T144 | 2026-11-30 | feature | open | A product sends a batch of prompts through Legion and gets each answer back in a JSON schema it names (a provider's batch API where there is one, else paced single calls) | — |
| M.LEGN-T145 | 2026-11-30 | feature | open | As a product (Brevity's DialogueSimplify, RTB-T294), I want to send many prompts with one system prompt and an output JSON schema through Legion and collect every answer, so that no product keeps its own provider client for bulk work | — |
| M.LEGN-T146 | 2026-12-01 | feature | closed | MindAtticCredentialStore reads Vault only: drop UseConfiguration/IConfiguration composite (ConfigurationKeySource/ConfigurationCredentialStore), drop LegionCli.BuildConfiguration (AddMindAtticVaultFiles+AddEnvironmentVariables), delete MindAtticCredentialStoreConfigurationTests and the UseConfiguration(null) call in LampKeyTests; keep the MINDATTIC_LLM_CREDENTIALS test-folder redirect as Vault's LlmCredentialStore still does | 0b9b7b2 |
| M.LEGN-T147 | 2026-12-02 | feature | open | Tool-use API: Anthropic streaming tool_use + OpenAI tool_calls through LegionClient, Vault keys (needed by PRS-T1415) | — |
| M.LEGN-T148 | 2026-12-02 | chore | open | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | — |
| M.LEGN-T149 | 2026-12-02 | chore | open | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | — |
| M.LEGN-T150 | 2026-12-02 | fix | open | Trusted-panel keys broken, blocking every code commit to MindAttic.Legion: claude 401 invalid x-api-key, openai 401 incorrect API key, deepseek 402 insufficient balance (found during M.LEGN-T26 live-call test); needs rotated/topped-up credentials, not a code fix | — |
| M.LEGN-T151 | 2026-12-03 | chore | open | Commit the uncommitted M.LEGN-T26 work: drop mistral from LlmProviderCatalog.DefaultIds with the matching SPEC/BIBLE LAW-5 text (MAT-T541) | — |
| M.LEGN-T152 | 2026-12-03 | chore | open | Commit the staged LlmHealthCheck change: ask the client (IsProviderConfigured) instead of the shared store for a key (MAT-T541) | — |
