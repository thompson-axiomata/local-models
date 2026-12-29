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

## Granite (IBM)

Apache 2.0. Text only.

| Model | What it is | Size | Memory | Context | Runs on | Ollama tag | Source |
|---|---|---|---|---|---|---|---|
| Granite 4.2 3B | Small agents and tool calls | 2.2 GB (Q4) | 4 GB | 128K | P L S | `granite4.2:3b` | [HF](https://huggingface.co/ibm-granite/granite-4.2-3b) |
| Granite 4.2 8B | Tool calling on the laptop | 5.3 GB (Q4) | 7 GB | 128K | L S | `granite4.2:8b` | [HF](https://huggingface.co/ibm-granite/granite-4.2-8b) |

Ollama: [granite4.2](https://ollama.com/library/granite4.2)

## Ministral 3 (Mistral AI)

Apache 2.0. Text and image input.

| Model | What it is | Size | Memory | Context | Runs on | Ollama tag | Source |
|---|---|---|---|---|---|---|---|
| Ministral 3 3B | Documents and screenshots; JSON output | 3.0 GB (Q4) | 5 GB | 256K | P (high-RAM) L S | `ministral-3:3b` | [HF](https://huggingface.co/mistralai/Ministral-3-3B-Instruct-2512) |
| Ministral 3 8B | Document Q&A and extraction | 6.0 GB (Q4) | 8 GB | 256K | L S | `ministral-3:8b` | [HF](https://huggingface.co/mistralai/Ministral-3-8B-Instruct-2512) |
| Ministral 3 14B | Largest Ministral; tight on the laptop | 9.1 GB (Q4) | 11 GB | 256K | L S | `ministral-3:14b` | [HF](https://huggingface.co/mistralai/Ministral-3-14B-Instruct-2512) |

Ollama: [ministral-3](https://ollama.com/library/ministral-3)

## gpt-oss (OpenAI)

Apache 2.0. Text only.

| Model | What it is | Size | Memory | Context | Runs on | Ollama tag | Source |
|---|---|---|---|---|---|---|---|
| gpt-oss 20B | Reasoning and tool use; MoE, 3.6B active | 14 GB | 16 GB | 128K | S; L with CPU offload | `gpt-oss:20b` | [HF](https://huggingface.co/openai/gpt-oss-20b) |

Ollama: [gpt-oss](https://ollama.com/library/gpt-oss)

## LFM3 (Liquid AI)

[LFM Open License v1.0](https://huggingface.co/LiquidAI/LFM3-1.7B/blob/main/LICENSE): custom terms; no commercial use for companies with $10M or more in annual revenue. Text only.

| Model | What it is | Size | Memory | Context | Runs on | Ollama tag | Source |
|---|---|---|---|---|---|---|---|
| LFM3 1.7B | Very fast on CPU; tool calls | 1.1 GB (Q4) | 2 GB | 256K | P L S | `lfm3:1.7b-q4_K_M` | [HF](https://huggingface.co/LiquidAI/LFM3-1.7B) |

Ollama: [lfm3](https://ollama.com/library/lfm3)

## EmbeddingGemma 2 (Google)

Apache 2.0. Turns content into 768-dimension vectors for search, RAG and entity matching. It does not chat.

| Model | What it is | Size | Memory | Context | Runs on | Ollama tag | Source |
|---|---|---|---|---|---|---|---|
| EmbeddingGemma 2 270M | Text and code | 0.3 GB (Q8) | 1 GB | 8K | P L S | `embeddinggemma-2:270m-q8_0-text` | [HF](https://huggingface.co/google/embeddinggemma-2) |
| EmbeddingGemma 2 740M | Adds images, video and audio (Ollama lists text and image) | 1.3 GB (Q8) | 2 GB | 8K | P L S | `embeddinggemma-2:740m-q8_0` | [HF](https://huggingface.co/google/embeddinggemma-2) |

Ollama: [embeddinggemma-2](https://ollama.com/library/embeddinggemma-2)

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
- **Granite**: IBM, [Granite on Hugging Face](https://huggingface.co/ibm-granite)
- **Ministral**: Mistral AI, [Ministral 3 collection](https://huggingface.co/collections/mistralai/ministral-3)
- **gpt-oss**: OpenAI, [model card](https://huggingface.co/openai/gpt-oss-20b)
- **LFM3**: Liquid AI, [model card](https://huggingface.co/LiquidAI/LFM3-1.7B)
- **EmbeddingGemma**: Google DeepMind, [developer guide](https://developers.googleblog.com/embeddinggemma-2-the-developer-guide/)
- **Download sizes, context and tags**: [Ollama library](https://ollama.com/library)
- **Gemma phone build**: memory from the Gemma docs; file sizes from [penchan.co](https://penchan.co/en/ai/gemma-4/)
- **Memory estimates and device fit**: mine, not benchmarked

---

<a href="https://thompsonaxiomata.com/"><img src="https://raw.githubusercontent.com/thompson-axiomata/w3id-publisher/main/.github/brand-mark.svg" width="26" alt="Thompson Axiomata logo"></a> Made by Brent Alexander Thompson, [Thompson Axiomata LLC](https://thompsonaxiomata.com/). [Ontology Atlas](https://thompsonaxiomata.com/atlas/) · [Learn](https://learn.thompsonaxiomata.com/)
