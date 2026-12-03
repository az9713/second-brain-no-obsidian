# AI Research and Training (Dec 2026 catalog)

## Summary
This cluster holds 30 catalog items about how models are built, trained and evaluated, and about research that AI systems now produce. The items are mostly videos (explainers, interviews, paper readings), with two articles (Raschka, Pachocki), two repositories and two notes.

The recurring sub-topics are: new architectures and inference methods (looped layers, Next-Concept Modeling, Memorilla, positional embeddings); training practice at small and medium scale (fine-tuning memory, Hugging Face Jobs, training on a microcontroller, decision models, distillation); the effect of the harness on evaluation results; agents that do research (idea basins, recursive harnesses, recursive self-improvement); and mathematical results attributed to AI models (the Riemann hypothesis, VP versus VNP, the matrix multiplication exponent).

## Source-Backed Claims

### Architectures and inference methods
- Bart says GLM-5.4 runs its middle 28 layers twice, giving 106 layer executions from 78 stored layers, and that Z.ai's looped 30B model scored 30 on AIME 2025 versus 19 for the standard model with about 10% more training compute ([Barty](../sources/2026-12-03-catalog-project-v3.md)).
- The Attention Span chapter titles state Next-Concept Modeling benchmarks show up to 31x faster generation, with five limitations audited ([Attention Span](../sources/2026-12-03-catalog-project-v3.md)).
- The creator says Memorilla with 512 documents (about 128,000 tokens) answered in 3.2 seconds with embedding versus 19.3 seconds for full context ([Better Stack](../sources/2026-12-03-catalog-project-v3.md)).
- The Memorilla summary says Stanford reports 0.74 versus 19.9 seconds, about 27 times faster, on its own 512-document benchmark ([Better Stack](../sources/2026-12-03-catalog-project-v3.md)).
- Raschka says GPT-2 adds a position vector to each token embedding, and the article covers how RoPE works and which methods recent open LLMs use ([Sebastian Raschka](../sources/2026-12-03-catalog-collections-v2.md)).
- Pachocki says GPT-3.5 had log-perplexity of about 0.99 and GPT-4 about 0.91 on OpenAI's main evaluation dataset ([Jakub Pachocki, OpenAI](../sources/2026-12-03-catalog-project-v3.md)).
- Pachocki says losses below 0.8 coincided with transformative capabilities in cybersecurity and mathematics ([Jakub Pachocki, OpenAI](../sources/2026-12-03-catalog-project-v3.md)).

### Training practice
- Sam says a full fine-tune with Adam in mixed precision needs roughly 16 bytes per parameter, about 430 GB for a 27B model, and LoRA trains under 1% of parameters ([Sam Witteveen](../sources/2026-12-03-catalog-project-v3.md)).
- The presenter says a 50-million-parameter model with 8 layers and embedding dimension 512 trains in 30 minutes for about $1 on an A100 with Hugging Face Jobs, against about 12 hours on his laptop ([Science etonnante (Hugging Face Jobs)](../sources/2026-12-03-catalog-collections-v2.md)).
- The ESP32-S3 README reports Demo 1 (80 Adam steps on 4,096 examples) takes 35.1 s on one core and 18.0 s on two cores, with 84.8% test accuracy ([ESP32-S3 training repo](../sources/2026-12-03-catalog-project-v3.md)).
- Max Kirkby says the best decision models came from alternating between scaling up data and correcting that data; the video description says bison-1 ranks #1 on the Artificial Analysis Decision Index ([Baseten](../sources/2026-12-03-catalog-project-v3.md)).
- The presenter says Krafton converted its own 30 billion parameter mixture-of-experts model into a 1.5B dense model ([unnamed creator, "Krafton's Raon-1 nano"](../sources/2026-12-03-catalog-project-v3.md)).
- Jeremy Berman uses a New York apartment price example (location, square footage, baths) to show a neural network learning a function ([Matt Berman](../sources/2026-12-03-catalog-project-v3.md)).
- Gaidon says his co-founders built diffusion policy, which in 2022 showed a robot could learn a task from examples, and that deployment data carries the most value ([Adrien Gaidon interview](../sources/2026-12-03-catalog-project-v3.md)).
- The introduction to the Fei-Fei Li interview says ImageNet holds more than 14 million human-labeled images and that a network trained on it achieved a breakthrough in 2012 ([Walter Isaacson](../sources/2026-12-03-catalog-project-v3.md)).

### Harness effects on evaluation
- The Turing Post episode says identical weights reversed rankings by 38 points across harnesses, and reversing observation field order dropped accuracy from 85.0% to 19.2% ([Turing Post (Ksenia Se)](../sources/2026-12-03-catalog-project-v3.md)).
- The same episode cites NTU Singapore researchers running more than 6,000 trials across 66 model and harness pairings on Terminal Bench 4 ([Turing Post (Ksenia Se)](../sources/2026-12-03-catalog-project-v3.md)).
- Chi says a 9B reward model trained on interaction traces outperforms frontier LLM judges on preference evaluation, and that interaction as a judge beats code agent as a judge by about 8% on broken requirements ([Wayne Chi](../sources/2026-12-03-catalog-project-v3.md)).
- The summary reports Anthropic's database benchmark mean reward for Opus 5.5 rose from 0.655 to 0.838 with memory ([Ben](../sources/2026-12-03-catalog-collections-v2.md)).

