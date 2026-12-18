<p align="center">
  <img src="https://raw.githubusercontent.com/noctem-o/noctem-o/main/assets/trajectories.svg" width="100%" alt="George Gallagher · Recension Research">
</p>

<p align="center">
  Founder and engineer at <a href="https://recensionresearch.co.uk"><strong>Recension Research</strong></a> &nbsp; · &nbsp; Greater Manchester, UK
</p>

## What does the final answer hide?

I build instruments to study how AI systems work. Sometimes that means running a coding agent four times and comparing the routes it took. Sometimes it means turning down one attention head in a tiny transformer and watching what changes downstream.

I’m especially interested in what we can learn when the answer stays the same.

<p align="center">
  <a href="https://github.com/noctem-o/endophasia#develop"><img width="52%" src="https://raw.githubusercontent.com/noctem-o/endophasia/main/docs/images/readme-hero-field-tempest-2560.png" alt="Endophasia Studio in Tempest mode with a simulated Pi session"></a>
  &nbsp;
  <a href="https://github.com/noctem-o/noetome#a-prediction-that-changes-sign"><img width="45%" src="https://raw.githubusercontent.com/noctem-o/noetome/main/docs/assets/pilot-response.svg" alt="Noetome pilot showing a negative linear prediction and a positive measured effect at full removal"></a>
</p>

### [Endophasia](https://github.com/noctem-o/endophasia)  ·  Agent behaviour

A local-first studio for working with coding agents. I use it to supervise sessions across Pi, Codex and ACP, compare recorded runs and check what an agent actually changed.

**Four routes to the same answer.** In one experiment, the model received the same initial request four times. The runs followed four different paths, yet all four produced the same answer and left the workspace in the same state.

[Read the experiment](https://github.com/noctem-o/endophasia/blob/main/research/counterfactual-replay/COUNTERFACTUAL-REPLAY-001.md) &nbsp; · &nbsp; [Take the five-minute tour](https://github.com/noctem-o/endophasia/blob/main/docs/quickstart.md#take-the-five-minute-tour)

### [Noetome](https://github.com/noctem-o/noetome)  ·  Computational anatomy

An instrument for looking inside a small, frozen language model. I can change one value, trace its effects through the layers and repeat the calculation at higher precision to see which effects survive.

**A reversal hidden by the winning token.** In one pilot, reducing an attention head’s contribution initially narrowed the gap between two token scores. Removing it completely widened the gap beyond its starting value. The same token won at every step.

[Explore the curve](https://github.com/noctem-o/noetome#a-prediction-that-changes-sign) &nbsp; · &nbsp; [Reproduce the experiment](https://github.com/noctem-o/noetome#quick-start) &nbsp; · &nbsp; [Research status](https://github.com/noctem-o/noetome/blob/main/docs/RESEARCH-STATUS.md)

## Evidence and authority

When I work with agents, I want to be able to answer three questions separately.

| Question | Project |
| :--- | :--- |
| What evidence supports this claim? | [Magpie](https://github.com/noctem-o/magpie) tracks sources, signed history and the rules used to draw conclusions. |
| Who authorised this action? | [Deadbolt](https://github.com/noctem-o/deadbolt) checks a proposed action against policy and explicit permission. |
| Can I verify the record afterwards? | [Cogitator](https://github.com/noctem-o/cogitator) records agent runs and checks their integrity through replay. |

## [Research skills](https://github.com/noctem-o/skills)

I publish some of the ways I work with agents as portable skills. Each can be used on its own.

- [`interesting-things`](https://github.com/noctem-o/skills/tree/main/interesting-things) &nbsp; “Find me something outside my usual research interests.”
- [`teach-me`](https://github.com/noctem-o/skills/tree/main/teach-me) &nbsp; “Teach me numerical stability through experiments.”
- [`catch-up`](https://github.com/noctem-o/skills/tree/main/catch-up) &nbsp; “Where did we leave this, and why did we decide that?”
- [`workflow-discovery`](https://github.com/noctem-o/skills/tree/main/workflow-discovery) &nbsp; “Which parts of my workflow would benefit from a skill?”

<details>
<summary><strong>Open questions and engineering tools</strong></summary>

I’m exploring how [different computational substrates](https://github.com/noctem-o/noetome/blob/main/ROADMAP.md) might affect neural computation, and how formal semantics could help us describe those differences. [Developmental epistemics](https://github.com/noctem-o/developmental-epistemics) is an early proposal to study whether it matters *when* a model learns to weigh evidence.

I work primarily in C, Rust, Python and TypeScript on Linux. My experiments use tools including NumPy, PyTorch, MPFR, llama.cpp and CUDA. I work with local and frontier models, keep implementation and review separate, and publish failed experiments alongside successful ones.

</details>

---

<p align="center">
  <strong>Make capability legible before making it larger.</strong><br>
  <sub><a href="https://recensionresearch.co.uk">recensionresearch.co.uk</a></sub>
</p>
