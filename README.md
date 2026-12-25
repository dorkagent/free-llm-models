# Free LLM Models — daily-verified registry

Which free API models actually work *right now*, verified daily with real free-tier keys — not copied from pricing pages.

_Last verified: 2026-12-25T19:39:22Z_

## Models by lane

Full per-lane tables are collapsible below. Statuses: **active** = answered the probe · **deprecated** = works but retirement announced · **retired** = gone per aimodelwatch · **dead/unhealthy** = probe failed (unhealthy = 3+ days) · **not-chat** = not a chat model · **rate-limited** = 429 on probe day.

<details><summary><b>groq</b> — 4/11 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `whisper-large-v3` | **not-chat** | — | ctx 0k | 2026-12-25 |
| `canopylabs/orpheus-arabic-saudi` | **not-chat** | — | ctx 4k | 2026-12-25 |
| `qwen/qwen3.8-27b` | **active** | 88ms | ctx 131k, tools, reasoning, vision | 2026-12-25 |
| `meta-llama/llama-prompt-guard-2-22m` | **not-chat** | — | ctx 0k | 2026-12-25 |
| `openai/gpt-oss-safeguard-20b` | **not-chat** | — | ctx 131k, tools, reasoning | 2026-12-25 |
| `whisper-large-v3-turbo` | **not-chat** | — | ctx 0k | 2026-12-25 |
| `canopylabs/orpheus-v1-english` | **not-chat** | — | ctx 4k | 2026-12-25 |
| `openai/gpt-oss-120b` | **active** | 225ms | ctx 131k, tools, reasoning | 2026-12-25 |
| `allam-2-7b` | **active** | 260ms | ctx 4k | 2026-12-25 |
| `meta-llama/llama-prompt-guard-2-86m` | **not-chat** | — | ctx 0k | 2026-12-25 |
| `openai/gpt-oss-20b` | **active** | 236ms | ctx 131k, tools, reasoning | 2026-12-25 |

</details>

<details><summary><b>nvidia</b> — 5/33 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `bigcode/starcoder2-15b` | **dead** | — | — | 2026-12-25 |
| `fastino/gliner2-pii` | **dead** | — | — | 2026-12-25 |
| `google/gemma-3-12b-it` | **dead** | — | — | 2026-12-25 |
| `google/gemma-3-4b-it` | **dead** | — | — | 2026-12-25 |
| `minimaxai/minimax-m3.1-flash` | **dead** | — | ctx 262k, tools, reasoning, vision | 2026-12-25 |
| `moonshotai/kimi-k3.1-pro` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-25 |
| `nvidia/ai-synthetic-video-detector` | **dead** | — | — | 2026-12-25 |
| `nvidia/cosmos-reason2-8b` | **dead** | — | — | 2026-12-25 |
| `nvidia/embed-qa-4` | **not-chat** | — | — | 2026-12-25 |
| `nvidia/ising-calibration-1.5-31b` | **not-chat** | — | ctx 131k, vision | 2026-12-25 |
| `nvidia/llama-3.1-nemoguard-8b-topic-control` | **not-chat** | — | — | 2026-12-25 |
| `nvidia/llama-3.1-nemotron-safety-guard-8b-v3` | **not-chat** | — | ctx 8k | 2026-12-25 |
| `nvidia/llama-3.2-nemoretriever-1b-vlm-embed-v1` | **not-chat** | — | — | 2026-12-25 |
| `nvidia/llama-3.2-nv-embedqa-1b-v1` | **not-chat** | — | — | 2026-12-25 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | **active** | 497ms | ctx 256k, tools, reasoning, vision | 2026-12-25 |
| `nvidia/nemotron-3-ultra-550b-a55b` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-25 |
| `nvidia/nemotron-3.5-bolt-e4b` | **dead** | — | ctx 65k, tools, reasoning | 2026-12-25 |
| `nvidia/nemotron-3.5-decision-8b` | **dead** | — | — | 2026-12-25 |
| `nvidia/nemotron-3.5-embed-1b` | **not-chat** | — | — | 2026-12-25 |
| `nvidia/nemotron-3.5-embed-8b` | **not-chat** | — | — | 2026-12-25 |
| `nvidia/nemotron-3.5-lightning-30b-a3b` | **active** | 744ms | ctx 1048k, tools, reasoning | 2026-12-25 |
| `nvidia/nemotron-3.5-super-vl-120b-a12b` | **active** | 439ms | ctx 1048k, tools, reasoning, vision | 2026-12-25 |
| `nvidia/nv-embedqa-mistral-7b-v2` | **not-chat** | — | — | 2026-12-25 |
| `nvidia/nvclip` | **dead** | — | — | 2026-12-25 |
| `nvidia/riva-translate-4b-instruct-v2` | **dead** | — | ctx 8k | 2026-12-25 |
| `perplexity-ai/pplx-decider-v1.3` | **dead** | — | — | 2026-12-25 |
| `poolside/laguna-xs-2.1` | **active** | 4981ms | ctx 262k, tools, reasoning | 2026-12-25 |
| `qwen/qwen4-35b-a3b` | **active** | 1753ms | ctx 1048k, tools, reasoning, vision | 2026-12-25 |
| `snowflake/arctic-embed-l` | **not-chat** | — | — | 2026-12-25 |
| `stepfun-ai/step-5-preview` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-25 |
| `thinkingmachines/inkling-2-mini` | **dead** | — | ctx 1048k, tools, reasoning | 2026-12-25 |
| `thinkingmachines/inkling-2-small` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-25 |
| `z-ai/glm-5.3-flash` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-25 |

