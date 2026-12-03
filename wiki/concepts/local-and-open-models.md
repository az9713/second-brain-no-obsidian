# Local and Open Models (Dec 2026 catalog)

## Summary
This cluster holds 27 catalog entries (26 distinct items; the muse-homelink-repurposed repository appears twice) about open-weight models and running models on local hardware. Most items are videos from a small number of creators (Sam Witteveen, Kai, Barty, Better Stack, Chase AI), plus one podcast summary and one own-project repository.

The recurring sub-topics are: the cost of local hardware against hosted inference; looped transformer architectures (GLM-5.4, SenseNova Loop-9B); the new open-weight frontier models (Amazon Ergo 1.0, Qwen4-Max, Kimi K3.1 Pro); fine-tuning, adapters and distillation on local machines; security and uncensored models; and beginner tooling (LM Studio, Ollama).

## Source-Backed Claims

### Local hardware economics
- Kai says two 512GB Mac Studios cost $44,598 and about $20.40 per million output tokens over three years, against $4.25 hosted ([Kai](../sources/2026-12-03-catalog-project-v3.md)).
- Kai cites Apple's MLX benchmark of 24.99 output tokens per second locally on two Macs versus 180 hosted ([Kai](../sources/2026-12-03-catalog-project-v3.md)).
- Kai says the last 256GB step on the 512GB Mac Studio costs $11,500 and about 70% of the $22,299 price is memory ([Kai](../sources/2026-12-03-catalog-project-v3.md)).
- The ZGX Fury summary says the machine has 252 GB of GPU HBM at 7.1 TB/s plus 496 GB of CPU-attached memory at 396 GB/s ([Sam Witteveen](../sources/2026-12-03-catalog-project-v3.md)).
- Witteveen reports about 225 tokens/s for GLM 5.3 Flash with one user and just under 80 tokens/s each with 16 users, on 8,000-token prompts ([Sam Witteveen](../sources/2026-12-03-catalog-project-v3.md)).
- Dan bets that an Opus 5.5-level model will run on one prosumer machine costing under $25,000 by year-end ([IndyDevDan](../sources/2026-12-03-catalog-project-v3.md)).
- The summary says Doshi expects roughly 30x cost reductions on many tasks by moving to cheaper open models once the user has their own evals ([Riley Brown](../sources/2026-12-03-catalog-project-v3.md)).

### Looped transformer architectures
- Bart says GLM-5.4 runs the first 26 layers once, the middle 28 twice and the last 24 once, giving 106 layer executions from 78 stored layers ([Barty](../sources/2026-12-03-catalog-project-v3.md)).
- Bart reports Z.ai's looped 30B model scored 30 on AIME 2025 versus 19 for the standard model, using about 10% more training compute ([Barty](../sources/2026-12-03-catalog-project-v3.md)).
- The summary says SenseNova Loop-9B runs its middle 24 decoder layers twice, giving 56 layer executions from 32 stored layers ([Sam Witteveen](../sources/2026-12-03-catalog-project-v3.md)).
- SenseTime reports GAIA rose from 37.86 to 69.90 and Terminal-Bench 2.1 from 40.45 to 59.55 between preview and release ([Sam Witteveen](../sources/2026-12-03-catalog-project-v3.md)).

### Open-weight frontier models
- Two sources describe Amazon Ergo as a 1.1T mixture-of-experts model with 55B active parameters at $1 input and $3 output per million tokens; the Better Stack summary adds a 1M token context ([Chase AI](../sources/2026-12-03-catalog-collections-v2.md); [Better Stack](../sources/2026-12-03-catalog-collections-v2.md)).
- Chase says Ergo scored 34.9% on 512K-token eight-needle retrieval against 0% for Kimi K3.1 Pro, and 19.0% versus 15.4% at 750K ([Chase AI](../sources/2026-12-03-catalog-collections-v2.md)).
- AWS says Ergo generates 400 output tokens per second on Amazon Bedrock and costs less per task than other leading open-weight models on real-world software tasks ([Amazon Web Services](../sources/2026-12-03-catalog-collections-v2.md)).
- The AI Coding summary reports a provisional rank of #23 for Ergo on an incomplete suite, a longest run of 43 minutes and about $10 total API cost ([AI Coding](../sources/2026-12-03-catalog-collections-v2.md)).
- Lambert says Ergo, of roughly a trillion parameters, scores around 38 on Artificial Analysis and sits about six months behind the closed frontier; the hosts' 2027 baseline keeps that six-month gap, with US open models moving ahead of Chinese ones ([Nathan Lambert and Florian Brand (Interconnects)](../sources/2026-12-03-catalog-collections-v2.md)).
- The Better Stack narrator says Qwen4-Max has a one-million-token context window and that Alibaba's chart shows it edging out Opus 5.5 and GPT 6.1 on agent coding ([Better Stack](../sources/2026-12-03-catalog-project-v3.md)).
- Gostev says Qwen4-Max games were dramatically inferior to Fable and Opus, including mixed-up left and right controls ([Peter Gostev (Arena)](../sources/2026-12-03-catalog-project-v3.md)).

