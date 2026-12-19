# Free LLM Models — daily-verified registry

Which free API models actually work *right now*, verified daily with real free-tier keys — not copied from pricing pages.

_Last verified: 2026-12-19T18:10:26Z_

## Models by lane

Full per-lane tables are collapsible below. Statuses: **active** = answered the probe · **deprecated** = works but retirement announced · **retired** = gone per aimodelwatch · **dead/unhealthy** = probe failed (unhealthy = 3+ days) · **not-chat** = not a chat model · **rate-limited** = 429 on probe day.

<details><summary><b>groq</b> — 4/11 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `whisper-large-v3` | **not-chat** | — | ctx 0k | 2026-12-19 |
| `qwen/qwen3.8-27b` | **active** | 138ms | ctx 131k, tools, reasoning, vision | 2026-12-19 |
| `openai/gpt-oss-safeguard-20b` | **not-chat** | — | ctx 131k, tools, reasoning | 2026-12-19 |
| `openai/gpt-oss-20b` | **active** | 205ms | ctx 131k, tools, reasoning | 2026-12-19 |
| `allam-2-7b` | **active** | 289ms | ctx 4k | 2026-12-19 |
| `meta-llama/llama-prompt-guard-2-22m` | **not-chat** | — | ctx 0k | 2026-12-19 |
| `whisper-large-v3-turbo` | **not-chat** | — | ctx 0k | 2026-12-19 |
| `canopylabs/orpheus-arabic-saudi` | **not-chat** | — | ctx 4k | 2026-12-19 |
| `meta-llama/llama-prompt-guard-2-86m` | **not-chat** | — | ctx 0k | 2026-12-19 |
| `openai/gpt-oss-120b` | **active** | 219ms | ctx 131k, tools, reasoning | 2026-12-19 |
| `canopylabs/orpheus-v1-english` | **not-chat** | — | ctx 4k | 2026-12-19 |

</details>

<details><summary><b>nvidia</b> — 7/33 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `bigcode/starcoder2-15b` | **dead** | — | — | 2026-12-19 |
| `fastino/gliner2-pii` | **dead** | — | — | 2026-12-19 |
| `google/gemma-3-12b-it` | **dead** | — | — | 2026-12-19 |
| `google/gemma-3-4b-it` | **dead** | — | — | 2026-12-19 |
| `minimaxai/minimax-m3.1-flash` | **dead** | — | ctx 262k, tools, reasoning, vision | 2026-12-19 |
| `moonshotai/kimi-k3.1-pro` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-19 |
| `nvidia/ai-synthetic-video-detector` | **not-chat** | — | — | 2026-12-19 |
| `nvidia/cosmos-reason2-8b` | **dead** | — | — | 2026-12-19 |
| `nvidia/embed-qa-4` | **not-chat** | — | — | 2026-12-19 |
| `nvidia/ising-calibration-1.5-31b` | **not-chat** | — | ctx 131k, vision | 2026-12-19 |
| `nvidia/llama-3.1-nemoguard-8b-topic-control` | **not-chat** | — | — | 2026-12-19 |
| `nvidia/llama-3.1-nemotron-safety-guard-8b-v3` | **not-chat** | — | ctx 8k | 2026-12-19 |
| `nvidia/llama-3.2-nemoretriever-1b-vlm-embed-v1` | **not-chat** | — | — | 2026-12-19 |
| `nvidia/llama-3.2-nv-embedqa-1b-v1` | **not-chat** | — | — | 2026-12-19 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | **active** | 311ms | ctx 256k, tools, reasoning, vision | 2026-12-19 |
| `nvidia/nemotron-3-ultra-550b-a55b` | **not-chat** | — | ctx 1000k, tools, reasoning | 2026-12-19 |
| `nvidia/nemotron-3.5-bolt-e4b` | **dead** | — | ctx 65k, tools, reasoning | 2026-12-19 |
| `nvidia/nemotron-3.5-decision-8b` | **dead** | — | — | 2026-12-19 |
| `nvidia/nemotron-3.5-embed-1b` | **not-chat** | — | — | 2026-12-19 |
| `nvidia/nemotron-3.5-embed-8b` | **not-chat** | — | — | 2026-12-19 |
| `nvidia/nemotron-3.5-lightning-30b-a3b` | **active** | 281ms | ctx 1048k, tools, reasoning | 2026-12-19 |
| `nvidia/nemotron-3.5-super-vl-120b-a12b` | **active** | 530ms | ctx 1048k, tools, reasoning, vision | 2026-12-19 |
| `nvidia/nv-embedqa-mistral-7b-v2` | **not-chat** | — | — | 2026-12-19 |
| `nvidia/nvclip` | **dead** | — | — | 2026-12-19 |
| `nvidia/riva-translate-4b-instruct-v2` | **dead** | — | ctx 8k | 2026-12-19 |
| `perplexity-ai/pplx-decider-v1.3` | **dead** | — | — | 2026-12-19 |
| `poolside/laguna-xs-2.1` | **active** | 5136ms | ctx 262k, tools, reasoning | 2026-12-19 |
| `qwen/qwen4-35b-a3b` | **active** | 26245ms | ctx 1048k, tools, reasoning, vision | 2026-12-19 |
| `snowflake/arctic-embed-l` | **not-chat** | — | — | 2026-12-19 |
| `stepfun-ai/step-5-preview` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-19 |
| `thinkingmachines/inkling-2-mini` | **active** | 1109ms | ctx 1048k, tools, reasoning | 2026-12-19 |
| `thinkingmachines/inkling-2-small` | **active** | 22469ms | ctx 1048k, tools, reasoning, vision | 2026-12-19 |
| `z-ai/glm-5.3-flash` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-19 |

