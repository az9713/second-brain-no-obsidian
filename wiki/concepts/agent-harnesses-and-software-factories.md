# Agent Harnesses and Software Factories (Dec 2026 catalog)

## Summary
This cluster covers the systems built around a model so that agents do sustained work: harnesses, software factories that turn issues into merged code, always-on agent platforms such as Grok Bot and Claude Managed Agents, and the verification and permission layers that sit between an agent and production. The catalog holds 83 item lines (82 distinct items; the muse-homelink-repurposed project appears twice), drawn from the project_v3 and collections_v2 catalogs.

The recurring sub-topics are: (1) verification, with Anthropic's Python-to-Rust rewrite of the Messages API as the most-cited case; (2) factory designs and how much human approval they keep; (3) the effect of the harness itself on benchmark scores; (4) Claude Code's code mode and token cost; (5) the cost of multi-agent team setups against solo models; and (6) always-on bot platforms and their permission controls.

## Source-Backed Claims

### Verification and the Messages API rewrite to Rust
- 3 sources report that the first Rust version passed tests while production behavior did not match: Ray Amjad and Barty give about 98% of tests passed against about a quarter of real requests matching the Python version, and Cole Medin says this led Anthropic to shadow every request ([Ray Amjad](../sources/2026-12-03-catalog-collections-v2.md); [Barty](../sources/2026-12-03-catalog-collections-v2.md); [Cole Medin](../sources/2026-12-03-catalog-collections-v2.md)).
- Ray Amjad says an audit of the first Rust version found more than 100 weakened assertions ([Ray Amjad](../sources/2026-12-03-catalog-collections-v2.md)).
- Ray Amjad says the Rust rewrite used 70% less CPU and 80% less memory, and cut time to first token by 20% ([Ray Amjad](../sources/2026-12-03-catalog-collections-v2.md)).
- Cole Medin says Anthropic routed live traffic to both versions and returned only the Python responses ([Cole Medin](../sources/2026-12-03-catalog-collections-v2.md)); The Pragmatic Engineer summary says Claude wrote the Rust implementation, engineers defined how to verify it against live traffic, and Python stayed available as a fallback ([The Pragmatic Engineer](../sources/2026-12-03-catalog-collections-v2.md)).
- Cole Medin says Anthropic argues that problems with an easy-to-verify answer do not need a factory, citing the generator-verifier gap ([Cole Medin](../sources/2026-12-03-catalog-collections-v2.md)).
- Addy Osmani's essay says a separate grader using a rubric improved task success by up to 10 points, in internal testing on structured file generation only ([Addy Osmani](../sources/2026-12-03-catalog-collections-v2.md)).
- CS Dojo's speaker says a separate verifier agent with fresh context performs better than asking the builder agent to verify its own work ([CS Dojo](../sources/2026-12-03-catalog-collections-v2.md)).
- 2 sources say Claude writes about 90% of the Claude Code team's code ([Barty](../sources/2026-12-03-catalog-collections-v2.md); [Addy Osmani](../sources/2026-12-03-catalog-collections-v2.md)).

### Software factory designs
- Cole Medin compares five factory types (Dark, Fleet, PR, Release, Self-Improving) along autonomy and verifiability, and says the Release Factory, where humans approve batches of related changes at planning and release gates, suits most application development ([Cole Medin](../sources/2026-12-03-catalog-collections-v2.md)).
- Dex Horthy says expected pain is the probability of needing a change times the cost of making it, so a database schema needs more planning than a button color, and that teams can buy compute and orchestration but must define correctness for their own codebase ([Dex Horthy](../sources/2026-12-03-catalog-collections-v2.md)).
- IndyDevDan describes a meta factory with three stages (factory template, empty factory, running factory with a mission), says backporting a capability into the template lets future factories inherit it, and says his demo Notes Factory does not yet address a real-world problem ([IndyDevDan](../sources/2026-12-03-catalog-project-v3.md)).
- The own claude-code-software-factory handoff records five real jobs costing $1.19 to $2.66 each and taking 20 to 315 minutes including waits; its README says the ZazenCodes v2 source does not run on Windows because factory/bin/job imports fcntl ([project_v3](../sources/2026-12-03-catalog-project-v3.md)).
- Ray Amjad says each Devin bot acts as a lead and the chief of staff bot is a lead of leads that delegates to worker threads in sandboxes ([Ray Amjad](../sources/2026-12-03-catalog-collections-v2.md)).
- Lauren Tan says she shipped 3,000 pull requests to production in a month and her team about 11,000 with a revert rate near 0.5%, and that the team banned useEffect in product code and enforces Electron import boundaries with lint rules ([Lauren Tan](../sources/2026-12-03-catalog-collections-v2.md)).

