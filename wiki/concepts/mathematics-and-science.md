# Mathematics and Science (Dec 2026 catalog)

## Summary
This cluster holds 37 catalog items about mathematics, science and the hardware and industry behind them. The largest group covers mathematical results attributed to AI models in November 2026: a Lean-formalized proof of the Riemann hypothesis, proofs that VP differs from VNP, a claimed matrix multiplication exponent of 9/4, and Anthropic's lattice cryptography papers. A second group is own-project study notes for NPTEL university courses. A third group covers compute hardware and the AI chip industry.

The items are a mix of explainer videos (Dr. Samuel Allen Alexander, Dirac, Numberphile, Better Stack), articles, repositories and handoff notes. One item (the invariant subspace problem counterexample) is a link only, with no claim.

## Source-Backed Claims

### The Riemann hypothesis proof
- The video says Levent Alpoge announced on 20 November 2026 a proof of the Riemann Hypothesis and Dirichlet L-function generalization developed with Claude and formalized in Lean ([unnamed creator, "From Chebyshev to Riemann"](../sources/2026-12-03-catalog-collections-v2.md)).
- Two sources put the Lean development at about 17 million lines; the video adds that Lean's kernel and a second independent kernel accepted it ([unnamed creator, "From Chebyshev to Riemann"](../sources/2026-12-03-catalog-collections-v2.md); [unnamed creator, "The journey to the AHA step"](../sources/2026-12-03-catalog-collections-v2.md)).
- The reconstruction README says Alpoge released the Lean archive on 20 November 2026 and the Lean and Mathlib communities certified the statement and proof on 21 November 2026 ([Jimmie Adriazola](../sources/2026-12-03-catalog-collections-v2.md)).
- The same README says the 66-page reconstruction is not yet complete, with the verdict "reconstruction incomplete, medium internal packages remain" ([Jimmie Adriazola](../sources/2026-12-03-catalog-collections-v2.md)).
- Maynard says that in his judgment the proof is correct, and that he has not yet understood the full argument ([Numberphile](../sources/2026-12-03-catalog-project-v3.md)).
- Maynard says the argument includes a new, concrete proof of Deligne's result, the Riemann-hypothesis part of the Weil conjectures ([Numberphile](../sources/2026-12-03-catalog-project-v3.md)).
- The explainer page says Rubinstein's 164-page paper, dated 21 November 2026, names Claude Fable 5.2, Codex Astra 6.2 and Gemini Carbon, and quotes statement (M) from the Lean development without proving it ([unnamed creator, "The journey to the AHA step"](../sources/2026-12-03-catalog-collections-v2.md)).
- The reading-guide handoff says it read version 1 (164 pages) of Rubinstein's paper and did not read version 2 (265 pages) ([az9713](../sources/2026-12-03-catalog-collections-v2.md)).
- A note says three people have published expositions of a recent proof of the Generalized Riemann Hypothesis: one GitHub repository and two hexagonmath.org papers ([note, "Expositions of a recent proof"](../sources/2026-12-03-catalog-collections-v2.md)).

### VP versus VNP and complexity theory
- The narrator says Anthropic's paper reached its public repository at 1:43 pm Pacific on 23 November and OpenAI's was merged just under 4 hours later; both were written by the models and each has a Lean formalization ([Dirac](../sources/2026-12-03-catalog-project-v3.md)).
- Alexander says the announcement states circuits for the Hamiltonian cycle polynomial and for the permanent outside characteristic 2 need more than m^(c * cube root of log m) gates for all large m ([Dr. Samuel Allen Alexander](../sources/2026-12-03-catalog-collections-v2.md)).
- Alexander says the result gives only weak evidence that P is not equal to NP, since VP equal to VNP would have implied P equals NP ([Dr. Samuel Allen Alexander](../sources/2026-12-03-catalog-collections-v2.md)).

### Matrix multiplication exponent
- The tensor primer says OpenAI posted an unrefereed preprint on 24 November 2026, attributes it to an internal model, and says a companion paper claims the exponent is 9/4 ([unnamed creator, tensor primer](../sources/2026-12-03-catalog-project-v3.md)).
- Alexander reads Aaronson saying OpenAI claims to prove omega is exactly 9/4, and that the bigger shock is that AI proved any lower bound of the form omega bigger than two ([Dr. Samuel Allen Alexander](../sources/2026-12-03-catalog-project-v3.md)).
- The own-project handoff says MathJax rendered 9,100 containers with 0 errors on the live 9/4 tutorial page ([az9713](../sources/2026-12-03-catalog-project-v3.md)).

### Lattice cryptography
- Thaler says Anthropic's algorithms solve versions of M-LWE and M-SIS in time roughly 2^{O((k^2 log n + k^4)^2)}, where the best previous algorithms for fixed k took time roughly exponential in n ([Justin Thaler (a16z Frontier)](../sources/2026-12-03-catalog-collections-v2.md)).
- Thaler says no quantum computer can run the attack and the algorithm is galactic at practical parameters, so his estimate of lattice Jolt's quantum security has not changed ([Justin Thaler (a16z Frontier)](../sources/2026-12-03-catalog-collections-v2.md)).
- Alexander says the cryptography review group reports a quantum quasi-polynomial time algorithm against certain module lattice problems but no improved classical attacks on mainstream lattice systems, and predicts the attack will improve ([Dr. Samuel Allen Alexander](../sources/2026-12-03-catalog-collections-v2.md)).
- The Better Stack description says an unreleased Claude model found the results in four papers, including a 'galactic' quantum attack on the maths behind ML-KEM ([Better Stack](../sources/2026-12-03-catalog-collections-v2.md)).
- The own-project README says the four Anthropic papers are 283, 114, 95 and 49 pages and that a safety classifier stopped the session before any explainer page was produced ([own project, lattice explainer](../sources/2026-12-03-catalog-collections-v2.md)).

