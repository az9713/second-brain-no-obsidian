# Generative Media Tools (Dec 2026 catalog)

## Summary
This cluster holds 70 catalog items about tools and workflows that make images, video, voice, 3D models, animation and visual design with AI. Most items are videos (tutorials, demos, model comparisons); a smaller number are own-project repositories, personal test notes and two articles. Many items come from Higgsfield or are sponsored by Higgsfield, and many use Claude models (Opus 5.5, Fable 5.2) through MCP servers.

The recurring sub-topics are: the Higgsfield platform and its film pipelines (Soul 2.0, Seedance 2.5, MAGI-2, rented GPUs); Claude driving Blender, Three.js and Unreal for 3D scenes; video written as code (motion graphics, editing as code, HyperFrames); cost and time comparisons between Fable 5.2, Opus 5.5, Gemini 4 Neon and GPT-6.x models on creative builds; image and video model tests and prices; and design workflows that try to avoid generic AI output.

## Source-Backed Claims

### Higgsfield platform and AI film pipelines
- The Higgsfield co-founder says more than 40 million people use the platform, and that agencies charging $100,000 for a video face a platform price under $1,000 ([Nate Herk](../sources/2026-12-03-catalog-project-v3.md)).
- The same co-founder says the Higgsfield Global Film Festival gives away a million dollars and received 71,000 entries ([Nate Herk](../sources/2026-12-03-catalog-project-v3.md)).
- Two sources on the five-minute short Passport Rush say it took roughly three to four weeks with a core team of nine people ([Higgsfield Animation (Amina)](../sources/2026-12-03-catalog-collections-v2.md); [Higgsfield](../sources/2026-12-03-catalog-collections-v2.md)).
- Amina says Soul 2.0 was the main image model for characters, props and locations, with prompts written through Claude ([Higgsfield Animation (Amina)](../sources/2026-12-03-catalog-collections-v2.md)).
- The narrator says MAGI-2 is a 400 billion parameter model that makes 1080p video with sound, up to 30 seconds per generation, at $0.08 per second, and that it is exclusive to Higgsfield until open weights arrive ([Higgsfield](../sources/2026-12-03-catalog-collections-v2.md)).
- The narrator of the toothpaste commercial says it was made with three prompts, that with Soul Cinema one credit gives eight photos, and that the three character sheets cost three credits ([Higgsfield](../sources/2026-12-03-catalog-collections-v2.md)).
- Two sources advise drafting at 480p and finishing at 4K to save credits ([Higgsfield](../sources/2026-12-03-catalog-collections-v2.md); [Dan Kieft](../sources/2026-12-03-catalog-collections-v2.md)).
- Kieft says the quality of attached character, location and object assets matters more than prompt rewrites ([Dan Kieft](../sources/2026-12-03-catalog-collections-v2.md)).
- The own-project "Last Call" README says the budget was 1,023 credits, most shots got only 1 or 2 paid takes against a first plan of 4 takes per scene, and 2 scenes are missing ([az9713](../sources/2026-12-03-catalog-collections-v2.md)).