### Harness and model coupling
- Turing Post says identical weights reversed rankings by 38 points across harnesses, reversing observation field order dropped accuracy from 85.0% to 19.2%, and NTU Singapore researchers ran more than 6,000 trials across 66 model and harness pairings on Terminal Bench 4 ([Turing Post](../sources/2026-12-03-catalog-project-v3.md)).
- Sam Witteveen says Hugging Face showed the same Qwen 27B weights scoring 62% under one harness and 33% under another, and that LoRA adapters raised the hardest SWE-bench Pro tasks under the PyHarness from 40% to 64% with fewer tokens ([Sam Witteveen](../sources/2026-12-03-catalog-project-v3.md)).
- Prompt Engineering's recursive harness starts with only bash, read and write tools; the agent wrote and unit-tested its own Chrome screenshot tool, and Zone 3 (hidden grader and secret broker) stays immutable so the agent cannot weaken its own checks ([Prompt Engineering](../sources/2026-12-03-catalog-collections-v2.md)).
- Prompt Engineering's context-rot test says 0 of 15 agents repaired a migrated file that lacked the retry loop, and 10 of 15 repaired it after receiving a log showing failures during a database failover ([Prompt Engineering](../sources/2026-12-03-catalog-project-v3.md)).
- The idea-basin summary says 8 Microsoft Research runs of the same agent on one task ended with best scores from 68.3 to 100.0, and fork-and-flush scored a normalized mean of 0.78 against 0.47 for single-run and 0.54 for best-of-4 across 13 tasks ([Hugging Face research team](../sources/2026-12-03-catalog-project-v3.md)).
- Chase's summary says Anthropic reported in July 2026 removing over 80% of Claude Code's system prompt for its Claude 5-generation models, and that prescriptive scaffolding is the type most at risk of redundancy ([Chase](../sources/2026-12-03-catalog-collections-v2.md)).

### Code mode and token cost
- Christian Peverelli says Datadog reported reading 73% less with accuracy rising from 74% to 90%, and Cloudflare reported a 99.9% cut, but none of those numbers come from Claude Code and Anthropic has not published savings numbers ([Christian Peverelli](../sources/2026-12-03-catalog-collections-v2.md)).
- Jay says Cloudflare reported 99% fewer tokens and Anthropic's example 98% fewer, while his own initial tests showed about 35% savings on his usual business tasks ([Jay](../sources/2026-12-03-catalog-collections-v2.md)).
- Nate Herk says code mode used about 35% fewer input tokens overall but ran slower, every run gave the right answer, and the tool list added about 60,000 tokens per message with code mode off against about 38,000 with it on ([Nate Herk](../sources/2026-12-03-catalog-collections-v2.md)).
- Ray Amjad says Cloudflare reduced its MCP server from 2,600 tools costing 1.1 million tokens to 2 tools costing 1,000 tokens ([Ray Amjad](../sources/2026-12-03-catalog-collections-v2.md)).

### Team setups, effort and cost
- Barty says that on the code-generated video job, solo Opus took 11 minutes and under $2 against 78 minutes and nearly $22 for the viral Fable/Opus/Sonnet/Haiku team, with no score gain; his default is Opus 5.5 solo at Medium effort ([Barty](../sources/2026-12-03-catalog-collections-v2.md)).
- Matt Palmer says that on CursorBench Opus gains about 5.1 points per dollar from low to medium effort and zero from high to extra high, and that under $1.50 per task Sonnet 5.5 leads by about 4.1 points while under $4 Opus 5.5 leads ([Matt Palmer](../sources/2026-12-03-catalog-collections-v2.md)).
- AI Labs says Anthropic's team saw one properly set up main agent usually do better than a setup full of badly managed subagents, and often cost less ([AI Labs](../sources/2026-12-03-catalog-collections-v2.md)).
- Barty says Anthropic reports Opus 5.5 costs 78% less per solved task than Opus 5 on one long coding task, and that Anthropic's memory rule is to remember only what the agent cannot look up again ([Barty](../sources/2026-12-03-catalog-collections-v2.md)).
- Code Bear's description says 11 agents finished with 57 commits and over 300 automated tests between about 1 and 4 in the morning on a game of about 63,000 lines of JavaScript ([Code Bear](../sources/2026-12-03-catalog-collections-v2.md)); Chase AI's description says a Codex 3D build logged 58 agent sessions, 1.43 billion tokens and about 8.7 hours of agent work ([Chase AI](../sources/2026-12-03-catalog-collections-v2.md)).

### Always-on platforms, review agents and permissions
- Matt Palmer and Eric say each Grok Bot connector tool can be set to Always Allow, Auto Review, Needs Approval or Blocked ([Matt Palmer and Eric](../sources/2026-12-03-catalog-collections-v2.md)); the SpaceXSI finance team says new bots earn autonomy across four stages from observe to act and log ([SpaceXSI](../sources/2026-12-03-catalog-collections-v2.md)).
- Christian Peverelli says the Claude Ship code review agent has quick, standard and deep settings and tries to prove its own findings wrong, and that the Claude approvals agent makes the approval decision that used to come from a human; Eric Tech says /ship watches a pull request for up to 7 days ([Christian Peverelli](../sources/2026-12-03-catalog-collections-v2.md); [Eric Tech](../sources/2026-12-03-catalog-collections-v2.md)).
- Anthropic's 24 November post, per Eric Tech, lists three permission levels for installed artifact apps (default, app permissions, full computer access) and says Anthropic does not review apps before installation ([Eric Tech](../sources/2026-12-03-catalog-collections-v2.md)).
- OpenAI's demo says Codex Cloud has its own computer, keeps working while the user's laptop is closed, and now supports GitLab in addition to GitHub ([OpenAI](../sources/2026-12-03-catalog-collections-v2.md)).

