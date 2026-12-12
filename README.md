# Free LLM Models — daily-verified registry

Which free API models actually work *right now*, verified daily with real free-tier keys — not copied from pricing pages.

_Last verified: 2026-12-12T06:59:25Z_

## Models by lane

Full per-lane tables are collapsible below. Statuses: **active** = answered the probe · **deprecated** = works but retirement announced · **retired** = gone per aimodelwatch · **dead/unhealthy** = probe failed (unhealthy = 3+ days) · **not-chat** = not a chat model · **rate-limited** = 429 on probe day.

<details><summary><b>groq</b> — 4/11 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `openai/gpt-oss-120b` | **active** | 252ms | ctx 131k, tools, reasoning | 2026-12-12 |
| `meta-llama/llama-prompt-guard-2-86m` | **not-chat** | — | ctx 0k | 2026-12-12 |
| `whisper-large-v3-turbo` | **not-chat** | — | ctx 0k | 2026-12-12 |
| `whisper-large-v3` | **not-chat** | — | ctx 0k | 2026-12-12 |
| `openai/gpt-oss-20b` | **active** | 137ms | ctx 131k, tools, reasoning | 2026-12-12 |
| `canopylabs/orpheus-v1-english` | **not-chat** | — | ctx 4k | 2026-12-12 |
| `openai/gpt-oss-safeguard-20b` | **not-chat** | — | ctx 131k, tools, reasoning | 2026-12-12 |
| `qwen/qwen3.8-27b` | **active** | 89ms | ctx 131k, tools, reasoning, vision | 2026-12-12 |
| `allam-2-7b` | **active** | 261ms | ctx 4k | 2026-12-12 |
| `canopylabs/orpheus-arabic-saudi` | **not-chat** | — | ctx 4k | 2026-12-12 |
| `meta-llama/llama-prompt-guard-2-22m` | **not-chat** | — | ctx 0k | 2026-12-12 |

</details>

<details><summary><b>nvidia</b> — 14/33 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `bigcode/starcoder2-15b` | **dead** | — | — | 2026-12-12 |
| `fastino/gliner2-pii` | **not-chat** | — | — | 2026-12-12 |
| `google/gemma-3-12b-it` | **dead** | — | — | 2026-12-12 |
| `google/gemma-3-4b-it` | **dead** | — | — | 2026-12-12 |
| `minimaxai/minimax-m3.1-flash` | **active** | 629ms | ctx 262k, tools, reasoning, vision | 2026-12-12 |
| `mistralai/mistral-large-4-1t-a52b` | **active** | 2749ms | ctx 262k, tools, reasoning, vision | 2026-12-12 |
| `moonshotai/kimi-k3.1-pro` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-12 |
| `nvidia/ai-synthetic-video-detector` | **dead** | — | — | 2026-12-12 |
| `nvidia/cosmos-reason2-8b` | **dead** | — | — | 2026-12-12 |
| `nvidia/embed-qa-4` | **not-chat** | — | — | 2026-12-12 |
| `nvidia/ising-calibration-1.5-31b` | **active** | 195ms | ctx 262k, vision | 2026-12-12 |
| `nvidia/llama-3.1-nemoguard-8b-topic-control` | **not-chat** | — | — | 2026-12-12 |
| `nvidia/llama-3.1-nemotron-safety-guard-8b-v3` | **not-chat** | — | ctx 128k | 2026-12-12 |
| `nvidia/llama-3.2-nemoretriever-1b-vlm-embed-v1` | **not-chat** | — | — | 2026-12-12 |
| `nvidia/llama-3.2-nv-embedqa-1b-v1` | **not-chat** | — | — | 2026-12-12 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | **active** | 623ms | ctx 256k, tools, reasoning, vision | 2026-12-12 |
| `nvidia/nemotron-3-ultra-550b-a55b` | **active** | 4369ms | ctx 1000k, tools, reasoning | 2026-12-12 |
| `nvidia/nemotron-3.5-bolt-e4b` | **active** | 299ms | ctx 65k, tools, reasoning | 2026-12-12 |
| `nvidia/nemotron-3.5-content-safety` | **not-chat** | — | ctx 128k, reasoning, vision | 2026-12-12 |
| `nvidia/nemotron-3.5-embed-1b` | **not-chat** | — | — | 2026-12-12 |
| `nvidia/nemotron-3.5-embed-8b` | **not-chat** | — | — | 2026-12-12 |
| `nvidia/nemotron-3.5-lightning-30b-a3b` | **active** | 535ms | ctx 262k, tools, reasoning | 2026-12-12 |
| `nvidia/nemotron-3.5-super-vl-120b-a12b` | **active** | 231ms | ctx 1048k, tools, reasoning, vision | 2026-12-12 |
| `nvidia/nv-embedqa-mistral-7b-v2` | **not-chat** | — | — | 2026-12-12 |
| `nvidia/nvclip` | **dead** | — | — | 2026-12-12 |
| `nvidia/riva-translate-4b-instruct-v2` | **active** | 243ms | ctx 8k | 2026-12-12 |
| `perplexity-ai/pplx-decider-v1.3` | **dead** | — | — | 2026-12-12 |
| `poolside/laguna-xs-2.1` | **active** | 183ms | ctx 262k, tools, reasoning | 2026-12-12 |
| `snowflake/arctic-embed-l` | **not-chat** | — | — | 2026-12-12 |
| `stepfun-ai/step-5-preview` | **active** | 352ms | ctx 1048k, tools, reasoning, vision | 2026-12-12 |
| `thinkingmachines/inkling-2-mini` | **active** | 212ms | ctx 1048k, tools, reasoning | 2026-12-12 |
| `thinkingmachines/inkling-2-small` | **active** | 639ms | ctx 1048k, tools, reasoning, vision | 2026-12-12 |
| `z-ai/glm-5.3-flash` | **active** | 3922ms | ctx 1000k, tools, reasoning, vision | 2026-12-12 |