</details>

<details><summary><b>mistral</b> — 9/55 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `codestral-2508` | **deprecated** | 716ms | ctx 256k, tools | 2026-12-25 |
| `codestral-latest` | **active** | 398ms | ctx 256k, tools | 2026-12-25 |
| `mistral-code-latest` | **rate-limited** | — | — | 2026-12-25 |
| `mistral-code-fim-latest` | **rate-limited** | — | — | 2026-12-25 |
| `ministral-14b-2512` | **active** | 587ms | ctx 262k, tools, vision | 2026-12-25 |
| `ministral-14b-latest` | **active** | 399ms | ctx 262k, tools, vision | 2026-12-25 |
| `ministral-3b-2512` | **active** | 394ms | ctx 131k, tools, vision | 2026-12-25 |
| `ministral-3b-latest` | **active** | 325ms | ctx 131k, tools, vision | 2026-12-25 |
| `ministral-8b-2512` | **active** | 506ms | ctx 262k, tools, vision | 2026-12-25 |
| `ministral-8b-latest` | **active** | 403ms | ctx 262k, tools, vision | 2026-12-25 |
| `mistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-25 |
| `mistral-medium` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-25 |
| `mistral-medium-3-5` | **rate-limited** | — | — | 2026-12-25 |
| `mistral-medium-3.5` | **rate-limited** | — | — | 2026-12-25 |
| `mistral-medium-3` | **rate-limited** | — | — | 2026-12-25 |
| `mistral-medium-2604` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-25 |
| `mistral-vibe-cli-latest` | **rate-limited** | — | — | 2026-12-25 |
| `mistral-vibe-cli-with-tools` | **rate-limited** | — | — | 2026-12-25 |
| `magistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-25 |
| `mistral-small-2603` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-25 |
| `mistral-small-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-25 |
| `mistral-vibe-cli-fast` | **rate-limited** | — | — | 2026-12-25 |
| `magistral-small-latest` | **rate-limited** | — | — | 2026-12-25 |
| `voxtral-small-2507` | **active** | 382ms | ctx 32k, tools | 2026-12-25 |
| `voxtral-small-latest` | **active** | 461ms | ctx 32k, tools | 2026-12-25 |
| `codestral-embed` | **not-chat** | — | ctx 8k | 2026-12-25 |
| `codestral-embed-2505` | **not-chat** | — | ctx 8k | 2026-12-25 |
| `mistral-embed-2312` | **not-chat** | — | ctx 8k | 2026-12-25 |
| `mistral-embed` | **not-chat** | — | ctx 8k | 2026-12-25 |
| `mistral-moderation-2603` | **not-chat** | — | — | 2026-12-25 |
| `mistral-ocr-2512` | **not-chat** | — | — | 2026-12-25 |
| `mistral-ocr-3-0` | **not-chat** | — | — | 2026-12-25 |
| `mistral-ocr-3` | **not-chat** | — | — | 2026-12-25 |
| `mistral-ocr-latest` | **not-chat** | — | — | 2026-12-25 |
| `mistral-ocr-4` | **not-chat** | — | — | 2026-12-25 |
| `mistral-ocr-4-1` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-2602` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-latest` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-transcribe-3` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-transcribe-3-0` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-transcribe-3-1` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-transcribe-realtime-2602` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-realtime-2602` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-realtime-latest` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-transcribe-realtime-3` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-transcribe-realtime-3-0` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-transcribe-realtime-3-1` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-small-transcribe-3` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-small-transcribe-3-0` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-small-transcribe-3-1` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-tts-2603` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-tts-latest` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-tts-3-0` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-tts-3` | **not-chat** | — | — | 2026-12-25 |
| `voxtral-mini-tts-3-1` | **not-chat** | — | — | 2026-12-25 |

</details>

<details><summary><b>zai</b> — 3/3 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `glm-4.7-flash` | **active** | 2431ms | ctx 202k, tools, reasoning | 2026-12-25 |
| `glm-4.5-flash` | **active** | 612ms | ctx 131k, tools, reasoning | 2026-12-25 |
| `glm-4.6v-flash` | **active** | 764ms | ctx 131k, tools, reasoning, vision | 2026-12-25 |

</details>

<details><summary><b>ollama</b> — 0/30 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `hy4` | **dead** | — | — | 2026-12-25 |
| `mistral-large-4` | **dead** | — | ctx 1000k | 2026-12-25 |
| `glm-5.3-flash` | **dead** | — | — | 2026-12-25 |
| `deepseek-v4.1-flash:1017` | **dead** | — | — | 2026-12-25 |
| `gpt-oss:20b` | **dead** | — | — | 2026-12-25 |
| `minimax-m3.1-flash` | **dead** | — | — | 2026-12-25 |
| `deepseek-v4-pro:0813` | **dead** | — | ctx 1000k | 2026-12-25 |
| `minimax-m3` | **dead** | — | — | 2026-12-25 |
| `deepseek-v4.1-flash` | **dead** | — | — | 2026-12-25 |
| `nemotron-3-super` | **dead** | — | — | 2026-12-25 |
| `nemotron-3.5-super` | **dead** | — | — | 2026-12-25 |
| `mimo-v2.6-pro` | **dead** | — | — | 2026-12-25 |
| `kimi-k3.1-pro` | **dead** | — | ctx 1048k | 2026-12-25 |
| `gpt-oss:120b` | **dead** | — | — | 2026-12-25 |
| `kimi-k3` | **dead** | — | ctx 1048k | 2026-12-25 |
| `ergo` | **dead** | — | — | 2026-12-25 |
| `glm-5.2` | **dead** | — | — | 2026-12-25 |
| `glm-5.3` | **dead** | — | — | 2026-12-25 |
| `deepseek-v4.1-flash:1214` | **dead** | — | — | 2026-12-25 |
| `gemma4:31b` | **dead** | — | — | 2026-12-25 |
| `beam` | **dead** | — | — | 2026-12-25 |
| `inkling-2-small` | **dead** | — | — | 2026-12-25 |
| `glm-5.4` | **dead** | — | — | 2026-12-25 |
| `mimo-v2.6-flash` | **dead** | — | — | 2026-12-25 |
| `nemotron-3-ultra` | **dead** | — | — | 2026-12-25 |
| `kimi-k2.7-code` | **dead** | — | ctx 262k | 2026-12-25 |
| `clef:27b` | **not-chat** | — | — | 2026-12-25 |
| `kimi-k2.6` | **dead** | — | ctx 262k | 2026-12-25 |
| `clef-2:35b-a3b` | **not-chat** | — | — | 2026-12-25 |
| `muse-spark-open` | **dead** | — | — | 2026-12-25 |

</details>

<details><summary><b>cohere</b> — 0/1 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `command-r7b-12-2024` | **deprecated** | 292ms | ctx 128k, tools | 2026-12-25 |

</details>

<details><summary><b>openrouter</b> — 2/14 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `prime-intellect/intellect-4:free` | **dead** | — | ctx 1048k, tools, reasoning | 2026-12-25 |
| `~recursive/flint-latest:free` | **active** | 925ms | — | 2026-12-25 |
| `recursive/flint-v1.1:free` | **active** | 1273ms | ctx 262k, tools, reasoning | 2026-12-25 |
| `scaledown/toolcall:free` | **not-chat** | — | ctx 1000k, tools | 2026-12-25 |
| `liquid/lfm-3-1.7b:free` | **dead** | — | ctx 262k, tools, reasoning | 2026-12-25 |
| `particle-ai/particle-1:free` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-25 |
| `nvidia/nemotron-3.5-super-vl:free` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-25 |
| `~z-ai/glm-latest:free` | **rate-limited** | — | ctx 1048k, tools, reasoning, vision | 2026-12-25 |
| `z-ai/glm-5.3:free` | **rate-limited** | — | ctx 1048k, tools, reasoning | 2026-12-25 |
| `nvidia/nemotron-3.5-lightning:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-25 |
| `nvidia/nemotron-3-ultra-550b-a55b:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-25 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | **dead** | — | ctx 256k, tools, reasoning, vision | 2026-12-25 |
| `google/gemma-4-26b-a4b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-25 |
| `google/gemma-4-31b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-25 |

</details>

<details><summary><b>llm7</b> — 3/10 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `DeepSeek-V4-Flash-0731` | **retired** | — | ctx 1000k | 2026-12-25 |
| `GLM-5.3-Flash` | **not-chat** | — | — | 2026-12-25 |
| `codestral-latest` | **not-chat** | — | — | 2026-12-25 |
| `gemma4:31b` | **active** | 725ms | — | 2026-12-25 |
| `glm-5.2` | **dead** | — | — | 2026-12-25 |
| `gpt-oss:20b` | **active** | 745ms | — | 2026-12-25 |
| `minimax-m2.7` | **not-chat** | — | — | 2026-12-25 |
| `minimax-m3` | **dead** | — | — | 2026-12-25 |
| `mistral-Nemo-Instruct-2407` | **active** | 284ms | — | 2026-12-25 |
| `nemotron-3-nano:30b` | **not-chat** | — | — | 2026-12-25 |

</details>


## Right model for the right job (verified-active only)

**Long context** (ranked):
1. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 1,048,576 tokens
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1,048,576 tokens
3. `qwen/qwen4-35b-a3b` (nvidia) — 1,048,576 tokens
4. `poolside/laguna-xs-2.1` (nvidia) — 262,144 tokens
5. `ministral-14b-2512` (mistral) — 262,144 tokens
6. `ministral-14b-latest` (mistral) — 262,144 tokens
7. `ministral-8b-2512` (mistral) — 262,144 tokens
8. `ministral-8b-latest` (mistral) — 262,144 tokens
9. `recursive/flint-v1.1:free` (openrouter) — 262,144 tokens
10. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256,000 tokens
11. `codestral-latest` (mistral) — 256,000 tokens
12. `glm-4.7-flash` (zai) — 202,752 tokens
13. `qwen/qwen3.8-27b` (groq) — 131,072 tokens
14. `openai/gpt-oss-120b` (groq) — 131,072 tokens
15. `openai/gpt-oss-20b` (groq) — 131,072 tokens
16. `ministral-3b-2512` (mistral) — 131,072 tokens
17. `ministral-3b-latest` (mistral) — 131,072 tokens
18. `glm-4.5-flash` (zai) — 131,072 tokens
19. `glm-4.6v-flash` (zai) — 131,072 tokens
20. `voxtral-small-2507` (mistral) — 32,768 tokens
21. `voxtral-small-latest` (mistral) — 32,768 tokens
22. `allam-2-7b` (groq) — 4,096 tokens

**Speed** (ranked):
1. `qwen/qwen3.8-27b` (groq) — 88ms probe
2. `openai/gpt-oss-120b` (groq) — 225ms probe
3. `openai/gpt-oss-20b` (groq) — 236ms probe
4. `allam-2-7b` (groq) — 260ms probe
5. `mistral-Nemo-Instruct-2407` (llm7) — 284ms probe
6. `ministral-3b-latest` (mistral) — 325ms probe
7. `voxtral-small-2507` (mistral) — 382ms probe
8. `ministral-3b-2512` (mistral) — 394ms probe
9. `codestral-latest` (mistral) — 398ms probe
10. `ministral-14b-latest` (mistral) — 399ms probe
11. `ministral-8b-latest` (mistral) — 403ms probe
12. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 439ms probe
13. `voxtral-small-latest` (mistral) — 461ms probe
14. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 497ms probe
15. `ministral-8b-2512` (mistral) — 506ms probe
16. `ministral-14b-2512` (mistral) — 587ms probe
17. `glm-4.5-flash` (zai) — 612ms probe
18. `gemma4:31b` (llm7) — 725ms probe
19. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 744ms probe
20. `gpt-oss:20b` (llm7) — 745ms probe
21. `glm-4.6v-flash` (zai) — 764ms probe
22. `~recursive/flint-latest:free` (openrouter) — 925ms probe
23. `recursive/flint-v1.1:free` (openrouter) — 1273ms probe
24. `qwen/qwen4-35b-a3b` (nvidia) — 1753ms probe
25. `glm-4.7-flash` (zai) — 2431ms probe
26. `poolside/laguna-xs-2.1` (nvidia) — 4981ms probe

**Tool calling** (ranked):
1. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 1048k ctx
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
3. `qwen/qwen4-35b-a3b` (nvidia) — 1048k ctx
4. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
5. `ministral-14b-2512` (mistral) — 262k ctx
6. `ministral-14b-latest` (mistral) — 262k ctx
7. `ministral-8b-2512` (mistral) — 262k ctx
8. `ministral-8b-latest` (mistral) — 262k ctx
9. `recursive/flint-v1.1:free` (openrouter) — 262k ctx
10. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
11. `codestral-latest` (mistral) — 256k ctx
12. `glm-4.7-flash` (zai) — 202k ctx
13. `qwen/qwen3.8-27b` (groq) — 131k ctx
14. `openai/gpt-oss-120b` (groq) — 131k ctx
15. `openai/gpt-oss-20b` (groq) — 131k ctx
16. `ministral-3b-2512` (mistral) — 131k ctx
17. `ministral-3b-latest` (mistral) — 131k ctx
18. `glm-4.5-flash` (zai) — 131k ctx
19. `glm-4.6v-flash` (zai) — 131k ctx
20. `voxtral-small-2507` (mistral) — 32k ctx
21. `voxtral-small-latest` (mistral) — 32k ctx

**Reasoning** (ranked):
1. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 1048k ctx
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
3. `qwen/qwen4-35b-a3b` (nvidia) — 1048k ctx
4. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
5. `recursive/flint-v1.1:free` (openrouter) — 262k ctx
6. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
7. `glm-4.7-flash` (zai) — 202k ctx
8. `qwen/qwen3.8-27b` (groq) — 131k ctx
9. `openai/gpt-oss-120b` (groq) — 131k ctx
10. `openai/gpt-oss-20b` (groq) — 131k ctx
11. `glm-4.5-flash` (zai) — 131k ctx
12. `glm-4.6v-flash` (zai) — 131k ctx

**Vision (image input)** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
2. `qwen/qwen4-35b-a3b` (nvidia) — 1048k ctx
3. `ministral-14b-2512` (mistral) — 262k ctx
4. `ministral-14b-latest` (mistral) — 262k ctx
5. `ministral-8b-2512` (mistral) — 262k ctx
6. `ministral-8b-latest` (mistral) — 262k ctx
7. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
8. `qwen/qwen3.8-27b` (groq) — 131k ctx
9. `ministral-3b-2512` (mistral) — 131k ctx
10. `ministral-3b-latest` (mistral) — 131k ctx
11. `glm-4.6v-flash` (zai) — 131k ctx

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
