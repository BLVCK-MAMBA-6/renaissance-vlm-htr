# RenAIssance

### An audited experiment in historical handwriting recognition

RenAIssance explores how Qwen2.5-VL-3B-Instruct reads historical Spanish handwriting. It records a Kaggle experiment, compares baseline transcription with image-grounded review, and documents the failure modes found when extending the workflow to a complete document.

**Status: `v0.3-audited-prototype` — engineering experiment closed; recognition reliability remains unresolved.**

## Explore the work

| File | Contents |
|---|---|
| [Executed notebook](renaissance-vlm-htr.ipynb) | Recorded code, outputs, evaluation, document processing and layout-repair run |
| [Engineering report](Engineering_Report.pdf) | Architecture, evidence, findings and limitations |

## Approach

1. Select and verify a handwriting region against a supplied reference.
2. Generate a baseline transcription with Qwen2.5-VL-3B-Instruct.
3. Run an optional image-grounded review pass.
4. Measure character error rate (CER) and word error rate (WER).
5. Examine full-document layout, transcription and review behavior.
6. Retain failures and audit the resulting outputs.

## Measured result

The evaluated region contains four lines from page 1 of *Pleito entre el Marqués de Viana*: **209 normalized characters and 37 whitespace-delimited words**. Lower CER/WER is better.

| Output | Character edits | CER | Word edits | WER |
|---|---:|---:|---:|---:|
| Baseline transcription | 16 / 209 | **7.66%** | 10 / 37 | **27.03%** |
| Raw image-review output | 66 / 209 | 31.58% | 16 / 37 | 43.24% |

The review copied the baseline and added framing labels. A later diagnostic removed only those exact outer labels and recovered the baseline verbatim. It was a formatting failure, with **no demonstrated improvement in recognition**. The original output and scores remain recorded.

These measurements describe **one development crop**, not a held-out benchmark or full-document accuracy.

## Full-document findings

The first full-document attempt exposed a layout-response parsing problem. A repaired workflow subsequently processed **15 pages into 255 heuristic bands**, with every page using the unverified layout fallback.

The audit found invented text, language drift, repetition, framing echoes and truncated outputs. Processing every page did not establish reliable recognition. Full-document CER/WER could not be calculated without aligned references.

## Technical work demonstrated

- GPU inference with a vision-language model and a recorded model revision.
- Registered input regions, reference-based evaluation and reproducible metric arithmetic.
- Comparison of baseline and reviewed outputs.
- Debugging layout response formats and resuming from cached results.
- Preserving experimental evidence and distinguishing software execution from model quality.

The notebook's initial workflow output includes **50 passing software tests**. The separately audited source package later passed **68 CPU tests**; those test files are not included in this notebook-focused repository. Neither count measures transcription accuracy. The 98.56% CER printed inside synthetic unit-test fixtures is not a real model result.

## Runtime and reproduction boundaries

- **Model:** [Qwen2.5-VL-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-VL-3B-Instruct)
- **Recorded revision:** `66285546d2b821cf421d4f5eb2576359d3770cd3`
- **Environment:** Kaggle, with Tesla T4 GPUs available.
- **Captured libraries:** PyTorch `2.11.0+cu130`, Transformers `4.57.1`, Accelerate `1.11.0`.
- **Evaluation normalization:** Unicode NFC and collapsed whitespace; case, accents, punctuation and line-end hyphens remain significant.

The notebook is an **archived execution record**. Its code and outputs are preserved for the executed cells. Headings and explanatory notes were added; empty cells and an unexecuted Kaggle starter cell were removed.

Several cells load project files and a verified repair script from the original Kaggle inputs. Those datasets, scripts, the full source PDF and model weights are not included here. The notebook is therefore not a standalone fresh-session reproduction package. Historical session download links may be expired. Saved outputs can be inspected without downloading weights or running a GPU.

## Project conclusion

This milestone preserves the experiment, its narrow measured result, and its negative findings. Further blind reruns of the same configuration are not planned. Reliable historical-document recognition remains future research work.

Prepared as an independent HumanAI screening portfolio project. **Official screening acceptance or completion certification is not claimed.**

## Disclosure and rights

Generative AI assisted code, documentation and notebook presentation cleanup. Recorded model outputs require human verification. This repository currently has no selected distribution license; supplied scan and reference material retain their upstream rights.
