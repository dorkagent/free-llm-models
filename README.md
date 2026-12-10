# Free LLM Models — daily-verified registry

Which free API models actually work *right now*, verified daily with real free-tier keys — not copied from pricing pages.

_Last verified: 2026-12-10T04:58:00Z_

## Models by lane

Full per-lane tables are collapsible below. Statuses: **active** = answered the probe · **deprecated** = works but retirement announced · **retired** = gone per aimodelwatch · **dead/unhealthy** = probe failed (unhealthy = 3+ days) · **not-chat** = not a chat model · **rate-limited** = 429 on probe day.

<details><summary><b>groq</b> — 4/11 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `meta-llama/llama-prompt-guard-2-86m` | **not-chat** | — | ctx 0k | 2026-12-10 |
| `canopylabs/orpheus-v1-english` | **not-chat** | — | ctx 4k | 2026-12-10 |
| `whisper-large-v3-turbo` | **not-chat** | — | ctx 0k | 2026-12-10 |
| `openai/gpt-oss-safeguard-20b` | **not-chat** | — | ctx 131k, tools, reasoning | 2026-12-10 |
| `whisper-large-v3` | **not-chat** | — | ctx 0k | 2026-12-10 |
| `allam-2-7b` | **active** | 270ms | ctx 4k | 2026-12-10 |
| `meta-llama/llama-prompt-guard-2-22m` | **not-chat** | — | ctx 0k | 2026-12-10 |
| `openai/gpt-oss-20b` | **active** | 157ms | ctx 131k, tools, reasoning | 2026-12-10 |
| `openai/gpt-oss-120b` | **active** | 304ms | ctx 131k, tools, reasoning | 2026-12-10 |
| `qwen/qwen3.8-27b` | **active** | 174ms | ctx 131k, tools, reasoning, vision | 2026-12-10 |
| `canopylabs/orpheus-arabic-saudi` | **not-chat** | — | ctx 4k | 2026-12-10 |

</details>

<details><summary><b>nvidia</b> — 12/33 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `bigcode/starcoder2-15b` | **dead** | — | — | 2026-12-10 |
| `fastino/gliner2-pii` | **not-chat** | — | — | 2026-12-10 |
| `google/gemma-3-12b-it` | **dead** | — | — | 2026-12-10 |
| `google/gemma-3-4b-it` | **dead** | — | — | 2026-12-10 |
| `minimaxai/minimax-m3.1-flash` | **dead** | — | ctx 262k, tools, reasoning, vision | 2026-12-10 |
| `mistralai/mistral-large-4-1t-a52b` | **active** | 260ms | ctx 262k, tools, reasoning, vision | 2026-12-10 |
| `moonshotai/kimi-k3.1-pro` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-10 |
| `nvidia/ai-synthetic-video-detector` | **dead** | — | — | 2026-12-10 |
| `nvidia/cosmos-reason2-8b` | **dead** | — | — | 2026-12-10 |
| `nvidia/embed-qa-4` | **not-chat** | — | — | 2026-12-10 |
| `nvidia/ising-calibration-1.5-31b` | **active** | 434ms | ctx 262k, vision | 2026-12-10 |
| `nvidia/llama-3.1-nemoguard-8b-topic-control` | **not-chat** | — | — | 2026-12-10 |
| `nvidia/llama-3.1-nemotron-safety-guard-8b-v3` | **not-chat** | — | ctx 128k | 2026-12-10 |
| `nvidia/llama-3.2-nemoretriever-1b-vlm-embed-v1` | **not-chat** | — | — | 2026-12-10 |
| `nvidia/llama-3.2-nv-embedqa-1b-v1` | **not-chat** | — | — | 2026-12-10 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | **active** | 161ms | ctx 256k, tools, reasoning, vision | 2026-12-10 |
| `nvidia/nemotron-3-ultra-550b-a55b` | **active** | 946ms | ctx 1000k, tools, reasoning | 2026-12-10 |
| `nvidia/nemotron-3.5-bolt-e4b` | **active** | 365ms | ctx 65k, tools, reasoning | 2026-12-10 |
| `nvidia/nemotron-3.5-content-safety` | **not-chat** | — | ctx 128k, reasoning, vision | 2026-12-10 |
| `nvidia/nemotron-3.5-embed-1b` | **not-chat** | — | — | 2026-12-10 |
| `nvidia/nemotron-3.5-embed-8b` | **not-chat** | — | — | 2026-12-10 |
| `nvidia/nemotron-3.5-lightning-30b-a3b` | **active** | 144ms | ctx 262k, tools, reasoning | 2026-12-10 |
| `nvidia/nemotron-3.5-super-vl-120b-a12b` | **active** | 334ms | ctx 1048k, tools, reasoning, vision | 2026-12-10 |
| `nvidia/nv-embedqa-mistral-7b-v2` | **not-chat** | — | — | 2026-12-10 |
| `nvidia/nvclip` | **dead** | — | — | 2026-12-10 |
| `nvidia/riva-translate-4b-instruct-v2` | **active** | 182ms | ctx 8k | 2026-12-10 |
| `perplexity-ai/pplx-decider-v1.3` | **dead** | — | — | 2026-12-10 |
| `poolside/laguna-xs-2.1` | **active** | 112ms | ctx 262k, tools, reasoning | 2026-12-10 |
| `snowflake/arctic-embed-l` | **not-chat** | — | — | 2026-12-10 |
| `stepfun-ai/step-5-preview` | **active** | 4454ms | ctx 1048k, tools, reasoning, vision | 2026-12-10 |
| `thinkingmachines/inkling-2-mini` | **active** | 257ms | — | 2026-12-10 |
| `thinkingmachines/inkling-2-small` | **active** | 852ms | ctx 1048k, tools, reasoning, vision | 2026-12-10 |
| `z-ai/glm-5.3-flash` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-10 |

