# Free LLM Models — daily-verified registry

Which free API models actually work *right now*, verified daily with real free-tier keys — not copied from pricing pages.

_Last verified: 2026-12-01T04:33:36Z_

## Models by lane

Full per-lane tables are collapsible below. Statuses: **active** = answered the probe · **deprecated** = works but retirement announced · **retired** = gone per aimodelwatch · **dead/unhealthy** = probe failed (unhealthy = 3+ days) · **not-chat** = not a chat model · **rate-limited** = 429 on probe day.

<details><summary><b>groq</b> — 4/11 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `canopylabs/orpheus-arabic-saudi` | **not-chat** | — | ctx 4k | 2026-12-01 |
| `meta-llama/llama-prompt-guard-2-86m` | **not-chat** | — | ctx 0k | 2026-12-01 |
| `canopylabs/orpheus-v1-english` | **not-chat** | — | ctx 4k | 2026-12-01 |
| `openai/gpt-oss-20b` | **active** | 284ms | ctx 131k, tools, reasoning | 2026-12-01 |
| `qwen/qwen3.8-27b` | **active** | 123ms | ctx 131k, tools, reasoning, vision | 2026-12-01 |
| `allam-2-7b` | **active** | 248ms | ctx 4k | 2026-12-01 |
| `whisper-large-v3-turbo` | **not-chat** | — | ctx 0k | 2026-12-01 |
| `openai/gpt-oss-120b` | **active** | 319ms | ctx 131k, tools, reasoning | 2026-12-01 |
| `meta-llama/llama-prompt-guard-2-22m` | **not-chat** | — | ctx 0k | 2026-12-01 |
| `openai/gpt-oss-safeguard-20b` | **not-chat** | — | ctx 131k, tools, reasoning | 2026-12-01 |
| `whisper-large-v3` | **not-chat** | — | ctx 0k | 2026-12-01 |

</details>

<details><summary><b>nvidia</b> — 11/30 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `bigcode/starcoder2-15b` | **dead** | — | — | 2026-12-01 |
| `fastino/gliner2-pii` | **not-chat** | — | — | 2026-12-01 |
| `google/gemma-3-12b-it` | **dead** | — | ctx 131k, tools, vision | 2026-12-01 |
| `google/gemma-3-4b-it` | **dead** | — | ctx 131k, tools, vision | 2026-12-01 |
| `minimaxai/minimax-m3.1-flash` | **active** | 2123ms | ctx 262k, tools, reasoning, vision | 2026-12-01 |
| `mistralai/mistral-large-4-1t-a52b` | **active** | 429ms | ctx 262k, tools, reasoning, vision | 2026-12-01 |
| `moonshotai/kimi-k3.1-pro` | **active** | 28824ms | ctx 1048k, tools, reasoning, vision | 2026-12-01 |
| `nvidia/ai-synthetic-video-detector` | **dead** | — | — | 2026-12-01 |
| `nvidia/cosmos-reason2-8b` | **dead** | — | ctx 131k, tools, reasoning, vision | 2026-12-01 |
| `nvidia/embed-qa-4` | **not-chat** | — | — | 2026-12-01 |
| `nvidia/ising-calibration-1.5-31b` | **active** | 290ms | — | 2026-12-01 |
| `nvidia/llama-3.1-nemoguard-8b-topic-control` | **not-chat** | — | — | 2026-12-01 |
| `nvidia/llama-3.1-nemotron-safety-guard-8b-v3` | **not-chat** | — | ctx 128k | 2026-12-01 |
| `nvidia/llama-3.2-nemoretriever-1b-vlm-embed-v1` | **not-chat** | — | — | 2026-12-01 |
| `nvidia/llama-3.2-nv-embedqa-1b-v1` | **not-chat** | — | — | 2026-12-01 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | **active** | 365ms | ctx 256k, tools, reasoning, vision | 2026-12-01 |
| `nvidia/nemotron-3-ultra-550b-a55b` | **active** | 504ms | ctx 1000k, tools, reasoning | 2026-12-01 |
| `nvidia/nemotron-3.5-bolt-e4b` | **active** | 357ms | — | 2026-12-01 |
| `nvidia/nemotron-3.5-content-safety` | **not-chat** | — | ctx 128k, reasoning, vision | 2026-12-01 |
| `nvidia/nemotron-3.5-embed-1b` | **not-chat** | — | — | 2026-12-01 |
| `nvidia/nemotron-3.5-embed-8b` | **not-chat** | — | — | 2026-12-01 |
| `nvidia/nemotron-3.5-lightning-30b-a3b` | **active** | 324ms | ctx 262k, tools, reasoning | 2026-12-01 |
| `nvidia/nemotron-3.5-super-vl-120b-a12b` | **active** | 449ms | ctx 1048k, tools, reasoning, vision | 2026-12-01 |
| `nvidia/nv-embedqa-mistral-7b-v2` | **not-chat** | — | — | 2026-12-01 |
| `nvidia/nvclip` | **dead** | — | — | 2026-12-01 |
| `nvidia/riva-translate-4b-instruct-v2` | **dead** | — | — | 2026-12-01 |
| `poolside/laguna-xs-2.1` | **active** | 292ms | ctx 262k, tools, reasoning | 2026-12-01 |
| `snowflake/arctic-embed-l` | **not-chat** | — | — | 2026-12-01 |
| `stepfun-ai/step-5-preview` | **active** | 309ms | ctx 1048k, tools, reasoning, vision | 2026-12-01 |
| `z-ai/glm-5.3-flash` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-01 |

