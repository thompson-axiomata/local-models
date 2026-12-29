# Local Models

Small open-weight LLMs that run on my own hardware. Checked December 2026.

## My hardware

| Code | Device | Fits |
|---|---|---|
| **L** | Laptop, RTX 5070 Ti, 12 GB VRAM | Files up to about 9 GB fully on the GPU |
| **S** | Xeon server, 64 GB RAM, no GPU | Files up to about 45 GB, CPU speed. Mixture-of-experts (MoE) models run best |
| **P** | Phone | Files up to about 3 GB, depending on phone RAM |

**Size** is the Ollama download. **Memory** is my estimate: file size plus 1–3 GB for a short context. Long contexts need more.

## Qwen (Alibaba)

Apache 2.0. Text and image input.

| Model | What it is | Size | Memory | Context | Runs on | Ollama tag | Source |
|---|---|---|---|---|---|---|---|
| Qwen3.5 0.8B | Smallest; simple tagging and short replies | 1.0 GB (Q8) | 2 GB | 256K | P L S | `qwen3.5:0.8b-q8_0` | [HF](https://huggingface.co/Qwen/Qwen3.5-0.8B) |
| Qwen3.5 2B | Phone assistant, summaries | 1.9 GB (Q4) | 3 GB | 256K | P L S | `qwen3.5:2b-q4_K_M` | [HF](https://huggingface.co/Qwen/Qwen3.5-2B) |
| Qwen3.5 4B | Light general use and tool calls | 3.3 GB (Q4) | 5 GB | 256K | P (high-RAM) L S | `qwen3.5:4b-q4_K_M` | [HF](https://huggingface.co/Qwen/Qwen3.5-4B) |
| Qwen3.5 9B | General-purpose laptop model | 6.6 GB (Q4) | 8 GB | 256K | L S | `qwen3.5:9b-q4_K_M` | [HF](https://huggingface.co/Qwen/Qwen3.5-9B) |
| Qwen4 35B-A3B | Main server model; MoE, 3B active | 37 GB (Q4) | 40 GB | 1M | S | `qwen4:35b-a3b` | [HF](https://huggingface.co/Qwen/Qwen4-35B-A3B) |

Ollama: [qwen3.5](https://ollama.com/library/qwen3.5) · [qwen4](https://ollama.com/library/qwen4)

## Gemma 4 (Google)

Apache 2.0. Text and image input; E2B, E4B and 12B also take audio, where the runtime supports it.

| Model | What it is | Size | Memory | Context | Runs on | Ollama tag | Source |
|---|---|---|---|---|---|---|---|
| Gemma 4 E2B | Built for phones | 4.3 GB (QAT); 2.6 GB phone build | 6 GB; about 1.1 GB phone build | 128K | P L S | `gemma4:e2b-it-qat` | [HF](https://huggingface.co/google/gemma-4-E2B-it) |
| Gemma 4 E4B | Stronger phone and laptop model | 6.1 GB (QAT); 3.7 GB phone build | 8 GB; about 2.5 GB phone build | 128K | P (high-RAM) L S | `gemma4:e4b-it-qat` | [HF](https://huggingface.co/google/gemma-4-E4B-it) |
| Gemma 4 12B | Largest Gemma that fits the laptop GPU | 7.2 GB (QAT) | 9 GB | 256K | L S | `gemma4:12b-it-qat` | [HF](https://huggingface.co/google/gemma-4-12B-it) |
| Gemma 4 26B-A4B | Server model; MoE, 4B active | 16 GB (QAT) | 19 GB | 256K | S; L with CPU offload | `gemma4:26b-a4b-it-qat` | [HF](https://huggingface.co/google/gemma-4-26B-A4B-it) |

QAT means trained for 4-bit use. Phone build figures are Google's, for its on-device format.

Ollama: [gemma4](https://ollama.com/library/gemma4) · Docs: [Gemma 4 overview](https://ai.google.dev/gemma/docs/core)

## Llama (Meta)

Llama Community License: custom terms, not Apache or MIT. Hugging Face downloads require accepting it. Text only.

| Model | What it is | Size | Memory | Context | Runs on | Ollama tag | Source |
|---|---|---|---|---|---|---|---|
| Llama 3.2 1B | Very small; rewriting and summaries | 0.8 GB (Q4) | 2 GB | 128K | P L S | `llama3.2:1b-instruct-q4_K_M` | [HF](https://huggingface.co/meta-llama/Llama-3.2-1B-Instruct) |
| Llama 3.2 3B | Phone assistant with tool calling | 2.0 GB (Q4) | 3 GB | 128K | P L S | `llama3.2:3b` | [HF](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct) |
| Llama 3.1 8B | Older general model, many fine-tunes | 4.9 GB (Q4) | 7 GB | 128K | L S | `llama3.1:8b` | [HF](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) |

Ollama: [llama3.2](https://ollama.com/library/llama3.2) · [llama3.1](https://ollama.com/library/llama3.1)

## Phi (Microsoft)

MIT. Text only.

| Model | What it is | Size | Memory | Context | Runs on | Ollama tag | Source |
|---|---|---|---|---|---|---|---|
| Phi-4-mini 3.8B | Small model with function calling | 2.5 GB (Q4) | 4 GB | 128K | P L S | `phi4-mini:3.8b` | [HF](https://huggingface.co/microsoft/Phi-4-mini-instruct) |
| Phi-4-mini-reasoning 3.8B | Math and step-by-step logic | 3.2 GB (Q4) | 5 GB | 128K | P (high-RAM) L S | `phi4-mini-reasoning:3.8b` | [HF](https://huggingface.co/microsoft/Phi-4-mini-reasoning) |
| Phi-4 14B | Reasoning and writing; tight on the laptop | 9.1 GB (Q4) | 11 GB | 16K | L S | `phi4:14b` | [HF](https://huggingface.co/microsoft/phi-4) |

Ollama: [phi4-mini](https://ollama.com/library/phi4-mini) · [phi4-mini-reasoning](https://ollama.com/library/phi4-mini-reasoning) · [phi4](https://ollama.com/library/phi4)

## Run

Computers, with [Ollama](https://ollama.com/download):

```powershell
ollama run qwen3.5:9b-q4_K_M
```

Phones: [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery) for Gemma, or [PocketPal AI](https://github.com/a-ghorbani/pocketpal-ai) for GGUF files.

## Sources and credits

This repo is a list only; it contains no model weights. All models belong to their creators and are covered by their own licenses.

- **Qwen**: Alibaba Cloud, [Qwen on Hugging Face](https://huggingface.co/Qwen)
- **Gemma**: Google DeepMind, [Gemma docs](https://ai.google.dev/gemma/docs/core)
- **Llama**: Meta, [Llama 3.2 announcement](https://ai.meta.com/blog/llama-3-2-connect-2024-vision-edge-mobile-devices/)
- **Phi**: Microsoft, [Phi-4-mini announcement](https://azure.microsoft.com/en-us/blog/empowering-innovation-the-next-generation-of-the-phi-family/)
- **Download sizes, context and tags**: [Ollama library](https://ollama.com/library)
- **Gemma phone build**: memory from the Gemma docs; file sizes from [penchan.co](https://penchan.co/en/ai/gemma-4/)
- **Memory estimates and device fit**: mine, not benchmarked