</details>

<details><summary><b>mistral</b> — 11/51 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `codestral-2508` | **active** | 391ms | ctx 256k, tools | 2026-12-10 |
| `codestral-latest` | **active** | 1437ms | ctx 256k, tools | 2026-12-10 |
| `mistral-code-latest` | **active** | 329ms | — | 2026-12-10 |
| `mistral-code-fim-latest` | **rate-limited** | — | — | 2026-12-10 |
| `ministral-14b-2512` | **active** | 295ms | ctx 262k, tools, vision | 2026-12-10 |
| `ministral-14b-latest` | **active** | 328ms | ctx 262k, tools, vision | 2026-12-10 |
| `ministral-3b-2512` | **active** | 362ms | ctx 131k, tools, vision | 2026-12-10 |
| `ministral-3b-latest` | **active** | 296ms | ctx 131k, tools, vision | 2026-12-10 |
| `ministral-8b-2512` | **active** | 520ms | ctx 262k, tools, vision | 2026-12-10 |
| `ministral-8b-latest` | **active** | 296ms | ctx 262k, tools, vision | 2026-12-10 |
| `mistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-10 |
| `mistral-medium` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-10 |
| `mistral-medium-3-5` | **rate-limited** | — | — | 2026-12-10 |
| `mistral-medium-3.5` | **rate-limited** | — | — | 2026-12-10 |
| `mistral-medium-3` | **rate-limited** | — | — | 2026-12-10 |
| `mistral-medium-2604` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-10 |
| `mistral-vibe-cli-latest` | **rate-limited** | — | — | 2026-12-10 |
| `mistral-vibe-cli-with-tools` | **rate-limited** | — | — | 2026-12-10 |
| `magistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-10 |
| `mistral-small-2603` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-10 |
| `mistral-small-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-10 |
| `mistral-vibe-cli-fast` | **rate-limited** | — | — | 2026-12-10 |
| `magistral-small-latest` | **rate-limited** | — | — | 2026-12-10 |
| `voxtral-small-2507` | **active** | 320ms | ctx 32k, tools | 2026-12-10 |
| `voxtral-small-latest` | **active** | 341ms | ctx 32k, tools | 2026-12-10 |
| `codestral-embed` | **not-chat** | — | ctx 8k | 2026-12-10 |
| `codestral-embed-2505` | **not-chat** | — | ctx 8k | 2026-12-10 |
| `mistral-embed-2312` | **not-chat** | — | ctx 8k | 2026-12-10 |
| `mistral-embed` | **not-chat** | — | ctx 8k | 2026-12-10 |
| `mistral-moderation-2603` | **not-chat** | — | — | 2026-12-10 |
| `mistral-ocr-2512` | **not-chat** | — | — | 2026-12-10 |
| `mistral-ocr-3-0` | **not-chat** | — | — | 2026-12-10 |
| `mistral-ocr-3` | **not-chat** | — | — | 2026-12-10 |
| `mistral-ocr-latest` | **not-chat** | — | — | 2026-12-10 |
| `mistral-ocr-4` | **not-chat** | — | — | 2026-12-10 |
| `mistral-ocr-4-1` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-mini-2602` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-mini-latest` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-mini-transcribe-3` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-mini-transcribe-3-0` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-mini-transcribe-realtime-2602` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-mini-realtime-2602` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-mini-realtime-latest` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-mini-transcribe-realtime-3` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-mini-transcribe-realtime-3-0` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-small-transcribe-3` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-small-transcribe-3-0` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-mini-tts-2603` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-mini-tts-latest` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-mini-tts-3-0` | **not-chat** | — | — | 2026-12-10 |
| `voxtral-mini-tts-3` | **not-chat** | — | — | 2026-12-10 |

</details>

<details><summary><b>zai</b> — 0/3 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `glm-4.7-flash` | **rate-limited** | — | ctx 202k, tools, reasoning | 2026-12-10 |
| `glm-4.5-flash` | **rate-limited** | — | ctx 131k, tools, reasoning | 2026-12-10 |
| `glm-4.6v-flash` | **rate-limited** | — | ctx 131k, tools, reasoning, vision | 2026-12-10 |

</details>

<details><summary><b>ollama</b> — 0/27 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `beam` | **dead** | — | — | 2026-12-10 |
| `ergo` | **dead** | — | — | 2026-12-10 |
| `gpt-oss:120b` | **dead** | — | — | 2026-12-10 |
| `minimax-m3.1-flash` | **dead** | — | — | 2026-12-10 |
| `gemma4:31b` | **dead** | — | — | 2026-12-10 |
| `glm-5.4` | **dead** | — | — | 2026-12-10 |
| `nemotron-3-super` | **dead** | — | — | 2026-12-10 |
| `mimo-v2.6-pro` | **dead** | — | — | 2026-12-10 |
| `muse-spark-open` | **dead** | — | — | 2026-12-10 |
| `mimo-v2.6-flash` | **dead** | — | — | 2026-12-10 |
| `deepseek-v4.1-flash:1017` | **dead** | — | — | 2026-12-10 |
| `inkling-2-small` | **dead** | — | — | 2026-12-10 |
| `glm-5.3` | **dead** | — | — | 2026-12-10 |
| `deepseek-v4.1-flash` | **dead** | — | — | 2026-12-10 |
| `mistral-large-4` | **dead** | — | ctx 1000k | 2026-12-10 |
| `clef:27b` | **not-chat** | — | — | 2026-12-10 |
| `kimi-k3.1-pro` | **dead** | — | ctx 1048k | 2026-12-10 |
| `glm-5.2` | **dead** | — | — | 2026-12-10 |
| `deepseek-v4-pro:0813` | **dead** | — | ctx 1000k | 2026-12-10 |
| `minimax-m3` | **dead** | — | — | 2026-12-10 |
| `kimi-k2.7-code` | **dead** | — | ctx 262k | 2026-12-10 |
| `gpt-oss:20b` | **dead** | — | — | 2026-12-10 |
| `nemotron-3-ultra` | **dead** | — | — | 2026-12-10 |
| `kimi-k3` | **dead** | — | ctx 1048k | 2026-12-10 |
| `glm-5.3-flash` | **dead** | — | — | 2026-12-10 |
| `kimi-k2.6` | **dead** | — | ctx 262k | 2026-12-10 |
| `hy4` | **dead** | — | — | 2026-12-10 |

</details>

<details><summary><b>cohere</b> — 0/1 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `command-r7b-12-2024` | **deprecated** | 207ms | ctx 128k, tools | 2026-12-10 |

</details>

<details><summary><b>openrouter</b> — 3/11 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `meta/muse-ember-1.1:free` | **active** | 724ms | ctx 1048k, tools, reasoning, vision | 2026-12-10 |
| `~recursive/flint-latest:free` | **active** | 863ms | — | 2026-12-10 |
| `recursive/flint-v1.1:free` | **active** | 849ms | ctx 262k, tools, reasoning | 2026-12-10 |
| `scaledown/toolcall:free` | **not-chat** | — | ctx 1000k, tools | 2026-12-10 |
| `liquid/lfm-3-1.7b:free` | **dead** | — | ctx 262k, tools, reasoning | 2026-12-10 |
| `nvidia/nemotron-3.5-super-vl:free` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-10 |
| `nvidia/nemotron-3.5-lightning:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-10 |
| `nvidia/nemotron-3-ultra-550b-a55b:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-10 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | **dead** | — | ctx 256k, tools, reasoning, vision | 2026-12-10 |
| `google/gemma-4-26b-a4b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-10 |
| `google/gemma-4-31b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-10 |

</details>

<details><summary><b>llm7</b> — 3/10 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `DeepSeek-V4-Flash-0731` | **retired** | — | ctx 1000k | 2026-12-10 |
| `GLM-5.3-Flash` | **dead** | — | — | 2026-12-10 |
| `codestral-latest` | **not-chat** | — | — | 2026-12-10 |
| `gemma4:31b` | **active** | 737ms | — | 2026-12-10 |
| `glm-5.2` | **dead** | — | — | 2026-12-10 |
| `gpt-oss:20b` | **active** | 630ms | — | 2026-12-10 |
| `minimax-m2.7` | **not-chat** | — | — | 2026-12-10 |
| `minimax-m3` | **dead** | — | — | 2026-12-10 |
| `mistral-Nemo-Instruct-2407` | **active** | 172ms | — | 2026-12-10 |
| `nemotron-3-nano:30b` | **not-chat** | — | — | 2026-12-10 |

</details>


## Right model for the right job (verified-active only)

**Long context** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1,048,576 tokens
2. `stepfun-ai/step-5-preview` (nvidia) — 1,048,576 tokens
3. `thinkingmachines/inkling-2-small` (nvidia) — 1,048,576 tokens
4. `meta/muse-ember-1.1:free` (openrouter) — 1,048,576 tokens
5. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1,000,000 tokens
6. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 262,144 tokens
7. `nvidia/ising-calibration-1.5-31b` (nvidia) — 262,144 tokens
8. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 262,144 tokens
9. `poolside/laguna-xs-2.1` (nvidia) — 262,144 tokens
10. `ministral-14b-2512` (mistral) — 262,144 tokens
11. `ministral-14b-latest` (mistral) — 262,144 tokens
12. `ministral-8b-2512` (mistral) — 262,144 tokens
13. `ministral-8b-latest` (mistral) — 262,144 tokens
14. `recursive/flint-v1.1:free` (openrouter) — 262,144 tokens
15. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256,000 tokens
16. `codestral-2508` (mistral) — 256,000 tokens
17. `codestral-latest` (mistral) — 256,000 tokens
18. `openai/gpt-oss-20b` (groq) — 131,072 tokens
19. `openai/gpt-oss-120b` (groq) — 131,072 tokens
20. `qwen/qwen3.8-27b` (groq) — 131,072 tokens
21. `ministral-3b-2512` (mistral) — 131,072 tokens
22. `ministral-3b-latest` (mistral) — 131,072 tokens
23. `nvidia/nemotron-3.5-bolt-e4b` (nvidia) — 65,536 tokens
24. `voxtral-small-2507` (mistral) — 32,768 tokens
25. `voxtral-small-latest` (mistral) — 32,768 tokens
26. `nvidia/riva-translate-4b-instruct-v2` (nvidia) — 8,192 tokens
27. `allam-2-7b` (groq) — 4,096 tokens

**Speed** (ranked):
1. `poolside/laguna-xs-2.1` (nvidia) — 112ms probe
2. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 144ms probe
3. `openai/gpt-oss-20b` (groq) — 157ms probe
4. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 161ms probe
5. `mistral-Nemo-Instruct-2407` (llm7) — 172ms probe
6. `qwen/qwen3.8-27b` (groq) — 174ms probe
7. `nvidia/riva-translate-4b-instruct-v2` (nvidia) — 182ms probe
8. `thinkingmachines/inkling-2-mini` (nvidia) — 257ms probe
9. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 260ms probe
10. `allam-2-7b` (groq) — 270ms probe
11. `ministral-14b-2512` (mistral) — 295ms probe
12. `ministral-3b-latest` (mistral) — 296ms probe
13. `ministral-8b-latest` (mistral) — 296ms probe
14. `openai/gpt-oss-120b` (groq) — 304ms probe
15. `voxtral-small-2507` (mistral) — 320ms probe
16. `ministral-14b-latest` (mistral) — 328ms probe
17. `mistral-code-latest` (mistral) — 329ms probe
18. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 334ms probe
19. `voxtral-small-latest` (mistral) — 341ms probe
20. `ministral-3b-2512` (mistral) — 362ms probe
21. `nvidia/nemotron-3.5-bolt-e4b` (nvidia) — 365ms probe
22. `codestral-2508` (mistral) — 391ms probe
23. `nvidia/ising-calibration-1.5-31b` (nvidia) — 434ms probe
24. `ministral-8b-2512` (mistral) — 520ms probe
25. `gpt-oss:20b` (llm7) — 630ms probe
26. `meta/muse-ember-1.1:free` (openrouter) — 724ms probe
27. `gemma4:31b` (llm7) — 737ms probe
28. `recursive/flint-v1.1:free` (openrouter) — 849ms probe
29. `thinkingmachines/inkling-2-small` (nvidia) — 852ms probe
30. `~recursive/flint-latest:free` (openrouter) — 863ms probe
31. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 946ms probe
32. `codestral-latest` (mistral) — 1437ms probe
33. `stepfun-ai/step-5-preview` (nvidia) — 4454ms probe

**Tool calling** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
2. `stepfun-ai/step-5-preview` (nvidia) — 1048k ctx
3. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
4. `meta/muse-ember-1.1:free` (openrouter) — 1048k ctx
5. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1000k ctx
6. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 262k ctx
7. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 262k ctx
8. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
9. `ministral-14b-2512` (mistral) — 262k ctx
10. `ministral-14b-latest` (mistral) — 262k ctx
11. `ministral-8b-2512` (mistral) — 262k ctx
12. `ministral-8b-latest` (mistral) — 262k ctx
13. `recursive/flint-v1.1:free` (openrouter) — 262k ctx
14. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
15. `codestral-2508` (mistral) — 256k ctx
16. `codestral-latest` (mistral) — 256k ctx
17. `openai/gpt-oss-20b` (groq) — 131k ctx
18. `openai/gpt-oss-120b` (groq) — 131k ctx
19. `qwen/qwen3.8-27b` (groq) — 131k ctx
20. `ministral-3b-2512` (mistral) — 131k ctx
21. `ministral-3b-latest` (mistral) — 131k ctx
22. `nvidia/nemotron-3.5-bolt-e4b` (nvidia) — 65k ctx
23. `voxtral-small-2507` (mistral) — 32k ctx
24. `voxtral-small-latest` (mistral) — 32k ctx

**Reasoning** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
2. `stepfun-ai/step-5-preview` (nvidia) — 1048k ctx
3. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
4. `meta/muse-ember-1.1:free` (openrouter) — 1048k ctx
5. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1000k ctx
6. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 262k ctx
7. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 262k ctx
8. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
9. `recursive/flint-v1.1:free` (openrouter) — 262k ctx
10. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
11. `openai/gpt-oss-20b` (groq) — 131k ctx
12. `openai/gpt-oss-120b` (groq) — 131k ctx
13. `qwen/qwen3.8-27b` (groq) — 131k ctx
14. `nvidia/nemotron-3.5-bolt-e4b` (nvidia) — 65k ctx

**Vision (image input)** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
2. `stepfun-ai/step-5-preview` (nvidia) — 1048k ctx
3. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
4. `meta/muse-ember-1.1:free` (openrouter) — 1048k ctx
5. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 262k ctx
6. `nvidia/ising-calibration-1.5-31b` (nvidia) — 262k ctx
7. `ministral-14b-2512` (mistral) — 262k ctx
8. `ministral-14b-latest` (mistral) — 262k ctx
9. `ministral-8b-2512` (mistral) — 262k ctx
10. `ministral-8b-latest` (mistral) — 262k ctx
11. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
12. `qwen/qwen3.8-27b` (groq) — 131k ctx
13. `ministral-3b-2512` (mistral) — 131k ctx
14. `ministral-3b-latest` (mistral) — 131k ctx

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