### Agents that do research
- The summary says 8 Microsoft Research runs of the same agent on one task ended with best scores from 68.3 to 100.0 ([Hugging Face research team](../sources/2026-12-03-catalog-project-v3.md)).
- The summary says fork-and-flush scored a normalized mean of 0.78 against 0.47 for single-run and 0.54 for best-of-4 across 13 tasks ([Hugging Face research team](../sources/2026-12-03-catalog-project-v3.md)).
- The recursive-harness video says the harness starts with only bash, read and write tools, and the agent wrote and unit-tested its own Chrome screenshot tool on its first web app ([Prompt Engineering](../sources/2026-12-03-catalog-collections-v2.md)).
- The summary says the hidden grader zone stays immutable so the agent cannot weaken its own checks ([Prompt Engineering](../sources/2026-12-03-catalog-collections-v2.md)).
- Shen says about 85% of scientists' ChatGPT usage is writing, reading literature, coding or data/theoretical analysis, and about two-thirds use it for research ideation ([Carl Shen (OpenAI economic research)](../sources/2026-12-03-catalog-project-v3.md)).

### Mathematical results attributed to AI models
- The video says Levent Alpoge announced on 20 November 2026 a proof of the Riemann Hypothesis developed with Claude, formalized in about seventeen million lines of Lean and accepted by two independent kernels ([unnamed creator, "From Chebyshev to Riemann"](../sources/2026-12-03-catalog-collections-v2.md)).
- Maynard says that in his judgment the proof is correct, and that he has not yet understood the full argument ([Numberphile](../sources/2026-12-03-catalog-project-v3.md)).
- The reconstruction README says the human-readable reconstruction is not yet complete ([Jimmie Adriazola](../sources/2026-12-03-catalog-collections-v2.md)).
- The narrator says both VP versus VNP papers were written by models at Anthropic and OpenAI and each comes with a Lean formalization ([Dirac](../sources/2026-12-03-catalog-project-v3.md)).
- The tensor primer says OpenAI posted an unrefereed preprint on 24 November 2026 attributed to an internal model, and that a companion paper claims the matrix multiplication exponent is 9/4 ([unnamed creator, tensor primer](../sources/2026-12-03-catalog-project-v3.md)).
- Alexander says formalization has flipped in 2026: proving is now easy and translating the statement into Lean is the hard part ([Dr. Samuel Allen Alexander](../sources/2026-12-03-catalog-project-v3.md)).
- The speaker in one talk says AI is now better than mathematicians at doing math, though not yet a replacement, and says AI solved Navier-Stokes ([unnamed speaker, "Talk on AI entering mathematics"](../sources/2026-12-03-catalog-project-v3.md)).

## Interpretation
*Interpretation, not source claims.* Three items report measurement spreads that are as large as the model differences people usually report. The same weights moved 38 points across harnesses; one field-order change moved accuracy from 85.0% to 19.2%, a drop of 65.8 points; 8 runs of one agent on one task ended between 68.3 and 100.0. A single benchmark run in this catalog therefore carries a variance that can exceed the gap between two frontier models.

The training items run from a microcontroller demo that trains in 18.0 s on two cores, through a 50-million-parameter model at about $1 on one A100, to a 27B full fine-tune that needs about 430 GB of memory. The research-agent items describe methods to keep agents from narrowing their search (fork-and-flush: 0.78 against 0.47) and from changing their own checks (an immutable grader zone). The mathematics items report results that machines checked (Lean kernels) before humans understood them (Maynard).

## Contradictions or Tensions
- Memorilla speed-up: the creator measured 3.2 against 19.3 seconds (about 6 times), while Stanford reports 0.74 against 19.9 seconds (about 27 times).
- Next-Concept Modeling: the paper reports up to 31x faster generation, while the same episode audits five limitations that viral claims left out.
- Proof status: Lean kernels accepted the Riemann Hypothesis development and Maynard judges it correct, but the human-readable reconstruction is incomplete and Maynard has not understood the full argument.
- Navier-Stokes: one speaker says AI solved it; no other item in this cluster reports that result.
- Perplexity as a shared metric (Pachocki) against the harness results, which show that task scores move without any change to pretraining loss.

## Open Questions
- Does a log-perplexity below 0.8 predict capability across developers, or only within OpenAI's evaluation dataset?
- How many runs and harness settings does a benchmark need before a ranking is stable?
- Do looped layers and concept-level generation keep their gains at frontier scale?
- How will credit and review work for proofs that machines verify before humans understand them?
- Which claimed AI results (Navier-Stokes, omega = 9/4) have independent verification?

## Sources
Evidence tier: **generated-summary** - inherited from the weakest underlying source. Most claims rest on LLM-generated summaries of videos; none were independently verified. Model-capability and benchmark claims date quickly.

- [project_v3 catalog](../sources/2026-12-03-catalog-project-v3.md)
- [collections_v2 catalog](../sources/2026-12-03-catalog-collections-v2.md)

Related concepts: [Mathematics and Science](mathematics-and-science.md), [Local and Open Models](local-and-open-models.md), [Model Releases and Benchmarks](model-releases-and-benchmarks.md), [Agent Harnesses and Software Factories](agent-harnesses-and-software-factories.md), [Verification as Bottleneck](verification-as-bottleneck.md)

## Last Updated
2026-12-03
