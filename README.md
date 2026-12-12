<h1 align="center">Adervark</h1>

<p align="center">
  <strong>Systems and ML, mostly where the two meet.<br>
  Built from scratch, kept honest by an oracle and a benchmark.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B20%2F23-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA">
</p>

<p align="center">
  <a href="https://adervark.com">adervark.com</a> · <a href="https://adervark.com/resume.pdf">Resume</a>
</p>

---

One LLM stack, built layer by layer, from the context a model sees down to the tokeniser.

| Layer | Project | What it does |
|---|---|---|
| Retrieve | **AGEIS** (private, in build) | A point-in-time context engine for AI: an answer may use only what was public at time t, inside its scope, and every known way the future could leak in is pinned by its own test. On 4,943 SEC filings, the first version found 1,882 leads from 275,653 pairs that passed FDR control, against 0 for a shuffled control. [More](https://adervark.com/projects/ageis/) |
| Trace | **[AGE Aris](https://github.com/adervark/AGEAris)** | Shows what AI agents did. Every task, claim and agent step is a git commit, and every prompt, output and approval goes into a hash-chained audit log. No server, no npm packages, 711 passing tests. |
| Gate | **[LLM Release Gate](https://github.com/adervark/bootstrap)** | Says whether an LLM app is ready to ship: it derives attacks from the app's own risks and recommends release, conditional release or reject. Won the TCS AI Hackathon. |
| Serve | **[wLLM](https://github.com/adervark/wLLM)** | An LLM inference server native to Windows, written from scratch: continuous batching, a paged KV cache and an OpenAI-compatible API. CUDA graphs took single-request decoding from 20 to 142 tokens/s. |
| Train | **[Model Gym](https://github.com/adervark/Model_Gym)** | A code-first course that builds a Llama-style stack from first principles, out to preference RL: 27 modules, sized for one GPU. |
| Tokenise | **[snapstr](https://github.com/adervark/snapstr)** | A byte-level BPE tokeniser bound for C++, where every optimisation has to beat a predicted number. |

Also: **AGEION**, a data engine that finds alpha in the internet haystack.

Alongside: micrograd, minbpe, nanoGPT and GPT-2 reimplemented from scratch;
reading `llama.cpp` and `sglang` for what only production code teaches.