### Claude driving Blender, Three.js and other 3D tools
- Omi says one prompt produced a story, voices, 36 shots and 57 sound effects in 33 minutes, using about 1% of his weekly limit on Opus 5.5 at medium effort ([Omi](../sources/2026-12-03-catalog-collections-v2.md)).
- The description of Riley's film says 3,242 frames in 4K with Cycles would have taken over 30 hours on a MacBook Pro but took 54 minutes on rented Higgsfield GPUs ([Riley](../sources/2026-12-03-catalog-collections-v2.md)).
- Chase says a Blender shot would have taken over 2 hours on his RTX 5090, and 8 GPUs rented through the Higgsfield MCP finished it in 29 minutes for 295 credits ([Chase](../sources/2026-12-03-catalog-collections-v2.md)).
- A Riley Brown post shown in a video says Claude rented 10 GPUs on RunPod and rendered a 4K scene in 52 minutes for a total of $5.75 ([Brock Mesarich](../sources/2026-12-03-catalog-collections-v2.md)).
- A film-equipment modeler with about 10 years of experience says, after Fable 5.2 built a lens web app with an 11-blade iris and about 300k polygons, that he will basically never 3D model this type of equipment again ([fal](../sources/2026-12-03-catalog-collections-v2.md)).
- Brendan says the 90s coupe took Opus 5.5 40 minutes at about $6.70 and Fable 5.2 about 48 minutes at about $13.30, and that Fable 5.2 made a better running shoe in about 52 minutes against 30 ([Brendan](../sources/2026-12-03-catalog-collections-v2.md)).
- Kieft says Three.js is faster than Blender and probably costs less compute, and separately says Blender is used to control what the video generator produces, not to make the finished video ([Dan Kieft](../sources/2026-12-03-catalog-collections-v2.md)).
- The Chase AI description says Codex logs for a 3D-world build show 58 agent sessions, 1.43 billion tokens and about 8.7 hours of agent work ([Chase AI](../sources/2026-12-03-catalog-collections-v2.md)).
- The presenter says a 15-second Three.js explainer took about 12 minutes on Fable at high effort ([unnamed creator, "Claude 3D animations with Three.js"](../sources/2026-12-03-catalog-collections-v2.md)).

### Video and motion graphics written as code
- One video says coded videos render identically from the same code and have no time limit, unlike AI video models with limits of about 30 seconds, and that every film was rendered on a cloud machine with two processor cores and no graphics card ([unnamed creator, "Claude makes whole videos in code with Fable 5.2"](../sources/2026-12-03-catalog-collections-v2.md)).
- Brown says video editing is essentially code, because a Premiere Pro timeline is a text file of timestamps, keyframes and transitions ([Riley Brown](../sources/2026-12-03-catalog-collections-v2.md)).
- Brock says he has edited all his YouTube videos with Claude Opus 5.5 for the last month, with no timeline and no editing app ([Brock](../sources/2026-12-03-catalog-collections-v2.md)).
- Ben says to cut footage with Whisper large-v3-turbo word-level timestamps and to ask for 3 layout variations per storyboard frame ([Ben (Ben AI)](../sources/2026-12-03-catalog-collections-v2.md)).
- The AI Labs description says one person had an agent work on a single video for 12 hours and another said one video used 35% of their weekly limit ([AI Labs](../sources/2026-12-03-catalog-collections-v2.md)).
- The Code Bear description says 11 agents made 57 commits and over 300 automated tests on a 63,000-line JavaScript driving game between about 1 and 4 in the morning ([Code Bear](../sources/2026-12-03-catalog-collections-v2.md)).

### Model cost and time on creative builds
- Pat reports a detailed-guidance explainer cost $88.11 and 4h 24m on Opus, $11.20 and 1h 9m on Neon, and $8.35 and 45m on Sol ([Pat Simmons](../sources/2026-12-03-catalog-collections-v2.md)).
- Lipsky says Fable 5.2 costs about twice as much as Opus 5.5 ([Lipsky](../sources/2026-12-03-catalog-collections-v2.md)); Gostev cites $46 for one Fable 5.2 generation against $26 for Opus ([Peter Gostev (Arena)](../sources/2026-12-03-catalog-collections-v2.md)).
- Notes on an animation-skill tutorial say Opus 5.5 struggles with arms and legs when animating people and that Fable 5.2 handles them better ([unnamed creator, "Cinematic animations with Claude Code"](../sources/2026-12-03-catalog-collections-v2.md)).
- A Higgsfield-sponsored review says Gemini 4 Neon won 4, tied 6 and lost none in one-shot tests against Opus 5.5, while Opus still won the video editing test ([unnamed creator, "Gemini 4 Neon tested against Claude Opus 5.5"](../sources/2026-12-03-catalog-collections-v2.md)).