</details>

<details><summary><b>mistral</b> — 10/51 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `codestral-2508` | **active** | 528ms | ctx 256k, tools | 2026-12-01 |
| `codestral-latest` | **active** | 314ms | ctx 256k, tools | 2026-12-01 |
| `mistral-code-latest` | **rate-limited** | — | — | 2026-12-01 |
| `mistral-code-fim-latest` | **rate-limited** | — | — | 2026-12-01 |
| `ministral-14b-2512` | **active** | 469ms | ctx 262k, tools, vision | 2026-12-01 |
| `ministral-14b-latest` | **active** | 366ms | ctx 262k, tools, vision | 2026-12-01 |
| `ministral-3b-2512` | **active** | 566ms | ctx 131k, tools, vision | 2026-12-01 |
| `ministral-3b-latest` | **active** | 295ms | ctx 131k, tools, vision | 2026-12-01 |
| `ministral-8b-2512` | **active** | 315ms | ctx 262k, tools, vision | 2026-12-01 |
| `ministral-8b-latest` | **active** | 303ms | ctx 262k, tools, vision | 2026-12-01 |
| `mistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-01 |
| `mistral-medium` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-01 |
| `mistral-medium-3-5` | **rate-limited** | — | — | 2026-12-01 |
| `mistral-medium-3.5` | **rate-limited** | — | — | 2026-12-01 |
| `mistral-medium-3` | **rate-limited** | — | — | 2026-12-01 |
| `mistral-medium-2604` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-01 |
| `mistral-vibe-cli-latest` | **rate-limited** | — | — | 2026-12-01 |
| `mistral-vibe-cli-with-tools` | **rate-limited** | — | — | 2026-12-01 |
| `magistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-01 |
| `mistral-small-2603` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-01 |
| `mistral-small-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-01 |
| `mistral-vibe-cli-fast` | **rate-limited** | — | — | 2026-12-01 |
| `magistral-small-latest` | **rate-limited** | — | — | 2026-12-01 |
| `voxtral-small-2507` | **active** | 583ms | ctx 32k, tools | 2026-12-01 |
| `voxtral-small-latest` | **active** | 296ms | ctx 32k, tools | 2026-12-01 |
| `codestral-embed` | **not-chat** | — | ctx 8k | 2026-12-01 |
| `codestral-embed-2505` | **not-chat** | — | ctx 8k | 2026-12-01 |
| `mistral-embed-2312` | **not-chat** | — | ctx 8k | 2026-12-01 |
| `mistral-embed` | **not-chat** | — | ctx 8k | 2026-12-01 |
| `mistral-moderation-2603` | **not-chat** | — | — | 2026-12-01 |
| `mistral-ocr-2512` | **not-chat** | — | — | 2026-12-01 |
| `mistral-ocr-3-0` | **not-chat** | — | — | 2026-12-01 |
| `mistral-ocr-3` | **not-chat** | — | — | 2026-12-01 |
| `mistral-ocr-latest` | **not-chat** | — | — | 2026-12-01 |
| `mistral-ocr-4` | **not-chat** | — | — | 2026-12-01 |
| `mistral-ocr-4-1` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-mini-2602` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-mini-latest` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-mini-transcribe-3` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-mini-transcribe-3-0` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-mini-transcribe-realtime-2602` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-mini-realtime-2602` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-mini-realtime-latest` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-mini-transcribe-realtime-3` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-mini-transcribe-realtime-3-0` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-small-transcribe-3` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-small-transcribe-3-0` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-mini-tts-2603` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-mini-tts-latest` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-mini-tts-3-0` | **not-chat** | — | — | 2026-12-01 |
| `voxtral-mini-tts-3` | **not-chat** | — | — | 2026-12-01 |

</details>

<details><summary><b>zai</b> — 2/3 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `glm-4.7-flash` | **rate-limited** | — | ctx 200k, tools, reasoning | 2026-12-01 |
| `glm-4.5-flash` | **active** | 708ms | ctx 131k, tools, reasoning | 2026-12-01 |
| `glm-4.6v-flash` | **active** | 700ms | ctx 128k, tools, reasoning, vision | 2026-12-01 |

</details>

<details><summary><b>ollama</b> — 0/25 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `deepseek-v4.1-flash:1017` | **dead** | — | — | 2026-12-01 |
| `mistral-large-4` | **dead** | — | ctx 1000k | 2026-12-01 |
| `minimax-m3.1-flash` | **dead** | — | — | 2026-12-01 |
| `clef:27b` | **not-chat** | — | — | 2026-12-01 |
| `beam` | **dead** | — | — | 2026-12-01 |
| `inkling-2-small` | **dead** | — | — | 2026-12-01 |
| `deepseek-v4-pro:0813` | **dead** | — | ctx 1000k | 2026-12-01 |
| `gpt-oss:20b` | **dead** | — | — | 2026-12-01 |
| `glm-5.2` | **dead** | — | — | 2026-12-01 |
| `gemma4:31b` | **dead** | — | — | 2026-12-01 |
| `mimo-v2.6-pro` | **dead** | — | — | 2026-12-01 |
| `deepseek-v4.1-flash` | **dead** | — | — | 2026-12-01 |
| `muse-spark-open` | **dead** | — | — | 2026-12-01 |
| `glm-5.3` | **dead** | — | — | 2026-12-01 |
| `kimi-k3` | **dead** | — | ctx 1048k | 2026-12-01 |
| `kimi-k3.1-pro` | **dead** | — | ctx 1048k | 2026-12-01 |
| `hy4` | **dead** | — | — | 2026-12-01 |
| `nemotron-3-ultra` | **dead** | — | — | 2026-12-01 |
| `mimo-v2.6-flash` | **dead** | — | — | 2026-12-01 |
| `kimi-k2.6` | **dead** | — | ctx 262k | 2026-12-01 |
| `kimi-k2.7-code` | **dead** | — | ctx 262k | 2026-12-01 |
| `minimax-m3` | **dead** | — | — | 2026-12-01 |
| `nemotron-3-super` | **dead** | — | — | 2026-12-01 |
| `glm-5.3-flash` | **dead** | — | — | 2026-12-01 |
| `gpt-oss:120b` | **dead** | — | — | 2026-12-01 |

</details>

<details><summary><b>cohere</b> — 0/1 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `command-r7b-12-2024` | **deprecated** | 260ms | ctx 128k, tools | 2026-12-01 |

</details>

<details><summary><b>openrouter</b> — 2/10 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `baidu/ernie-5.5-flash-preview:free` | **active** | 685ms | ctx 1024k, tools, reasoning | 2026-12-01 |
| `liquid/lfm-3-1.7b:free` | **dead** | — | ctx 262k, tools, reasoning | 2026-12-01 |
| `particle-ai/particle-1:free` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-01 |
| `recursive/flint-v1.0:free` | **active** | 1894ms | ctx 262k, tools, reasoning | 2026-12-01 |
| `nvidia/nemotron-3.5-super-vl:free` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-01 |
| `nvidia/nemotron-3.5-lightning:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-01 |
| `nvidia/nemotron-3-ultra-550b-a55b:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-01 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | **dead** | — | ctx 256k, tools, reasoning, vision | 2026-12-01 |
| `google/gemma-4-26b-a4b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-01 |
| `google/gemma-4-31b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-01 |

</details>

<details><summary><b>llm7</b> — 3/10 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `DeepSeek-V4-Flash-0731` | **retired** | — | ctx 1000k | 2026-12-01 |
| `GLM-5.3-Flash` | **not-chat** | — | — | 2026-12-01 |
| `codestral-latest` | **active** | 553ms | — | 2026-12-01 |
| `gemma4:31b` | **dead** | — | — | 2026-12-01 |
| `glm-5.2` | **dead** | — | — | 2026-12-01 |
| `gpt-oss:20b` | **active** | 696ms | — | 2026-12-01 |
| `minimax-m2.7` | **not-chat** | — | — | 2026-12-01 |
| `minimax-m3` | **dead** | — | — | 2026-12-01 |
| `mistral-Nemo-Instruct-2407` | **active** | 227ms | — | 2026-12-01 |
| `nemotron-3-nano:30b` | **not-chat** | — | — | 2026-12-01 |

</details>


## Right model for the right job (verified-active only)

**Long context** (ranked):
1. `moonshotai/kimi-k3.1-pro` (nvidia) — 1,048,576 tokens
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1,048,576 tokens
3. `stepfun-ai/step-5-preview` (nvidia) — 1,048,576 tokens
4. `baidu/ernie-5.5-flash-preview:free` (openrouter) — 1,024,000 tokens
5. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1,000,000 tokens
6. `minimaxai/minimax-m3.1-flash` (nvidia) — 262,144 tokens
7. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 262,144 tokens
8. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 262,144 tokens
9. `poolside/laguna-xs-2.1` (nvidia) — 262,144 tokens
10. `ministral-14b-2512` (mistral) — 262,144 tokens
11. `ministral-14b-latest` (mistral) — 262,144 tokens
12. `ministral-8b-2512` (mistral) — 262,144 tokens
13. `ministral-8b-latest` (mistral) — 262,144 tokens
14. `recursive/flint-v1.0:free` (openrouter) — 262,144 tokens
15. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256,000 tokens
16. `codestral-2508` (mistral) — 256,000 tokens
17. `codestral-latest` (mistral) — 256,000 tokens
18. `openai/gpt-oss-20b` (groq) — 131,072 tokens
19. `qwen/qwen3.8-27b` (groq) — 131,072 tokens
20. `openai/gpt-oss-120b` (groq) — 131,072 tokens
21. `ministral-3b-2512` (mistral) — 131,072 tokens
22. `ministral-3b-latest` (mistral) — 131,072 tokens
23. `glm-4.5-flash` (zai) — 131,072 tokens
24. `glm-4.6v-flash` (zai) — 128,000 tokens
25. `voxtral-small-2507` (mistral) — 32,768 tokens
26. `voxtral-small-latest` (mistral) — 32,768 tokens
27. `allam-2-7b` (groq) — 4,096 tokens

**Speed** (ranked):
1. `qwen/qwen3.8-27b` (groq) — 123ms probe
2. `mistral-Nemo-Instruct-2407` (llm7) — 227ms probe
3. `allam-2-7b` (groq) — 248ms probe
4. `openai/gpt-oss-20b` (groq) — 284ms probe
5. `nvidia/ising-calibration-1.5-31b` (nvidia) — 290ms probe
6. `poolside/laguna-xs-2.1` (nvidia) — 292ms probe
7. `ministral-3b-latest` (mistral) — 295ms probe
8. `voxtral-small-latest` (mistral) — 296ms probe
9. `ministral-8b-latest` (mistral) — 303ms probe
10. `stepfun-ai/step-5-preview` (nvidia) — 309ms probe
11. `codestral-latest` (mistral) — 314ms probe
12. `ministral-8b-2512` (mistral) — 315ms probe
13. `openai/gpt-oss-120b` (groq) — 319ms probe
14. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 324ms probe
15. `nvidia/nemotron-3.5-bolt-e4b` (nvidia) — 357ms probe
16. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 365ms probe
17. `ministral-14b-latest` (mistral) — 366ms probe
18. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 429ms probe
19. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 449ms probe
20. `ministral-14b-2512` (mistral) — 469ms probe
21. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 504ms probe
22. `codestral-2508` (mistral) — 528ms probe
23. `codestral-latest` (llm7) — 553ms probe
24. `ministral-3b-2512` (mistral) — 566ms probe
25. `voxtral-small-2507` (mistral) — 583ms probe
26. `baidu/ernie-5.5-flash-preview:free` (openrouter) — 685ms probe
27. `gpt-oss:20b` (llm7) — 696ms probe
28. `glm-4.6v-flash` (zai) — 700ms probe
29. `glm-4.5-flash` (zai) — 708ms probe
30. `recursive/flint-v1.0:free` (openrouter) — 1894ms probe
31. `minimaxai/minimax-m3.1-flash` (nvidia) — 2123ms probe
32. `moonshotai/kimi-k3.1-pro` (nvidia) — 28824ms probe

**Tool calling** (ranked):
1. `moonshotai/kimi-k3.1-pro` (nvidia) — 1048k ctx
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
3. `stepfun-ai/step-5-preview` (nvidia) — 1048k ctx
4. `baidu/ernie-5.5-flash-preview:free` (openrouter) — 1024k ctx
5. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1000k ctx
6. `minimaxai/minimax-m3.1-flash` (nvidia) — 262k ctx
7. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 262k ctx
8. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 262k ctx
9. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
10. `ministral-14b-2512` (mistral) — 262k ctx
11. `ministral-14b-latest` (mistral) — 262k ctx
12. `ministral-8b-2512` (mistral) — 262k ctx
13. `ministral-8b-latest` (mistral) — 262k ctx
14. `recursive/flint-v1.0:free` (openrouter) — 262k ctx
15. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
16. `codestral-2508` (mistral) — 256k ctx
17. `codestral-latest` (mistral) — 256k ctx
18. `openai/gpt-oss-20b` (groq) — 131k ctx
19. `qwen/qwen3.8-27b` (groq) — 131k ctx
20. `openai/gpt-oss-120b` (groq) — 131k ctx
21. `ministral-3b-2512` (mistral) — 131k ctx
22. `ministral-3b-latest` (mistral) — 131k ctx
23. `glm-4.5-flash` (zai) — 131k ctx
24. `glm-4.6v-flash` (zai) — 128k ctx
25. `voxtral-small-2507` (mistral) — 32k ctx
26. `voxtral-small-latest` (mistral) — 32k ctx

**Reasoning** (ranked):
1. `moonshotai/kimi-k3.1-pro` (nvidia) — 1048k ctx
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
3. `stepfun-ai/step-5-preview` (nvidia) — 1048k ctx
4. `baidu/ernie-5.5-flash-preview:free` (openrouter) — 1024k ctx
5. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1000k ctx
6. `minimaxai/minimax-m3.1-flash` (nvidia) — 262k ctx
7. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 262k ctx
8. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 262k ctx
9. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
10. `recursive/flint-v1.0:free` (openrouter) — 262k ctx
11. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
12. `openai/gpt-oss-20b` (groq) — 131k ctx
13. `qwen/qwen3.8-27b` (groq) — 131k ctx
14. `openai/gpt-oss-120b` (groq) — 131k ctx
15. `glm-4.5-flash` (zai) — 131k ctx
16. `glm-4.6v-flash` (zai) — 128k ctx

**Vision (image input)** (ranked):
1. `moonshotai/kimi-k3.1-pro` (nvidia) — 1048k ctx
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
3. `stepfun-ai/step-5-preview` (nvidia) — 1048k ctx
4. `minimaxai/minimax-m3.1-flash` (nvidia) — 262k ctx
5. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 262k ctx
6. `ministral-14b-2512` (mistral) — 262k ctx
7. `ministral-14b-latest` (mistral) — 262k ctx
8. `ministral-8b-2512` (mistral) — 262k ctx
9. `ministral-8b-latest` (mistral) — 262k ctx
10. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
11. `qwen/qwen3.8-27b` (groq) — 131k ctx
12. `ministral-3b-2512` (mistral) — 131k ctx
13. `ministral-3b-latest` (mistral) — 131k ctx
14. `glm-4.6v-flash` (zai) — 128k ctx

_Not covered by any current lane: embeddings — all lanes are text chat models. These leaderboards apply when such lanes are added._


## Lane quotas (daily snapshot)

Where each lane stands on its free allowance. Quota comes from rate-limit headers captured off the probe responses (zero extra requests), except OpenRouter which needs one daily call to its key endpoint. Keys never leave the private verifier repo; only aggregate remaining counts are published here.

| Lane | Source | Requests remaining | Request limit | Reset / note |
|---|---|---|---|---|
| groq | response-headers | 999 | 1000 | resets in 1m26.4s |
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