</details>

<details><summary><b>mistral</b> — 10/51 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `codestral-2508` | **active** | 548ms | ctx 256k, tools | 2026-12-12 |
| `codestral-latest` | **active** | 527ms | ctx 256k, tools | 2026-12-12 |
| `mistral-code-latest` | **rate-limited** | — | — | 2026-12-12 |
| `mistral-code-fim-latest` | **rate-limited** | — | — | 2026-12-12 |
| `ministral-14b-2512` | **active** | 446ms | ctx 262k, tools, vision | 2026-12-12 |
| `ministral-14b-latest` | **active** | 443ms | ctx 262k, tools, vision | 2026-12-12 |
| `ministral-3b-2512` | **active** | 308ms | ctx 131k, tools, vision | 2026-12-12 |
| `ministral-3b-latest` | **active** | 321ms | ctx 131k, tools, vision | 2026-12-12 |
| `ministral-8b-2512` | **active** | 344ms | ctx 262k, tools, vision | 2026-12-12 |
| `ministral-8b-latest` | **active** | 338ms | ctx 262k, tools, vision | 2026-12-12 |
| `mistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-12 |
| `mistral-medium` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-12 |
| `mistral-medium-3-5` | **rate-limited** | — | — | 2026-12-12 |
| `mistral-medium-3.5` | **rate-limited** | — | — | 2026-12-12 |
| `mistral-medium-3` | **rate-limited** | — | — | 2026-12-12 |
| `mistral-medium-2604` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-12 |
| `mistral-vibe-cli-latest` | **rate-limited** | — | — | 2026-12-12 |
| `mistral-vibe-cli-with-tools` | **rate-limited** | — | — | 2026-12-12 |
| `magistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-12 |
| `mistral-small-2603` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-12 |
| `mistral-small-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-12 |
| `mistral-vibe-cli-fast` | **rate-limited** | — | — | 2026-12-12 |
| `magistral-small-latest` | **rate-limited** | — | — | 2026-12-12 |
| `voxtral-small-2507` | **active** | 389ms | ctx 32k, tools | 2026-12-12 |
| `voxtral-small-latest` | **active** | 411ms | ctx 32k, tools | 2026-12-12 |
| `codestral-embed` | **not-chat** | — | ctx 8k | 2026-12-12 |
| `codestral-embed-2505` | **not-chat** | — | ctx 8k | 2026-12-12 |
| `mistral-embed-2312` | **not-chat** | — | ctx 8k | 2026-12-12 |
| `mistral-embed` | **not-chat** | — | ctx 8k | 2026-12-12 |
| `mistral-moderation-2603` | **not-chat** | — | — | 2026-12-12 |
| `mistral-ocr-2512` | **not-chat** | — | — | 2026-12-12 |
| `mistral-ocr-3-0` | **not-chat** | — | — | 2026-12-12 |
| `mistral-ocr-3` | **not-chat** | — | — | 2026-12-12 |
| `mistral-ocr-latest` | **not-chat** | — | — | 2026-12-12 |
| `mistral-ocr-4` | **not-chat** | — | — | 2026-12-12 |
| `mistral-ocr-4-1` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-mini-2602` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-mini-latest` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-mini-transcribe-3` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-mini-transcribe-3-0` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-mini-transcribe-realtime-2602` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-mini-realtime-2602` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-mini-realtime-latest` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-mini-transcribe-realtime-3` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-mini-transcribe-realtime-3-0` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-small-transcribe-3` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-small-transcribe-3-0` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-mini-tts-2603` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-mini-tts-latest` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-mini-tts-3-0` | **not-chat** | — | — | 2026-12-12 |
| `voxtral-mini-tts-3` | **not-chat** | — | — | 2026-12-12 |

</details>

<details><summary><b>zai</b> — 0/3 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `glm-4.7-flash` | **dead** | — | ctx 202k, tools, reasoning | 2026-12-12 |
| `glm-4.5-flash` | **dead** | — | ctx 131k, tools, reasoning | 2026-12-12 |
| `glm-4.6v-flash` | **rate-limited** | — | ctx 131k, tools, reasoning, vision | 2026-12-12 |

</details>

<details><summary><b>ollama</b> — 0/27 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `minimax-m3.1-flash` | **dead** | — | — | 2026-12-12 |
| `minimax-m3` | **dead** | — | — | 2026-12-12 |
| `muse-spark-open` | **dead** | — | — | 2026-12-12 |
| `ergo` | **dead** | — | — | 2026-12-12 |
| `glm-5.3-flash` | **dead** | — | — | 2026-12-12 |
| `kimi-k3` | **dead** | — | ctx 1048k | 2026-12-12 |
| `inkling-2-small` | **dead** | — | — | 2026-12-12 |
| `hy4` | **dead** | — | — | 2026-12-12 |
| `glm-5.4` | **dead** | — | — | 2026-12-12 |
| `mistral-large-4` | **dead** | — | ctx 1000k | 2026-12-12 |
| `clef:27b` | **not-chat** | — | — | 2026-12-12 |
| `glm-5.2` | **dead** | — | — | 2026-12-12 |
| `gemma4:31b` | **dead** | — | — | 2026-12-12 |
| `nemotron-3-ultra` | **dead** | — | — | 2026-12-12 |
| `mimo-v2.6-pro` | **dead** | — | — | 2026-12-12 |
| `nemotron-3-super` | **dead** | — | — | 2026-12-12 |
| `kimi-k3.1-pro` | **dead** | — | ctx 1048k | 2026-12-12 |
| `gpt-oss:20b` | **dead** | — | — | 2026-12-12 |
| `glm-5.3` | **dead** | — | — | 2026-12-12 |
| `beam` | **dead** | — | — | 2026-12-12 |
| `mimo-v2.6-flash` | **dead** | — | — | 2026-12-12 |
| `kimi-k2.7-code` | **dead** | — | ctx 262k | 2026-12-12 |
| `deepseek-v4.1-flash:1017` | **dead** | — | — | 2026-12-12 |
| `gpt-oss:120b` | **dead** | — | — | 2026-12-12 |
| `kimi-k2.6` | **dead** | — | ctx 262k | 2026-12-12 |
| `deepseek-v4-pro:0813` | **dead** | — | ctx 1000k | 2026-12-12 |
| `deepseek-v4.1-flash` | **dead** | — | — | 2026-12-12 |

</details>

<details><summary><b>cohere</b> — 0/1 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `command-r7b-12-2024` | **deprecated** | 233ms | ctx 128k, tools | 2026-12-12 |

</details>

<details><summary><b>openrouter</b> — 3/11 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `meta/muse-ember-1.1:free` | **active** | 1073ms | ctx 1048k, tools, reasoning, vision | 2026-12-12 |
| `~recursive/flint-latest:free` | **active** | 713ms | — | 2026-12-12 |
| `recursive/flint-v1.1:free` | **active** | 785ms | ctx 262k, tools, reasoning | 2026-12-12 |
| `scaledown/toolcall:free` | **not-chat** | — | ctx 1000k, tools | 2026-12-12 |
| `liquid/lfm-3-1.7b:free` | **dead** | — | ctx 262k, tools, reasoning | 2026-12-12 |
| `nvidia/nemotron-3.5-super-vl:free` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-12 |
| `nvidia/nemotron-3.5-lightning:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-12 |
| `nvidia/nemotron-3-ultra-550b-a55b:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-12 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | **dead** | — | ctx 256k, tools, reasoning, vision | 2026-12-12 |
| `google/gemma-4-26b-a4b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-12 |
| `google/gemma-4-31b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-12 |

</details>

<details><summary><b>llm7</b> — 1/10 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `DeepSeek-V4-Flash-0731` | **retired** | — | ctx 1000k | 2026-12-12 |
| `GLM-5.3-Flash` | **not-chat** | — | — | 2026-12-12 |
| `codestral-latest` | **not-chat** | — | — | 2026-12-12 |
| `gemma4:31b` | **active** | 761ms | — | 2026-12-12 |
| `glm-5.2` | **dead** | — | — | 2026-12-12 |
| `gpt-oss:20b` | **rate-limited** | — | — | 2026-12-12 |
| `minimax-m2.7` | **rate-limited** | — | — | 2026-12-12 |
| `minimax-m3` | **dead** | — | — | 2026-12-12 |
| `mistral-Nemo-Instruct-2407` | **rate-limited** | — | — | 2026-12-12 |
| `nemotron-3-nano:30b` | **not-chat** | — | — | 2026-12-12 |

</details>


## Right model for the right job (verified-active only)

**Long context** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1,048,576 tokens
2. `stepfun-ai/step-5-preview` (nvidia) — 1,048,576 tokens
3. `thinkingmachines/inkling-2-mini` (nvidia) — 1,048,576 tokens
4. `thinkingmachines/inkling-2-small` (nvidia) — 1,048,576 tokens
5. `meta/muse-ember-1.1:free` (openrouter) — 1,048,576 tokens
6. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1,000,000 tokens
7. `z-ai/glm-5.3-flash` (nvidia) — 1,000,000 tokens
8. `minimaxai/minimax-m3.1-flash` (nvidia) — 262,144 tokens
9. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 262,144 tokens
10. `nvidia/ising-calibration-1.5-31b` (nvidia) — 262,144 tokens
11. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 262,144 tokens
12. `poolside/laguna-xs-2.1` (nvidia) — 262,144 tokens
13. `ministral-14b-2512` (mistral) — 262,144 tokens
14. `ministral-14b-latest` (mistral) — 262,144 tokens
15. `ministral-8b-2512` (mistral) — 262,144 tokens
16. `ministral-8b-latest` (mistral) — 262,144 tokens
17. `recursive/flint-v1.1:free` (openrouter) — 262,144 tokens
18. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256,000 tokens
19. `codestral-2508` (mistral) — 256,000 tokens
20. `codestral-latest` (mistral) — 256,000 tokens
21. `openai/gpt-oss-120b` (groq) — 131,072 tokens
22. `openai/gpt-oss-20b` (groq) — 131,072 tokens
23. `qwen/qwen3.8-27b` (groq) — 131,072 tokens
24. `ministral-3b-2512` (mistral) — 131,072 tokens
25. `ministral-3b-latest` (mistral) — 131,072 tokens
26. `nvidia/nemotron-3.5-bolt-e4b` (nvidia) — 65,536 tokens
27. `voxtral-small-2507` (mistral) — 32,768 tokens
28. `voxtral-small-latest` (mistral) — 32,768 tokens
29. `nvidia/riva-translate-4b-instruct-v2` (nvidia) — 8,192 tokens
30. `allam-2-7b` (groq) — 4,096 tokens

**Speed** (ranked):
1. `qwen/qwen3.8-27b` (groq) — 89ms probe
2. `openai/gpt-oss-20b` (groq) — 137ms probe
3. `poolside/laguna-xs-2.1` (nvidia) — 183ms probe
4. `nvidia/ising-calibration-1.5-31b` (nvidia) — 195ms probe
5. `thinkingmachines/inkling-2-mini` (nvidia) — 212ms probe
6. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 231ms probe
7. `nvidia/riva-translate-4b-instruct-v2` (nvidia) — 243ms probe
8. `openai/gpt-oss-120b` (groq) — 252ms probe
9. `allam-2-7b` (groq) — 261ms probe
10. `nvidia/nemotron-3.5-bolt-e4b` (nvidia) — 299ms probe
11. `ministral-3b-2512` (mistral) — 308ms probe
12. `ministral-3b-latest` (mistral) — 321ms probe
13. `ministral-8b-latest` (mistral) — 338ms probe
14. `ministral-8b-2512` (mistral) — 344ms probe
15. `stepfun-ai/step-5-preview` (nvidia) — 352ms probe
16. `voxtral-small-2507` (mistral) — 389ms probe
17. `voxtral-small-latest` (mistral) — 411ms probe
18. `ministral-14b-latest` (mistral) — 443ms probe
19. `ministral-14b-2512` (mistral) — 446ms probe
20. `codestral-latest` (mistral) — 527ms probe
21. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 535ms probe
22. `codestral-2508` (mistral) — 548ms probe
23. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 623ms probe
24. `minimaxai/minimax-m3.1-flash` (nvidia) — 629ms probe
25. `thinkingmachines/inkling-2-small` (nvidia) — 639ms probe
26. `~recursive/flint-latest:free` (openrouter) — 713ms probe
27. `gemma4:31b` (llm7) — 761ms probe
28. `recursive/flint-v1.1:free` (openrouter) — 785ms probe
29. `meta/muse-ember-1.1:free` (openrouter) — 1073ms probe
30. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 2749ms probe
31. `z-ai/glm-5.3-flash` (nvidia) — 3922ms probe
32. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 4369ms probe

**Tool calling** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
2. `stepfun-ai/step-5-preview` (nvidia) — 1048k ctx
3. `thinkingmachines/inkling-2-mini` (nvidia) — 1048k ctx
4. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
5. `meta/muse-ember-1.1:free` (openrouter) — 1048k ctx
6. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1000k ctx
7. `z-ai/glm-5.3-flash` (nvidia) — 1000k ctx
8. `minimaxai/minimax-m3.1-flash` (nvidia) — 262k ctx
9. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 262k ctx
10. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 262k ctx
11. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
12. `ministral-14b-2512` (mistral) — 262k ctx
13. `ministral-14b-latest` (mistral) — 262k ctx
14. `ministral-8b-2512` (mistral) — 262k ctx
15. `ministral-8b-latest` (mistral) — 262k ctx
16. `recursive/flint-v1.1:free` (openrouter) — 262k ctx
17. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
18. `codestral-2508` (mistral) — 256k ctx
19. `codestral-latest` (mistral) — 256k ctx
20. `openai/gpt-oss-120b` (groq) — 131k ctx
21. `openai/gpt-oss-20b` (groq) — 131k ctx
22. `qwen/qwen3.8-27b` (groq) — 131k ctx
23. `ministral-3b-2512` (mistral) — 131k ctx
24. `ministral-3b-latest` (mistral) — 131k ctx
25. `nvidia/nemotron-3.5-bolt-e4b` (nvidia) — 65k ctx
26. `voxtral-small-2507` (mistral) — 32k ctx
27. `voxtral-small-latest` (mistral) — 32k ctx

**Reasoning** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
2. `stepfun-ai/step-5-preview` (nvidia) — 1048k ctx
3. `thinkingmachines/inkling-2-mini` (nvidia) — 1048k ctx
4. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
5. `meta/muse-ember-1.1:free` (openrouter) — 1048k ctx
6. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1000k ctx
7. `z-ai/glm-5.3-flash` (nvidia) — 1000k ctx
8. `minimaxai/minimax-m3.1-flash` (nvidia) — 262k ctx
9. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 262k ctx
10. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 262k ctx
11. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
12. `recursive/flint-v1.1:free` (openrouter) — 262k ctx
13. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
14. `openai/gpt-oss-120b` (groq) — 131k ctx
15. `openai/gpt-oss-20b` (groq) — 131k ctx
16. `qwen/qwen3.8-27b` (groq) — 131k ctx
17. `nvidia/nemotron-3.5-bolt-e4b` (nvidia) — 65k ctx

**Vision (image input)** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
2. `stepfun-ai/step-5-preview` (nvidia) — 1048k ctx
3. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
4. `meta/muse-ember-1.1:free` (openrouter) — 1048k ctx
5. `z-ai/glm-5.3-flash` (nvidia) — 1000k ctx
6. `minimaxai/minimax-m3.1-flash` (nvidia) — 262k ctx
7. `mistralai/mistral-large-4-1t-a52b` (nvidia) — 262k ctx
8. `nvidia/ising-calibration-1.5-31b` (nvidia) — 262k ctx
9. `ministral-14b-2512` (mistral) — 262k ctx
10. `ministral-14b-latest` (mistral) — 262k ctx
11. `ministral-8b-2512` (mistral) — 262k ctx
12. `ministral-8b-latest` (mistral) — 262k ctx
13. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
14. `qwen/qwen3.8-27b` (groq) — 131k ctx
15. `ministral-3b-2512` (mistral) — 131k ctx
16. `ministral-3b-latest` (mistral) — 131k ctx

_Not covered by any current lane: embeddings — all lanes are text chat models. These leaderboards apply when such lanes are added._


## Deprecation feed audit (shadow probes)

The vendor deprecation feed tracks first-party APIs, but aggregator lanes may still serve pinned snapshots. Retired-flagged models keep their `retired` status while a daily shadow probe records what the model actually does. Disagreements are listed here for review before the skip rule changes.

| Model | Lane | Feed says | Probe says | Disagreeing for |
|---|---|---|---|---|
| `DeepSeek-V4-Flash-0731` | llm7 | retired | active (13256ms) | 1 day(s) |


## Lane quotas (daily snapshot)

Where each lane stands on its free allowance. Quota comes from rate-limit headers captured off the probe responses (zero extra requests), except OpenRouter which needs one daily call to its key endpoint. Keys never leave the private verifier repo; only aggregate remaining counts are published here.

| Lane | Source | Requests remaining | Request limit | Reset / note |
|---|---|---|---|---|
| groq | response-headers | 6999 | 7000 | resets in 12.342s |
| nvidia | response-headers | — | — |  |
| mistral | response-headers | 58 | 60 |  |
| zai | none | — | — | no quota API; console only |
| ollama | none | — | — | no quota API; settings page only |
| cohere | none | — | — | no documented quota endpoint |
| openrouter | key-endpoint | 100 | 100 | used today: 0 |
| llm7 | response-headers | — | — |  |


## Methodology

1. Check [aimodelwatch](https://aimodelwatch.dev) deprecations (free, keyless). Retired models skip the official probe, but a shadow probe still runs daily to audit feed accuracy (see above).
2. Snapshot each lane's `/v1/models` catalog.
3. Probe survivors with a tiny `hi` completion on a real free-tier key. The probe is the ground truth.
4. Three consecutive probe failures -> `unhealthy` (flagged, not silently kept).

## Disclaimer

Independent community resource, not affiliated with any provider. Free tiers change fast — verify before relying on this for anything that matters.