### Image and video model tests and prices
- The narrator says MiniMax H3 Light starts at 2.5 cents per second at 480p and 4 cents per second at 768p, and that a 2 minute 20 second local video took 2 hours 18 minutes on an RTX 5090 ([unnamed creator, AI news roundup](../sources/2026-12-03-catalog-project-v3.md)).
- Personal notes record $4.0401 for 24 MAI Image 2.7 images on fal, under 1 minute per generation, and judge the images too fake with poor character consistency ([own test notes](../sources/2026-12-03-catalog-project-v3.md)).
- Personal Veo 3 notes record that one prompt ignored the instruction that the pedals do not move and wasted 20 credits ([own test notes](../sources/2026-12-03-catalog-project-v3.md)).
- The presenter says a free local motion-capture app runs on 6 or 8 GB VRAM and outperforms all paid alternatives ([unnamed creator, "RGB mocap"](../sources/2026-12-03-catalog-project-v3.md)).

### Design workflows against generic output
- The AI Labs video says Katie Dill attributes similar AI designs to models giving the design most common in training data, and that a team of three can now do what took around 30 people ([AI Labs](../sources/2026-12-03-catalog-collections-v2.md)).
- Parrott says Arc took about a year of pre-production, and that at Anthropic the same exploration takes one to two days ([Peter Yang](../sources/2026-12-03-catalog-collections-v2.md)).
- AI Labs says its 99% test for Leon Lin's process landed near 66%, and that Lin gives the agent around 9 to 12 reference pictures ([AI Labs](../sources/2026-12-03-catalog-project-v3.md)).

## Interpretation
*Interpretation, not source claims.* The cost figures in this cluster vary by more than one order of magnitude for comparable work. On Pat Simmons' explainer, Opus cost $88.11 against $8.35 for Sol, about 10.5 times, and took 4h 24m against 45m, about 5.9 times. Fable 5.2 against Opus 5.5 comes out between 1.8 times ($46 against $26) and 2 times ($13.30 against $6.70) in the cited per-build numbers. Rented GPU rendering reduces wall-clock time by factors of about 4 (Chase, over 2 hours to 29 minutes) to more than 33 (Riley, over 30 hours to 54 minutes).

The production claims split into two groups. Single-prompt claims report minutes (Omi: 33 minutes, 36 shots). Team productions report weeks (Passport Rush: three to four weeks, nine people). The own-project and personal-test items (MAI Image 2.7, Veo 3, "Last Call") record failures and budget limits that the sponsored items do not report.

## Contradictions or Tensions
- Usage cost per video: Omi reports about 1% of a weekly limit for a full Blender short, while the AI Labs description reports one video that used 35% of a weekly limit and another that ran 12 hours.
- Clip length: the code-video source says AI video models have limits of about 30 seconds; Kieft advises against 30-second shots; MAGI-2 is described as reaching 30 seconds per generation. The sources agree on the limit but differ on whether to use it.
- Effort claims: "three prompts" (Higgsfield commercial) and "one prompt" (Omi) against three to four weeks with nine people (Passport Rush).
- Quality verdicts: promotional items describe consistent characters (Higgsfield Short Drama), while own MAI Image 2.7 notes judge character consistency "not good".
- Sponsorship: a large share of items are made or sponsored by Higgsfield, which is also the platform under evaluation.
- The MAGI item is filed as "MAGI-3_higgsfield" but the content names MAGI-2.

## Open Questions
- Which cost figures use API prices and which use plan quotas, and how do they compare on the same task?
- How much of the Fable 5.2 quality gain over Opus 5.5 holds on blind, non-sponsored tests?
- Does code-rendered video scale to live-action-style content, or only to motion graphics and 3D scenes?
- What is the real retake rate per usable shot in AI film pipelines, beyond the 1 to 2 takes in the "Last Call" budget?
- How well does Blender or Three.js previs control camera paths in Seedance 2.5 and MAGI-2 output?

## Sources
Evidence tier: **generated-summary** - inherited from the weakest underlying source. Most claims rest on LLM-generated summaries of videos; none were independently verified. Model-capability and benchmark claims date quickly.

- [project_v3 catalog](../sources/2026-12-03-catalog-project-v3.md)
- [collections_v2 catalog](../sources/2026-12-03-catalog-collections-v2.md)

Related concepts: [Model Releases and Benchmarks](model-releases-and-benchmarks.md), [Claude Code Practice](claude-code-practice.md), [Agent Harnesses and Software Factories](agent-harnesses-and-software-factories.md), [AI Stack Value Migration](ai-stack-value-migration.md)

## Last Updated
2026-12-03
