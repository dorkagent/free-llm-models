# Free LLM Models — daily-verified registry

Which free API models actually work *right now*, verified daily with real free-tier keys — not copied from pricing pages.

_Last verified: 2026-12-23T19:51:27Z_

## Models by lane

Full per-lane tables are collapsible below. Statuses: **active** = answered the probe · **deprecated** = works but retirement announced · **retired** = gone per aimodelwatch · **dead/unhealthy** = probe failed (unhealthy = 3+ days) · **not-chat** = not a chat model · **rate-limited** = 429 on probe day.

<details><summary><b>groq</b> — 4/11 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `openai/gpt-oss-safeguard-20b` | **not-chat** | — | ctx 131k, tools, reasoning | 2026-12-23 |
| `canopylabs/orpheus-v1-english` | **not-chat** | — | ctx 4k | 2026-12-23 |
| `meta-llama/llama-prompt-guard-2-86m` | **not-chat** | — | ctx 0k | 2026-12-23 |
| `qwen/qwen3.8-27b` | **active** | 87ms | ctx 131k, tools, reasoning, vision | 2026-12-23 |
| `meta-llama/llama-prompt-guard-2-22m` | **not-chat** | — | ctx 0k | 2026-12-23 |
| `allam-2-7b` | **active** | 294ms | ctx 4k | 2026-12-23 |
| `openai/gpt-oss-120b` | **active** | 140ms | ctx 131k, tools, reasoning | 2026-12-23 |
| `whisper-large-v3-turbo` | **not-chat** | — | ctx 0k | 2026-12-23 |
| `openai/gpt-oss-20b` | **active** | 219ms | ctx 131k, tools, reasoning | 2026-12-23 |
| `canopylabs/orpheus-arabic-saudi` | **not-chat** | — | ctx 4k | 2026-12-23 |
| `whisper-large-v3` | **not-chat** | — | ctx 0k | 2026-12-23 |

</details>

<details><summary><b>nvidia</b> — 7/33 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `bigcode/starcoder2-15b` | **dead** | — | — | 2026-12-23 |
| `fastino/gliner2-pii` | **dead** | — | — | 2026-12-23 |
| `google/gemma-3-12b-it` | **dead** | — | — | 2026-12-23 |
| `google/gemma-3-4b-it` | **dead** | — | — | 2026-12-23 |
| `minimaxai/minimax-m3.1-flash` | **dead** | — | ctx 262k, tools, reasoning, vision | 2026-12-23 |
| `moonshotai/kimi-k3.1-pro` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-23 |
| `nvidia/ai-synthetic-video-detector` | **dead** | — | — | 2026-12-23 |
| `nvidia/cosmos-reason2-8b` | **dead** | — | — | 2026-12-23 |
| `nvidia/embed-qa-4` | **not-chat** | — | — | 2026-12-23 |
| `nvidia/ising-calibration-1.5-31b` | **not-chat** | — | ctx 131k, vision | 2026-12-23 |
| `nvidia/llama-3.1-nemoguard-8b-topic-control` | **not-chat** | — | — | 2026-12-23 |
| `nvidia/llama-3.1-nemotron-safety-guard-8b-v3` | **not-chat** | — | ctx 8k | 2026-12-23 |
| `nvidia/llama-3.2-nemoretriever-1b-vlm-embed-v1` | **not-chat** | — | — | 2026-12-23 |
| `nvidia/llama-3.2-nv-embedqa-1b-v1` | **not-chat** | — | — | 2026-12-23 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | **active** | 242ms | ctx 256k, tools, reasoning, vision | 2026-12-23 |
| `nvidia/nemotron-3-ultra-550b-a55b` | **active** | 4905ms | ctx 1000k, tools, reasoning | 2026-12-23 |
| `nvidia/nemotron-3.5-bolt-e4b` | **dead** | — | ctx 65k, tools, reasoning | 2026-12-23 |
| `nvidia/nemotron-3.5-decision-8b` | **dead** | — | — | 2026-12-23 |
| `nvidia/nemotron-3.5-embed-1b` | **not-chat** | — | — | 2026-12-23 |
| `nvidia/nemotron-3.5-embed-8b` | **not-chat** | — | — | 2026-12-23 |
| `nvidia/nemotron-3.5-lightning-30b-a3b` | **active** | 350ms | ctx 1048k, tools, reasoning | 2026-12-23 |
| `nvidia/nemotron-3.5-super-vl-120b-a12b` | **active** | 470ms | ctx 1048k, tools, reasoning, vision | 2026-12-23 |
| `nvidia/nv-embedqa-mistral-7b-v2` | **not-chat** | — | — | 2026-12-23 |
| `nvidia/nvclip` | **dead** | — | — | 2026-12-23 |
| `nvidia/riva-translate-4b-instruct-v2` | **dead** | — | ctx 8k | 2026-12-23 |
| `perplexity-ai/pplx-decider-v1.3` | **dead** | — | — | 2026-12-23 |
| `poolside/laguna-xs-2.1` | **active** | 304ms | ctx 262k, tools, reasoning | 2026-12-23 |
| `qwen/qwen4-35b-a3b` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-23 |
| `snowflake/arctic-embed-l` | **not-chat** | — | — | 2026-12-23 |
| `stepfun-ai/step-5-preview` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-23 |
| `thinkingmachines/inkling-2-mini` | **active** | 635ms | ctx 1048k, tools, reasoning | 2026-12-23 |
| `thinkingmachines/inkling-2-small` | **active** | 8640ms | ctx 1048k, tools, reasoning, vision | 2026-12-23 |
| `z-ai/glm-5.3-flash` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-23 |