### Formalization and open problems
- Alexander reports lefttosolve.com lists 45,958 open problems in Lean 4, with 139 agents working on 135 problems at the time ([Dr. Samuel Allen Alexander](../sources/2026-12-03-catalog-project-v3.md)).
- Alexander says formalization has flipped in 2026: proving is now easy and translating the statement into Lean is the hard part ([Dr. Samuel Allen Alexander](../sources/2026-12-03-catalog-project-v3.md)).
- The speaker in one talk says AI is now better than mathematicians at doing math, though not yet a replacement, and that AI solved Navier-Stokes ([unnamed speaker, "Talk on AI entering mathematics"](../sources/2026-12-03-catalog-project-v3.md)).

### Study notes for university courses
- The Advanced Linear Algebra handoff says 26 of 26 chapters were accepted with one AI cross-review each, which is not human certification, and the live check ran 228 files and 62 checks with 0 failures ([az9713](../sources/2026-12-03-catalog-collections-v2.md)).
- The Atmospheric and Space Sciences README says 18 chapters cover all 60 lectures with 108 worked exercises, and that caption inspection used five windows per lecture with no full sequential reading ([Prof. M. V. Sunil Krishna (course)](../sources/2026-12-03-catalog-collections-v2.md)).
- The Optimization README says the edition has 96 exercises and 16 Python laboratories, and that all forty caption tracks were read but complete board and audio review was not performed ([Prof. A. Goswami and Dr. Debjani Chakraborty](../sources/2026-12-03-catalog-collections-v2.md)).
- The Applied Thermodynamics README says the notes include 93 worked problems and 23 numerical labs ([Prof. Babu Viswanathan (lectures)](../sources/2026-12-03-catalog-collections-v2.md)).

### Compute hardware and industry
- Nate says NVIDIA's financing includes guarantees capped at $105 billion aggregate tied to OpenAI's 20-year leases at an SB Energy campus ([Nate](../sources/2026-12-03-catalog-project-v3.md)).
- Nate cites an Anthropic report of getting prompt processing for one Claude model running on AMD MI355X GPUs in about three days ([Nate](../sources/2026-12-03-catalog-project-v3.md)).
- The Attention Span episode says Samsung posted roughly $80 billion in quarterly operating profit, 99% from chips, and SK Hynix reached a 79.7% operating margin ([Attention Span](../sources/2026-12-03-catalog-project-v3.md)).
- Feldman says Cerebras builds the fastest AI compute, faster by 10 or 15x, and that the IPO created more than 1,000 employee millionaires ([Sourcery (TomorrowX Summit)](../sources/2026-12-03-catalog-project-v3.md)).

## Interpretation
*Interpretation, not source claims.* In a span of 5 days (20 to 24 November 2026) the catalog records four claimed results attributed to AI models: the Riemann hypothesis proof (20 November), VP versus VNP from two labs (23 November, about 4 hours apart), and the matrix multiplication preprint (24 November). The lattice papers sit in the same month. For each result the verification evidence comes from machines first: Lean kernels for the Riemann hypothesis and VP versus VNP, and the human reviews state limits (Maynard has not understood the full argument; the reconstruction is incomplete; the 9/4 preprint is unrefereed).

The lattice result shows a gap between asymptotic and practical significance: two sources (Thaler, Alexander) describe the attack as galactic, and Thaler's security estimate for lattice Jolt did not change. The own-project study notes state their own review limits in numbers (one AI cross-review per chapter, five caption windows per lecture), which the external announcements do not do in the same form.

## Contradictions or Tensions
- Proof acceptance against understanding: kernels and the Lean and Mathlib communities certified the Riemann hypothesis proof by 21 November 2026, while the human-readable reconstruction is incomplete and Maynard has not understood the full argument.
- Attribution: the video says the proof was developed with Claude; the Rubinstein paper names Claude Fable 5.2, Codex Astra 6.2 and Gemini Carbon.
- Paper version: the reading guide read version 1 (164 pages); a version 2 (265 pages) exists and was not read.
- Naming: items refer to the Riemann Hypothesis, the Dirichlet L-function generalization and the Generalized Riemann Hypothesis; the catalog does not show whether these are the same claim.
- Lattice framing: the Better Stack description presents an attack on the maths behind ML-KEM, while Thaler and the review group say it has no practical effect at current parameters and no improved classical attack.
- Navier-Stokes: one speaker says AI solved it; no other item in this cluster reports that result.
- Omega: OpenAI claims omega is exactly 9/4; Aaronson, as read, treats the lower bound above two as the larger result. The preprint is unrefereed.

## Open Questions
- When will a complete human-readable reconstruction of the Riemann hypothesis argument exist, and does it agree with the Lean development?
- Has any independent group refereed the 9/4 matrix multiplication claim?
- Will the galactic lattice attack improve to practical parameters, as the review group predicts it will improve?
- Is there any source in the catalog for the Navier-Stokes claim beyond one talk?
- How should study notes that rely on AI cross-review show their level of verification to readers?

## Sources
Evidence tier: **generated-summary** - inherited from the weakest underlying source. Most claims rest on LLM-generated summaries of videos; none were independently verified. Model-capability and benchmark claims date quickly.

- [project_v3 catalog](../sources/2026-12-03-catalog-project-v3.md)
- [collections_v2 catalog](../sources/2026-12-03-catalog-collections-v2.md)

Related concepts: [AI Research and Training](ai-research-and-training.md), [Verification as Bottleneck](verification-as-bottleneck.md), [Local and Open Models](local-and-open-models.md), [AI Stack Value Migration](ai-stack-value-migration.md)

## Last Updated
2026-12-03