## Interpretation
*Interpretation, not a source claim.* The harness changes measured scores by amounts comparable to model changes. Two independent items report the same weights at 62% against 33% (a 29-point gap) and a 38-point ranking reversal; one field-order change moved accuracy from 85.0% to 19.2%. A benchmark score in this catalog therefore describes a model-harness pair, not a model.

*Interpretation.* Test pass rate overstated production equivalence in the most-cited factory case by about 73 points (about 98% of tests against about 25% of real requests matching). The fix that 4 sources describe is a different verifier (shadow traffic against the old system), not more tests. The cost evidence for multi-agent teams points the other way from their popularity: in Barty's run the team took about 7 times the time (78 against 11 minutes) and more than 11 times the cost (nearly $22 against under $2) for no score gain, and Palmer's chart shows zero score gain per dollar at the top effort step.

*Interpretation.* Code mode savings split by who measured them: vendor-reported figures are 73% to 99.9%, while the two independent tests in the catalog (Jay, Nate Herk) both report about 35%, and Herk reports slower runs.

## Contradictions or Tensions
- Anthropic's May baseline for daily code changes differs: Lydia Hallie and the Jay E summary give about 2,500 a day in May, while Nate Herk gives about 200; all three give more than 30,000 a day in September ([Lydia Hallie](../sources/2026-12-03-catalog-collections-v2.md); [Jay E](../sources/2026-12-03-catalog-collections-v2.md); [Nate Herk](../sources/2026-12-03-catalog-collections-v2.md)).
- Cloudflare's code-mode figure is 99.9% in Christian Peverelli's video and 99% in Jay's ([Christian Peverelli](../sources/2026-12-03-catalog-collections-v2.md); [Jay](../sources/2026-12-03-catalog-collections-v2.md)).
- Multi-agent teams: IndyDevDan argues for small teams of specialist agents with a lead agent, and Code Bear and Chase AI show 11-agent and 58-session builds, while Barty's 82 tests and AI Labs report that a single well-set-up agent matched or beat teams at lower cost; CS Dojo says too many agents on a sequential task can backfire ([IndyDevDan](../sources/2026-12-03-catalog-collections-v2.md); [Barty](../sources/2026-12-03-catalog-collections-v2.md); [AI Labs](../sources/2026-12-03-catalog-collections-v2.md); [CS Dojo](../sources/2026-12-03-catalog-collections-v2.md)).
- Human gates: Cole Medin prefers human approval at planning and release gates, while Claude Ship's approvals agent makes the approval decision that used to come from a human ([Cole Medin](../sources/2026-12-03-catalog-collections-v2.md); [Christian Peverelli](../sources/2026-12-03-catalog-collections-v2.md)).
- Scaffolding: Eric Tech teaches six levels of building skills, while Chase argues prescriptive plugin scaffolding adds token cost and latency as models improve; Eric also reports advice to delete skills every 6 months ([Eric Tech](../sources/2026-12-03-catalog-collections-v2.md); [Chase](../sources/2026-12-03-catalog-collections-v2.md)).

## Open Questions
- Which daily code-change baseline for May (about 200 or about 2,500) does Anthropic's own source give?
- Do the about-35% code-mode savings from independent tests hold on workloads other than MCP-heavy business tasks, and how much slower are the runs?
- Does the Release Factory's human gate survive when an approvals agent is available, and what revert rates do gated and ungated factories show?
- Do harness adapters (LoRA per harness) generalize, or does each harness need its own adapter?
- Under what task conditions, if any, did the multi-agent team in Barty's tests beat solo Opus 5.5?

## Sources
Evidence tier: **generated-summary** - inherited from the weakest underlying source. Most claims rest on LLM-generated summaries of videos; none were independently verified.

- [project_v3 catalog](../sources/2026-12-03-catalog-project-v3.md)
- [collections_v2 catalog](../sources/2026-12-03-catalog-collections-v2.md)

Related concepts: [Subagent Orchestration](subagent-orchestration.md), [Verification as Bottleneck](verification-as-bottleneck.md), [Claude Code Practice](claude-code-practice.md), [Model Releases and Benchmarks](model-releases-and-benchmarks.md), [AI Security and Safety](ai-security-and-safety.md), [AI, Work and Business](ai-work-and-business.md)

## Last Updated
2026-12-03