### Fine-tuning, adapters and distillation
- Sam says a full fine-tune with Adam in mixed precision needs roughly 16 bytes per parameter, about 430 GB for a 27B model, while the bfloat16 27B model is about 54 GB and LoRA trains under 1% of parameters ([Sam Witteveen](../sources/2026-12-03-catalog-project-v3.md)).
- Witteveen says Hugging Face showed the same Qwen 27B weights scoring 62% under one harness and 33% under another ([Sam Witteveen](../sources/2026-12-03-catalog-project-v3.md)).
- He says that on the hardest SWE-bench Pro tasks under the PyHarness, a harness adapter took the score from 40% to 64%, with fewer tokens ([Sam Witteveen](../sources/2026-12-03-catalog-project-v3.md)).
- The presenter says Krafton converted its own 30 billion parameter mixture-of-experts model into a 1.5B dense model and ships on-device-model NPCs (SmartZOI) ([unnamed creator, "Krafton's Raon-1 nano"](../sources/2026-12-03-catalog-project-v3.md)).
- Witteveen says Artificial Analysis reported Inkling 2 Mini needed 161 million output tokens for its index against a class median of about 93 million ([Sam Witteveen](../sources/2026-12-03-catalog-project-v3.md)).
- The creator says Stanford's Memorilla, with 512 documents (about 128,000 tokens), answered in 3.2 seconds with embedding versus 19.3 seconds for full context; Stanford reports 0.74 versus 19.9 seconds, about 27 times faster ([Better Stack](../sources/2026-12-03-catalog-project-v3.md)).

### Security and uncensored models
- The video says MalSpark scanned 3 million public Hugging Face model repositories and found only five malicious downloads ([JeredBlu](../sources/2026-12-03-catalog-project-v3.md)).
- The video says the campaign affects only Windows and appends a remote access trojan after the last tensor in the GGUF file, where regular scanners stop looking ([JeredBlu](../sources/2026-12-03-catalog-project-v3.md)).
- The video cites a test of eight uncensored Qwen 3.8 27B builds on HarmBench where the best refused 2 of 400 requests but 38% of answers never finished thinking ([unnamed creator, "Best uncensored local AI model for your GPU"](../sources/2026-12-03-catalog-project-v3.md)).

### Local tooling
- The same video says Ollama gives cards under 24 GB only 4,096 tokens of context by default and advises OLLAMA_CONTEXT_LENGTH of at least 16000 ([unnamed creator, "Best uncensored local AI model for your GPU"](../sources/2026-12-03-catalog-project-v3.md)).
- Kai says Ollama 0.40.16 cut Qwen3.8 Flash Next's memory use by about 27 GB on Apple silicon ([Kai](../sources/2026-12-03-catalog-project-v3.md)).
- The presenter says LM Studio is free, needs no sign-up, and shows a green or red box telling whether a model fits your hardware ([Barty Bart](../sources/2026-12-03-catalog-project-v3.md)).
- The own-project README says two local Ollama models took 11.4 s to 17.8 s per puzzle, median 14.2 s over 8 rounds, and Muse judged 2 of 3 rounds through the Home Link ([own project, muse-homelink-repurposed](../sources/2026-12-03-catalog-collections-v2.md)).

## Interpretation
*Interpretation, not source claims.* Kai's numbers put local inference of a 1TB model at about 4.8 times the hosted cost per million output tokens ($20.40 against $4.25) and about 7.2 times slower (24.99 against 180 tokens per second). Dan's bet of an Opus 5.5-level model on a machine under $25,000 would need about 56% of the $44,598 two-Mac setup Kai prices. On these figures, local inference in this catalog is justified by privacy, control or offline use, not by cost per token.

The harness results (62% against 33% for the same weights, 40% to 64% with an adapter) show score changes of 24 to 29 points without any change to the base weights. A comparison of open and closed models that does not fix the harness can therefore move by more than 20 points for reasons unrelated to the model.

## Contradictions or Tensions
- Cost: Doshi expects roughly 30x cost reductions from open models, while Kai finds local ownership of a 1TB model about 4.8 times more expensive per output token than hosted inference. The two claims appear to compare different things (cheaper open models against paid closed models, and local hardware against hosted inference).
- Ergo: AWS says it costs less per task and finishes faster than other leading open-weight models; the AI Coding review reports unstable run times, about $10 total API cost and 8.5 minutes against 3 to 4 minutes for other models on one test.
- Qwen4-Max: Alibaba's chart, as narrated, edges out Opus 5.5 on agent coding; Gostev reports games dramatically inferior to Fable and Opus.
- Memorilla speed-up: the creator measured 3.2 against 19.3 seconds (about 6 times), while Stanford reports 0.74 against 19.9 seconds (about 27 times).
- Malware risk: five malicious downloads in 3 million repositories is a low count, but the method hides the payload where regular scanners stop looking.

## Open Questions
- Do looped models (GLM-5.4, SenseNova Loop-9B) keep their gains at the sizes people run locally, and at what inference-speed cost for 106 against 78 layer executions?
- How much of an open model's benchmark score depends on the harness it is tested in?
- Will a machine under $25,000 run an Opus 5.5-level model by the end of 2027, as Dan bets?
- How should users check GGUF files beyond the last tensor before they load them?
- Does the six-month gap between closed and open models hold through 2027?

## Sources
Evidence tier: **generated-summary** - inherited from the weakest underlying source. Most claims rest on LLM-generated summaries of videos; none were independently verified. Model-capability and benchmark claims date quickly.

- [project_v3 catalog](../sources/2026-12-03-catalog-project-v3.md)
- [collections_v2 catalog](../sources/2026-12-03-catalog-collections-v2.md)

Related concepts: [Model Releases and Benchmarks](model-releases-and-benchmarks.md), [AI Research and Training](ai-research-and-training.md), [Agent Harnesses and Software Factories](agent-harnesses-and-software-factories.md), [AI Stack Value Migration](ai-stack-value-migration.md)

## Last Updated
2026-12-03
