# Local AI and Lean proof experiments

[Read the research note (PDF)](research/lean-prover-7b.pdf) | [Download the PDF](https://raw.githubusercontent.com/kevkaseeker-source/local-ai-lean-research/main/research/lean-prover-7b.pdf)

How often can a local 7B model produce a Lean proof that passes across three different random seeds? I tested the Q4_K_M and Q8_0 versions of SolanaOS Lean Prover 7B on CPU.

## Inspiration and credit

[8bit (@0rdlibrary)](https://x.com/0rdlibrary) | [GitHub profile](https://github.com/Solizardking)

8bit's work and the follow-up questions in section 5 of [SolanaOS Research Note 01](https://solanaos-lean-prover-7b-lab.cheshireterminal.chatgpt.site/) inspired this independent experiment. [DeepSeek](https://huggingface.co/deepseek-ai/DeepSeek-Prover-V2-7B) developed the underlying model. [SolanaOS](https://huggingface.co/SolanaOS/lean-prover-7b-GGUF) published the quantized GGUF files.

## Repeatability across three seeds

Each cell counts elementary tasks where Lean accepted all three drafts. This retrospective measure asks a different question from whether a valid proof appeared at least once.

| Model | Core Lean | Same drafts rechecked with Mathlib | Fresh drafts with Mathlib |
| --- | ---: | ---: | ---: |
| Q4 | 4/8 | 6/8 | 6/8 |
| Q8 | 3/8 | 5/8 | 6/8 |

The table uses the original automated parser. On review, Lean accepted an earlier code block the parser missed in a Q8 answer for E7. Counting that block raises the fresh Q8 figure to **7/8**. Page 2 shows individual attempt counts.

No harder task passed all three seeds. In a separate Q8 run, 15 of 18 retries repeated the previous extracted proof exactly. None of the 24 attempts in that run passed.

## Scope

This is a public summary of a small synthetic benchmark. The PDF includes the elementary claims, settings and limitations. The harder task definitions, control cases, scripts and raw outputs are private, so the complete experiment cannot be reproduced from this repository alone. No deployed software was verified.