</details>

<details><summary><b>mistral</b> — 10/51 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `codestral-2508` | **active** | 347ms | ctx 256k, tools | 2026-12-19 |
| `codestral-latest` | **active** | 324ms | ctx 256k, tools | 2026-12-19 |
| `mistral-code-latest` | **rate-limited** | — | — | 2026-12-19 |
| `mistral-code-fim-latest` | **rate-limited** | — | — | 2026-12-19 |
| `ministral-14b-2512` | **active** | 351ms | ctx 262k, tools, vision | 2026-12-19 |
| `ministral-14b-latest` | **active** | 413ms | ctx 262k, tools, vision | 2026-12-19 |
| `ministral-3b-2512` | **active** | 309ms | ctx 131k, tools, vision | 2026-12-19 |
| `ministral-3b-latest` | **active** | 336ms | ctx 131k, tools, vision | 2026-12-19 |
| `ministral-8b-2512` | **active** | 337ms | ctx 262k, tools, vision | 2026-12-19 |
| `ministral-8b-latest` | **active** | 397ms | ctx 262k, tools, vision | 2026-12-19 |
| `mistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-19 |
| `mistral-medium` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-19 |
| `mistral-medium-3-5` | **rate-limited** | — | — | 2026-12-19 |
| `mistral-medium-3.5` | **rate-limited** | — | — | 2026-12-19 |
| `mistral-medium-3` | **rate-limited** | — | — | 2026-12-19 |
| `mistral-medium-2604` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-19 |
| `mistral-vibe-cli-latest` | **rate-limited** | — | — | 2026-12-19 |
| `mistral-vibe-cli-with-tools` | **rate-limited** | — | — | 2026-12-19 |
| `magistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-19 |
| `mistral-small-2603` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-19 |
| `mistral-small-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-19 |
| `mistral-vibe-cli-fast` | **rate-limited** | — | — | 2026-12-19 |
| `magistral-small-latest` | **rate-limited** | — | — | 2026-12-19 |
| `voxtral-small-2507` | **active** | 302ms | ctx 32k, tools | 2026-12-19 |
| `voxtral-small-latest` | **active** | 336ms | ctx 32k, tools | 2026-12-19 |
| `codestral-embed` | **not-chat** | — | ctx 8k | 2026-12-19 |
| `codestral-embed-2505` | **not-chat** | — | ctx 8k | 2026-12-19 |
| `mistral-embed-2312` | **not-chat** | — | ctx 8k | 2026-12-19 |
| `mistral-embed` | **not-chat** | — | ctx 8k | 2026-12-19 |
| `mistral-moderation-2603` | **not-chat** | — | — | 2026-12-19 |
| `mistral-ocr-2512` | **not-chat** | — | — | 2026-12-19 |
| `mistral-ocr-3-0` | **not-chat** | — | — | 2026-12-19 |
| `mistral-ocr-3` | **not-chat** | — | — | 2026-12-19 |
| `mistral-ocr-latest` | **not-chat** | — | — | 2026-12-19 |
| `mistral-ocr-4` | **not-chat** | — | — | 2026-12-19 |
| `mistral-ocr-4-1` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-mini-2602` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-mini-latest` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-mini-transcribe-3` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-mini-transcribe-3-0` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-mini-transcribe-realtime-2602` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-mini-realtime-2602` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-mini-realtime-latest` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-mini-transcribe-realtime-3` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-mini-transcribe-realtime-3-0` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-small-transcribe-3` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-small-transcribe-3-0` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-mini-tts-2603` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-mini-tts-latest` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-mini-tts-3-0` | **not-chat** | — | — | 2026-12-19 |
| `voxtral-mini-tts-3` | **not-chat** | — | — | 2026-12-19 |

</details>

<details><summary><b>zai</b> — 1/3 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `glm-4.7-flash` | **rate-limited** | — | ctx 202k, tools, reasoning | 2026-12-19 |
| `glm-4.5-flash` | **active** | 28316ms | ctx 131k, tools, reasoning | 2026-12-19 |
| `glm-4.6v-flash` | **rate-limited** | — | ctx 131k, tools, reasoning, vision | 2026-12-19 |

</details>

<details><summary><b>ollama</b> — 0/29 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `glm-5.4` | **dead** | — | — | 2026-12-19 |
| `kimi-k3` | **dead** | — | ctx 1048k | 2026-12-19 |
| `glm-5.2` | **dead** | — | — | 2026-12-19 |
| `mimo-v2.6-pro` | **dead** | — | — | 2026-12-19 |
| `nemotron-3-ultra` | **dead** | — | — | 2026-12-19 |
| `hy4` | **dead** | — | — | 2026-12-19 |
| `deepseek-v4.1-flash:1017` | **dead** | — | — | 2026-12-19 |
| `glm-5.3-flash` | **dead** | — | — | 2026-12-19 |
| `beam` | **dead** | — | — | 2026-12-19 |
| `inkling-2-small` | **dead** | — | — | 2026-12-19 |
| `gpt-oss:120b` | **dead** | — | — | 2026-12-19 |
| `nemotron-3-super` | **dead** | — | — | 2026-12-19 |
| `ergo` | **dead** | — | — | 2026-12-19 |
| `glm-5.3` | **dead** | — | — | 2026-12-19 |
| `deepseek-v4.1-flash` | **dead** | — | — | 2026-12-19 |
| `deepseek-v4.1-flash:1214` | **dead** | — | — | 2026-12-19 |
| `muse-spark-open` | **dead** | — | — | 2026-12-19 |
| `kimi-k2.6` | **dead** | — | ctx 262k | 2026-12-19 |
| `deepseek-v4-pro:0813` | **dead** | — | ctx 1000k | 2026-12-19 |
| `gpt-oss:20b` | **dead** | — | — | 2026-12-19 |
| `mistral-large-4` | **dead** | — | ctx 1000k | 2026-12-19 |
| `kimi-k2.7-code` | **dead** | — | ctx 262k | 2026-12-19 |
| `clef:27b` | **not-chat** | — | — | 2026-12-19 |
| `clef-2:35b-a3b` | **not-chat** | — | — | 2026-12-19 |
| `kimi-k3.1-pro` | **dead** | — | ctx 1048k | 2026-12-19 |
| `mimo-v2.6-flash` | **dead** | — | — | 2026-12-19 |
| `minimax-m3` | **dead** | — | — | 2026-12-19 |
| `gemma4:31b` | **dead** | — | — | 2026-12-19 |
| `minimax-m3.1-flash` | **dead** | — | — | 2026-12-19 |

</details>

<details><summary><b>cohere</b> — 0/1 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `command-r7b-12-2024` | **deprecated** | 264ms | ctx 128k, tools | 2026-12-19 |

</details>

<details><summary><b>openrouter</b> — 2/14 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `prime-intellect/intellect-4:free` | **dead** | — | ctx 1048k, tools, reasoning | 2026-12-19 |
| `scaledown/toolcall-fast:free` | **not-chat** | — | ctx 100k, tools | 2026-12-19 |
| `~recursive/flint-latest:free` | **active** | 552ms | — | 2026-12-19 |
| `recursive/flint-v1.1:free` | **active** | 800ms | ctx 262k, tools, reasoning | 2026-12-19 |
| `scaledown/toolcall:free` | **not-chat** | — | ctx 1000k, tools | 2026-12-19 |
| `liquid/lfm-3-1.7b:free` | **dead** | — | ctx 262k, tools, reasoning | 2026-12-19 |
| `nvidia/nemotron-3.5-super-vl:free` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-19 |
| `~z-ai/glm-latest:free` | **rate-limited** | — | ctx 1048k, tools, reasoning, vision | 2026-12-19 |
| `z-ai/glm-5.3:free` | **rate-limited** | — | ctx 1048k, tools, reasoning | 2026-12-19 |
| `nvidia/nemotron-3.5-lightning:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-19 |
| `nvidia/nemotron-3-ultra-550b-a55b:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-19 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | **dead** | — | ctx 256k, tools, reasoning, vision | 2026-12-19 |
| `google/gemma-4-26b-a4b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-19 |
| `google/gemma-4-31b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-19 |

</details>

<details><summary><b>llm7</b> — 3/10 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `DeepSeek-V4-Flash-0731` | **retired** | — | ctx 1000k | 2026-12-19 |
| `GLM-5.3-Flash` | **not-chat** | — | — | 2026-12-19 |
| `codestral-latest` | **not-chat** | — | — | 2026-12-19 |
| `gemma4:31b` | **active** | 908ms | — | 2026-12-19 |
| `glm-5.2` | **dead** | — | — | 2026-12-19 |
| `gpt-oss:20b` | **active** | 760ms | — | 2026-12-19 |
| `minimax-m2.7` | **not-chat** | — | — | 2026-12-19 |
| `minimax-m3` | **dead** | — | — | 2026-12-19 |
| `mistral-Nemo-Instruct-2407` | **active** | 554ms | — | 2026-12-19 |
| `nemotron-3-nano:30b` | **not-chat** | — | — | 2026-12-19 |

</details>


## Right model for the right job (verified-active only)

**Long context** (ranked):
1. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 1,048,576 tokens
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1,048,576 tokens
3. `qwen/qwen4-35b-a3b` (nvidia) — 1,048,576 tokens
4. `thinkingmachines/inkling-2-mini` (nvidia) — 1,048,576 tokens
5. `thinkingmachines/inkling-2-small` (nvidia) — 1,048,576 tokens
6. `poolside/laguna-xs-2.1` (nvidia) — 262,144 tokens
7. `ministral-14b-2512` (mistral) — 262,144 tokens
8. `ministral-14b-latest` (mistral) — 262,144 tokens
9. `ministral-8b-2512` (mistral) — 262,144 tokens
10. `ministral-8b-latest` (mistral) — 262,144 tokens
11. `recursive/flint-v1.1:free` (openrouter) — 262,144 tokens
12. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256,000 tokens
13. `codestral-2508` (mistral) — 256,000 tokens
14. `codestral-latest` (mistral) — 256,000 tokens
15. `qwen/qwen3.8-27b` (groq) — 131,072 tokens
16. `openai/gpt-oss-20b` (groq) — 131,072 tokens
17. `openai/gpt-oss-120b` (groq) — 131,072 tokens
18. `ministral-3b-2512` (mistral) — 131,072 tokens
19. `ministral-3b-latest` (mistral) — 131,072 tokens
20. `glm-4.5-flash` (zai) — 131,072 tokens
21. `voxtral-small-2507` (mistral) — 32,768 tokens
22. `voxtral-small-latest` (mistral) — 32,768 tokens
23. `allam-2-7b` (groq) — 4,096 tokens

**Speed** (ranked):
1. `qwen/qwen3.8-27b` (groq) — 138ms probe
2. `openai/gpt-oss-20b` (groq) — 205ms probe
3. `openai/gpt-oss-120b` (groq) — 219ms probe
4. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 281ms probe
5. `allam-2-7b` (groq) — 289ms probe
6. `voxtral-small-2507` (mistral) — 302ms probe
7. `ministral-3b-2512` (mistral) — 309ms probe
8. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 311ms probe
9. `codestral-latest` (mistral) — 324ms probe
10. `ministral-3b-latest` (mistral) — 336ms probe
11. `voxtral-small-latest` (mistral) — 336ms probe
12. `ministral-8b-2512` (mistral) — 337ms probe
13. `codestral-2508` (mistral) — 347ms probe
14. `ministral-14b-2512` (mistral) — 351ms probe
15. `ministral-8b-latest` (mistral) — 397ms probe
16. `ministral-14b-latest` (mistral) — 413ms probe
17. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 530ms probe
18. `~recursive/flint-latest:free` (openrouter) — 552ms probe
19. `mistral-Nemo-Instruct-2407` (llm7) — 554ms probe
20. `gpt-oss:20b` (llm7) — 760ms probe
21. `recursive/flint-v1.1:free` (openrouter) — 800ms probe
22. `gemma4:31b` (llm7) — 908ms probe
23. `thinkingmachines/inkling-2-mini` (nvidia) — 1109ms probe
24. `poolside/laguna-xs-2.1` (nvidia) — 5136ms probe
25. `thinkingmachines/inkling-2-small` (nvidia) — 22469ms probe
26. `qwen/qwen4-35b-a3b` (nvidia) — 26245ms probe
27. `glm-4.5-flash` (zai) — 28316ms probe

**Tool calling** (ranked):
1. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 1048k ctx
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
3. `qwen/qwen4-35b-a3b` (nvidia) — 1048k ctx
4. `thinkingmachines/inkling-2-mini` (nvidia) — 1048k ctx
5. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
6. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
7. `ministral-14b-2512` (mistral) — 262k ctx
8. `ministral-14b-latest` (mistral) — 262k ctx
9. `ministral-8b-2512` (mistral) — 262k ctx
10. `ministral-8b-latest` (mistral) — 262k ctx
11. `recursive/flint-v1.1:free` (openrouter) — 262k ctx
12. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
13. `codestral-2508` (mistral) — 256k ctx
14. `codestral-latest` (mistral) — 256k ctx
15. `qwen/qwen3.8-27b` (groq) — 131k ctx
16. `openai/gpt-oss-20b` (groq) — 131k ctx
17. `openai/gpt-oss-120b` (groq) — 131k ctx
18. `ministral-3b-2512` (mistral) — 131k ctx
19. `ministral-3b-latest` (mistral) — 131k ctx
20. `glm-4.5-flash` (zai) — 131k ctx
21. `voxtral-small-2507` (mistral) — 32k ctx
22. `voxtral-small-latest` (mistral) — 32k ctx

**Reasoning** (ranked):
1. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 1048k ctx
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
3. `qwen/qwen4-35b-a3b` (nvidia) — 1048k ctx
4. `thinkingmachines/inkling-2-mini` (nvidia) — 1048k ctx
5. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
6. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
7. `recursive/flint-v1.1:free` (openrouter) — 262k ctx
8. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
9. `qwen/qwen3.8-27b` (groq) — 131k ctx
10. `openai/gpt-oss-20b` (groq) — 131k ctx
11. `openai/gpt-oss-120b` (groq) — 131k ctx
12. `glm-4.5-flash` (zai) — 131k ctx

**Vision (image input)** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
2. `qwen/qwen4-35b-a3b` (nvidia) — 1048k ctx
3. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
4. `ministral-14b-2512` (mistral) — 262k ctx
5. `ministral-14b-latest` (mistral) — 262k ctx
6. `ministral-8b-2512` (mistral) — 262k ctx
7. `ministral-8b-latest` (mistral) — 262k ctx
8. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
9. `qwen/qwen3.8-27b` (groq) — 131k ctx
10. `ministral-3b-2512` (mistral) — 131k ctx
11. `ministral-3b-latest` (mistral) — 131k ctx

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