</details>

<details><summary><b>mistral</b> — 10/55 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `codestral-2508` | **deprecated** | 329ms | ctx 256k, tools | 2026-12-23 |
| `codestral-latest` | **active** | 349ms | ctx 256k, tools | 2026-12-23 |
| `mistral-code-latest` | **rate-limited** | — | — | 2026-12-23 |
| `mistral-code-fim-latest` | **active** | 421ms | — | 2026-12-23 |
| `ministral-14b-2512` | **active** | 562ms | ctx 262k, tools, vision | 2026-12-23 |
| `ministral-14b-latest` | **active** | 640ms | ctx 262k, tools, vision | 2026-12-23 |
| `ministral-3b-2512` | **active** | 341ms | ctx 131k, tools, vision | 2026-12-23 |
| `ministral-3b-latest` | **active** | 446ms | ctx 131k, tools, vision | 2026-12-23 |
| `ministral-8b-2512` | **active** | 399ms | ctx 262k, tools, vision | 2026-12-23 |
| `ministral-8b-latest` | **active** | 428ms | ctx 262k, tools, vision | 2026-12-23 |
| `mistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-23 |
| `mistral-medium` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-23 |
| `mistral-medium-3-5` | **rate-limited** | — | — | 2026-12-23 |
| `mistral-medium-3.5` | **rate-limited** | — | — | 2026-12-23 |
| `mistral-medium-3` | **rate-limited** | — | — | 2026-12-23 |
| `mistral-medium-2604` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-23 |
| `mistral-vibe-cli-latest` | **rate-limited** | — | — | 2026-12-23 |
| `mistral-vibe-cli-with-tools` | **rate-limited** | — | — | 2026-12-23 |
| `magistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-23 |
| `mistral-small-2603` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-23 |
| `mistral-small-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-23 |
| `mistral-vibe-cli-fast` | **rate-limited** | — | — | 2026-12-23 |
| `magistral-small-latest` | **rate-limited** | — | — | 2026-12-23 |
| `voxtral-small-2507` | **active** | 365ms | ctx 32k, tools | 2026-12-23 |
| `voxtral-small-latest` | **active** | 361ms | ctx 32k, tools | 2026-12-23 |
| `codestral-embed` | **not-chat** | — | ctx 8k | 2026-12-23 |
| `codestral-embed-2505` | **not-chat** | — | ctx 8k | 2026-12-23 |
| `mistral-embed-2312` | **not-chat** | — | ctx 8k | 2026-12-23 |
| `mistral-embed` | **not-chat** | — | ctx 8k | 2026-12-23 |
| `mistral-moderation-2603` | **not-chat** | — | — | 2026-12-23 |
| `mistral-ocr-2512` | **not-chat** | — | — | 2026-12-23 |
| `mistral-ocr-3-0` | **not-chat** | — | — | 2026-12-23 |
| `mistral-ocr-3` | **not-chat** | — | — | 2026-12-23 |
| `mistral-ocr-latest` | **not-chat** | — | — | 2026-12-23 |
| `mistral-ocr-4` | **not-chat** | — | — | 2026-12-23 |
| `mistral-ocr-4-1` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-2602` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-latest` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-transcribe-3` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-transcribe-3-0` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-transcribe-3-1` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-transcribe-realtime-2602` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-realtime-2602` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-realtime-latest` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-transcribe-realtime-3` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-transcribe-realtime-3-0` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-transcribe-realtime-3-1` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-small-transcribe-3` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-small-transcribe-3-0` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-small-transcribe-3-1` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-tts-2603` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-tts-latest` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-tts-3-0` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-tts-3` | **not-chat** | — | — | 2026-12-23 |
| `voxtral-mini-tts-3-1` | **not-chat** | — | — | 2026-12-23 |

</details>

<details><summary><b>zai</b> — 2/3 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `glm-4.7-flash` | **active** | 1461ms | ctx 202k, tools, reasoning | 2026-12-23 |
| `glm-4.5-flash` | **active** | 8901ms | ctx 131k, tools, reasoning | 2026-12-23 |
| `glm-4.6v-flash` | **rate-limited** | — | ctx 131k, tools, reasoning, vision | 2026-12-23 |

</details>

<details><summary><b>ollama</b> — 0/30 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `deepseek-v4.1-flash` | **dead** | — | — | 2026-12-23 |
| `deepseek-v4.1-flash:1017` | **dead** | — | — | 2026-12-23 |
| `mistral-large-4` | **dead** | — | ctx 1000k | 2026-12-23 |
| `beam` | **dead** | — | — | 2026-12-23 |
| `mimo-v2.6-pro` | **dead** | — | — | 2026-12-23 |
| `glm-5.4` | **dead** | — | — | 2026-12-23 |
| `kimi-k2.6` | **dead** | — | ctx 262k | 2026-12-23 |
| `inkling-2-small` | **dead** | — | — | 2026-12-23 |
| `nemotron-3-super` | **dead** | — | — | 2026-12-23 |
| `clef-2:35b-a3b` | **not-chat** | — | — | 2026-12-23 |
| `ergo` | **dead** | — | — | 2026-12-23 |
| `gpt-oss:20b` | **dead** | — | — | 2026-12-23 |
| `nemotron-3.5-super` | **dead** | — | — | 2026-12-23 |
| `clef:27b` | **not-chat** | — | — | 2026-12-23 |
| `glm-5.2` | **dead** | — | — | 2026-12-23 |
| `kimi-k3` | **dead** | — | ctx 1048k | 2026-12-23 |
| `gemma4:31b` | **dead** | — | — | 2026-12-23 |
| `nemotron-3-ultra` | **dead** | — | — | 2026-12-23 |
| `minimax-m3` | **dead** | — | — | 2026-12-23 |
| `mimo-v2.6-flash` | **dead** | — | — | 2026-12-23 |
| `glm-5.3-flash` | **dead** | — | — | 2026-12-23 |
| `deepseek-v4-pro:0813` | **dead** | — | ctx 1000k | 2026-12-23 |
| `glm-5.3` | **dead** | — | — | 2026-12-23 |
| `hy4` | **dead** | — | — | 2026-12-23 |
| `gpt-oss:120b` | **dead** | — | — | 2026-12-23 |
| `minimax-m3.1-flash` | **dead** | — | — | 2026-12-23 |
| `kimi-k3.1-pro` | **dead** | — | ctx 1048k | 2026-12-23 |
| `muse-spark-open` | **dead** | — | — | 2026-12-23 |
| `kimi-k2.7-code` | **dead** | — | ctx 262k | 2026-12-23 |
| `deepseek-v4.1-flash:1214` | **dead** | — | — | 2026-12-23 |

</details>

<details><summary><b>cohere</b> — 0/1 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `command-r7b-12-2024` | **deprecated** | 263ms | ctx 128k, tools | 2026-12-23 |

</details>

<details><summary><b>openrouter</b> — 2/14 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `prime-intellect/intellect-4:free` | **dead** | — | ctx 1048k, tools, reasoning | 2026-12-23 |
| `~recursive/flint-latest:free` | **active** | 906ms | — | 2026-12-23 |
| `recursive/flint-v1.1:free` | **active** | 1429ms | ctx 262k, tools, reasoning | 2026-12-23 |
| `scaledown/toolcall:free` | **not-chat** | — | ctx 1000k, tools | 2026-12-23 |
| `liquid/lfm-3-1.7b:free` | **dead** | — | ctx 262k, tools, reasoning | 2026-12-23 |
| `particle-ai/particle-1:free` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-23 |
| `nvidia/nemotron-3.5-super-vl:free` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-23 |
| `~z-ai/glm-latest:free` | **rate-limited** | — | ctx 1048k, tools, reasoning, vision | 2026-12-23 |
| `z-ai/glm-5.3:free` | **rate-limited** | — | ctx 1048k, tools, reasoning | 2026-12-23 |
| `nvidia/nemotron-3.5-lightning:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-23 |
| `nvidia/nemotron-3-ultra-550b-a55b:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-23 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | **dead** | — | ctx 256k, tools, reasoning, vision | 2026-12-23 |
| `google/gemma-4-26b-a4b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-23 |
| `google/gemma-4-31b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-23 |

</details>

<details><summary><b>llm7</b> — 3/10 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `DeepSeek-V4-Flash-0731` | **retired** | — | ctx 1000k | 2026-12-23 |
| `GLM-5.3-Flash` | **not-chat** | — | — | 2026-12-23 |
| `codestral-latest` | **not-chat** | — | — | 2026-12-23 |
| `gemma4:31b` | **active** | 721ms | — | 2026-12-23 |
| `glm-5.2` | **dead** | — | — | 2026-12-23 |
| `gpt-oss:20b` | **active** | 216ms | — | 2026-12-23 |
| `minimax-m2.7` | **not-chat** | — | — | 2026-12-23 |
| `minimax-m3` | **dead** | — | — | 2026-12-23 |
| `mistral-Nemo-Instruct-2407` | **active** | 1098ms | — | 2026-12-23 |
| `nemotron-3-nano:30b` | **not-chat** | — | — | 2026-12-23 |

</details>


## Right model for the right job (verified-active only)

**Long context** (ranked):
1. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 1,048,576 tokens
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1,048,576 tokens
3. `thinkingmachines/inkling-2-mini` (nvidia) — 1,048,576 tokens
4. `thinkingmachines/inkling-2-small` (nvidia) — 1,048,576 tokens
5. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1,000,000 tokens
6. `poolside/laguna-xs-2.1` (nvidia) — 262,144 tokens
7. `ministral-14b-2512` (mistral) — 262,144 tokens
8. `ministral-14b-latest` (mistral) — 262,144 tokens
9. `ministral-8b-2512` (mistral) — 262,144 tokens
10. `ministral-8b-latest` (mistral) — 262,144 tokens
11. `recursive/flint-v1.1:free` (openrouter) — 262,144 tokens
12. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256,000 tokens
13. `codestral-latest` (mistral) — 256,000 tokens
14. `glm-4.7-flash` (zai) — 202,752 tokens
15. `qwen/qwen3.8-27b` (groq) — 131,072 tokens
16. `openai/gpt-oss-120b` (groq) — 131,072 tokens
17. `openai/gpt-oss-20b` (groq) — 131,072 tokens
18. `ministral-3b-2512` (mistral) — 131,072 tokens
19. `ministral-3b-latest` (mistral) — 131,072 tokens
20. `glm-4.5-flash` (zai) — 131,072 tokens
21. `voxtral-small-2507` (mistral) — 32,768 tokens
22. `voxtral-small-latest` (mistral) — 32,768 tokens
23. `allam-2-7b` (groq) — 4,096 tokens

**Speed** (ranked):
1. `qwen/qwen3.8-27b` (groq) — 87ms probe
2. `openai/gpt-oss-120b` (groq) — 140ms probe
3. `gpt-oss:20b` (llm7) — 216ms probe
4. `openai/gpt-oss-20b` (groq) — 219ms probe
5. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 242ms probe
6. `allam-2-7b` (groq) — 294ms probe
7. `poolside/laguna-xs-2.1` (nvidia) — 304ms probe
8. `ministral-3b-2512` (mistral) — 341ms probe
9. `codestral-latest` (mistral) — 349ms probe
10. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 350ms probe
11. `voxtral-small-latest` (mistral) — 361ms probe
12. `voxtral-small-2507` (mistral) — 365ms probe
13. `ministral-8b-2512` (mistral) — 399ms probe
14. `mistral-code-fim-latest` (mistral) — 421ms probe
15. `ministral-8b-latest` (mistral) — 428ms probe
16. `ministral-3b-latest` (mistral) — 446ms probe
17. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 470ms probe
18. `ministral-14b-2512` (mistral) — 562ms probe
19. `thinkingmachines/inkling-2-mini` (nvidia) — 635ms probe
20. `ministral-14b-latest` (mistral) — 640ms probe
21. `gemma4:31b` (llm7) — 721ms probe
22. `~recursive/flint-latest:free` (openrouter) — 906ms probe
23. `mistral-Nemo-Instruct-2407` (llm7) — 1098ms probe
24. `recursive/flint-v1.1:free` (openrouter) — 1429ms probe
25. `glm-4.7-flash` (zai) — 1461ms probe
26. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 4905ms probe
27. `thinkingmachines/inkling-2-small` (nvidia) — 8640ms probe
28. `glm-4.5-flash` (zai) — 8901ms probe

**Tool calling** (ranked):
1. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 1048k ctx
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
3. `thinkingmachines/inkling-2-mini` (nvidia) — 1048k ctx
4. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
5. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1000k ctx
6. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
7. `ministral-14b-2512` (mistral) — 262k ctx
8. `ministral-14b-latest` (mistral) — 262k ctx
9. `ministral-8b-2512` (mistral) — 262k ctx
10. `ministral-8b-latest` (mistral) — 262k ctx
11. `recursive/flint-v1.1:free` (openrouter) — 262k ctx
12. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
13. `codestral-latest` (mistral) — 256k ctx
14. `glm-4.7-flash` (zai) — 202k ctx
15. `qwen/qwen3.8-27b` (groq) — 131k ctx
16. `openai/gpt-oss-120b` (groq) — 131k ctx
17. `openai/gpt-oss-20b` (groq) — 131k ctx
18. `ministral-3b-2512` (mistral) — 131k ctx
19. `ministral-3b-latest` (mistral) — 131k ctx
20. `glm-4.5-flash` (zai) — 131k ctx
21. `voxtral-small-2507` (mistral) — 32k ctx
22. `voxtral-small-latest` (mistral) — 32k ctx

**Reasoning** (ranked):
1. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 1048k ctx
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
3. `thinkingmachines/inkling-2-mini` (nvidia) — 1048k ctx
4. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
5. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1000k ctx
6. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
7. `recursive/flint-v1.1:free` (openrouter) — 262k ctx
8. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
9. `glm-4.7-flash` (zai) — 202k ctx
10. `qwen/qwen3.8-27b` (groq) — 131k ctx
11. `openai/gpt-oss-120b` (groq) — 131k ctx
12. `openai/gpt-oss-20b` (groq) — 131k ctx
13. `glm-4.5-flash` (zai) — 131k ctx

**Vision (image input)** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
2. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
3. `ministral-14b-2512` (mistral) — 262k ctx
4. `ministral-14b-latest` (mistral) — 262k ctx
5. `ministral-8b-2512` (mistral) — 262k ctx
6. `ministral-8b-latest` (mistral) — 262k ctx
7. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
8. `qwen/qwen3.8-27b` (groq) — 131k ctx
9. `ministral-3b-2512` (mistral) — 131k ctx
10. `ministral-3b-latest` (mistral) — 131k ctx

_Not covered by any current lane: embeddings — all lanes are text chat models. These leaderboards apply when such lanes are added._


## Lane quotas (daily snapshot)

Where each lane stands on its free allowance. Quota comes from rate-limit headers captured off the probe responses (zero extra requests), except OpenRouter which needs one daily call to its key endpoint. Keys never leave the private verifier repo; only aggregate remaining counts are published here.

| Lane | Source | Requests remaining | Request limit | Reset / note |
|---|---|---|---|---|
| groq | response-headers | 99 | 100 | resets in 14m24s |
| nvidia | none | — | — | no quota API; dashboard only |
| mistral | response-headers | 58 | 60 |  |
| zai | none | — | — | no quota API; console only |
| ollama | none | — | — | no quota API; settings page only |
| cohere | none | — | — | no documented quota endpoint |
| openrouter | key-endpoint | 100 | 100 | used today: 0 |
| llm7 | none | — | — | no quota endpoint; /v1/models shows tiers only (verified 2026-10-09) |


## Methodology

1. Check [aimodelwatch](https://aimodelwatch.dev) deprecations (free, keyless). Retired models skip the official probe, but a shadow probe still runs daily to audit feed accuracy (see above).
2. Snapshot each lane's `/v1/models` catalog.
3. Probe survivors with a tiny `hi` completion on a real free-tier key. The probe is the ground truth.
4. Three consecutive probe failures -> `unhealthy` (flagged, not silently kept).

## Disclaimer

Independent community resource, not affiliated with any provider. Free tiers change fast — verify before relying on this for anything that matters.
