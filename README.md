# Free LLM Models — daily-verified registry

Which free API models actually work *right now*, verified daily with real free-tier keys — not copied from pricing pages.

_Last verified: 2026-12-16T22:06:44Z_

## Models by lane

Full per-lane tables are collapsible below. Statuses: **active** = answered the probe · **deprecated** = works but retirement announced · **retired** = gone per aimodelwatch · **dead/unhealthy** = probe failed (unhealthy = 3+ days) · **not-chat** = not a chat model · **rate-limited** = 429 on probe day.

<details><summary><b>groq</b> — 4/11 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `canopylabs/orpheus-arabic-saudi` | **not-chat** | — | ctx 4k | 2026-12-16 |
| `allam-2-7b` | **active** | 267ms | ctx 4k | 2026-12-16 |
| `meta-llama/llama-prompt-guard-2-22m` | **not-chat** | — | ctx 0k | 2026-12-16 |
| `openai/gpt-oss-20b` | **active** | 86ms | ctx 131k, tools, reasoning | 2026-12-16 |
| `qwen/qwen3.8-27b` | **active** | 293ms | ctx 131k, tools, reasoning, vision | 2026-12-16 |
| `meta-llama/llama-prompt-guard-2-86m` | **not-chat** | — | ctx 0k | 2026-12-16 |
| `openai/gpt-oss-safeguard-20b` | **not-chat** | — | ctx 131k, tools, reasoning | 2026-12-16 |
| `openai/gpt-oss-120b` | **active** | 162ms | ctx 131k, tools, reasoning | 2026-12-16 |
| `whisper-large-v3` | **not-chat** | — | ctx 0k | 2026-12-16 |
| `canopylabs/orpheus-v1-english` | **not-chat** | — | ctx 4k | 2026-12-16 |
| `whisper-large-v3-turbo` | **not-chat** | — | ctx 0k | 2026-12-16 |

</details>

<details><summary><b>nvidia</b> — 10/33 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `bigcode/starcoder2-15b` | **dead** | — | — | 2026-12-16 |
| `fastino/gliner2-pii` | **not-chat** | — | — | 2026-12-16 |
| `google/gemma-3-12b-it` | **dead** | — | — | 2026-12-16 |
| `google/gemma-3-4b-it` | **dead** | — | — | 2026-12-16 |
| `minimaxai/minimax-m3.1-flash` | **dead** | — | ctx 262k, tools, reasoning, vision | 2026-12-16 |
| `moonshotai/kimi-k3.1-pro` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-16 |
| `nvidia/ai-synthetic-video-detector` | **not-chat** | — | — | 2026-12-16 |
| `nvidia/cosmos-reason2-8b` | **dead** | — | — | 2026-12-16 |
| `nvidia/embed-qa-4` | **not-chat** | — | — | 2026-12-16 |
| `nvidia/ising-calibration-1.5-31b` | **dead** | — | ctx 131k, vision | 2026-12-16 |
| `nvidia/llama-3.1-nemoguard-8b-topic-control` | **not-chat** | — | — | 2026-12-16 |
| `nvidia/llama-3.1-nemotron-safety-guard-8b-v3` | **not-chat** | — | ctx 128k | 2026-12-16 |
| `nvidia/llama-3.2-nemoretriever-1b-vlm-embed-v1` | **not-chat** | — | — | 2026-12-16 |
| `nvidia/llama-3.2-nv-embedqa-1b-v1` | **not-chat** | — | — | 2026-12-16 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | **active** | 323ms | ctx 256k, tools, reasoning, vision | 2026-12-16 |
| `nvidia/nemotron-3-ultra-550b-a55b` | **active** | 401ms | ctx 1000k, tools, reasoning | 2026-12-16 |
| `nvidia/nemotron-3.5-bolt-e4b` | **active** | 254ms | ctx 65k, tools, reasoning | 2026-12-16 |
| `nvidia/nemotron-3.5-decision-8b` | **dead** | — | — | 2026-12-16 |
| `nvidia/nemotron-3.5-embed-1b` | **not-chat** | — | — | 2026-12-16 |
| `nvidia/nemotron-3.5-embed-8b` | **not-chat** | — | — | 2026-12-16 |
| `nvidia/nemotron-3.5-lightning-30b-a3b` | **active** | 161ms | ctx 262k, tools, reasoning | 2026-12-16 |
| `nvidia/nemotron-3.5-super-vl-120b-a12b` | **active** | 374ms | ctx 1048k, tools, reasoning, vision | 2026-12-16 |
| `nvidia/nv-embedqa-mistral-7b-v2` | **not-chat** | — | — | 2026-12-16 |
| `nvidia/nvclip` | **dead** | — | — | 2026-12-16 |
| `nvidia/riva-translate-4b-instruct-v2` | **active** | 897ms | ctx 8k | 2026-12-16 |
| `perplexity-ai/pplx-decider-v1.3` | **dead** | — | — | 2026-12-16 |
| `poolside/laguna-xs-2.1` | **active** | 107ms | ctx 262k, tools, reasoning | 2026-12-16 |
| `qwen/qwen4-35b-a3b` | **active** | 312ms | ctx 1048k, tools, reasoning, vision | 2026-12-16 |
| `snowflake/arctic-embed-l` | **not-chat** | — | — | 2026-12-16 |
| `stepfun-ai/step-5-preview` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-16 |
| `thinkingmachines/inkling-2-mini` | **active** | 320ms | ctx 1048k, tools, reasoning | 2026-12-16 |
| `thinkingmachines/inkling-2-small` | **active** | 7464ms | ctx 1048k, tools, reasoning, vision | 2026-12-16 |
| `z-ai/glm-5.3-flash` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-16 |

</details>

<details><summary><b>mistral</b> — 10/51 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `codestral-2508` | **active** | 304ms | ctx 256k, tools | 2026-12-16 |
| `codestral-latest` | **active** | 281ms | ctx 256k, tools | 2026-12-16 |
| `mistral-code-latest` | **rate-limited** | — | — | 2026-12-16 |
| `mistral-code-fim-latest` | **rate-limited** | — | — | 2026-12-16 |
| `ministral-14b-2512` | **active** | 351ms | ctx 262k, tools, vision | 2026-12-16 |
| `ministral-14b-latest` | **active** | 343ms | ctx 262k, tools, vision | 2026-12-16 |
| `ministral-3b-2512` | **active** | 270ms | ctx 131k, tools, vision | 2026-12-16 |
| `ministral-3b-latest` | **active** | 269ms | ctx 131k, tools, vision | 2026-12-16 |
| `ministral-8b-2512` | **active** | 334ms | ctx 262k, tools, vision | 2026-12-16 |
| `ministral-8b-latest` | **active** | 453ms | ctx 262k, tools, vision | 2026-12-16 |
| `mistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-16 |
| `mistral-medium` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-16 |
| `mistral-medium-3-5` | **rate-limited** | — | — | 2026-12-16 |
| `mistral-medium-3.5` | **rate-limited** | — | — | 2026-12-16 |
| `mistral-medium-3` | **rate-limited** | — | — | 2026-12-16 |
| `mistral-medium-2604` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-16 |
| `mistral-vibe-cli-latest` | **rate-limited** | — | — | 2026-12-16 |
| `mistral-vibe-cli-with-tools` | **rate-limited** | — | — | 2026-12-16 |
| `magistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-16 |
| `mistral-small-2603` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-16 |
| `mistral-small-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-16 |
| `mistral-vibe-cli-fast` | **rate-limited** | — | — | 2026-12-16 |
| `magistral-small-latest` | **rate-limited** | — | — | 2026-12-16 |
| `voxtral-small-2507` | **active** | 330ms | ctx 32k, tools | 2026-12-16 |
| `voxtral-small-latest` | **active** | 303ms | ctx 32k, tools | 2026-12-16 |
| `codestral-embed` | **not-chat** | — | ctx 8k | 2026-12-16 |
| `codestral-embed-2505` | **not-chat** | — | ctx 8k | 2026-12-16 |
| `mistral-embed-2312` | **not-chat** | — | ctx 8k | 2026-12-16 |
| `mistral-embed` | **not-chat** | — | ctx 8k | 2026-12-16 |
| `mistral-moderation-2603` | **not-chat** | — | — | 2026-12-16 |
| `mistral-ocr-2512` | **not-chat** | — | — | 2026-12-16 |
| `mistral-ocr-3-0` | **not-chat** | — | — | 2026-12-16 |
| `mistral-ocr-3` | **not-chat** | — | — | 2026-12-16 |
| `mistral-ocr-latest` | **not-chat** | — | — | 2026-12-16 |
| `mistral-ocr-4` | **not-chat** | — | — | 2026-12-16 |
| `mistral-ocr-4-1` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-mini-2602` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-mini-latest` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-mini-transcribe-3` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-mini-transcribe-3-0` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-mini-transcribe-realtime-2602` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-mini-realtime-2602` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-mini-realtime-latest` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-mini-transcribe-realtime-3` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-mini-transcribe-realtime-3-0` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-small-transcribe-3` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-small-transcribe-3-0` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-mini-tts-2603` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-mini-tts-latest` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-mini-tts-3-0` | **not-chat** | — | — | 2026-12-16 |
| `voxtral-mini-tts-3` | **not-chat** | — | — | 2026-12-16 |

</details>

<details><summary><b>zai</b> — 1/3 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `glm-4.7-flash` | **rate-limited** | — | ctx 202k, tools, reasoning | 2026-12-16 |
| `glm-4.5-flash` | **dead** | — | ctx 131k, tools, reasoning | 2026-12-16 |
| `glm-4.6v-flash` | **active** | 663ms | ctx 131k, tools, reasoning, vision | 2026-12-16 |

</details>

<details><summary><b>ollama</b> — 0/28 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `glm-5.3` | **dead** | — | — | 2026-12-16 |
| `glm-5.3-flash` | **dead** | — | — | 2026-12-16 |
| `deepseek-v4.1-flash` | **dead** | — | — | 2026-12-16 |
| `nemotron-3-super` | **dead** | — | — | 2026-12-16 |
| `glm-5.2` | **dead** | — | — | 2026-12-16 |
| `kimi-k2.6` | **dead** | — | ctx 262k | 2026-12-16 |
| `kimi-k2.7-code` | **dead** | — | ctx 262k | 2026-12-16 |
| `inkling-2-small` | **dead** | — | — | 2026-12-16 |
| `kimi-k3` | **dead** | — | ctx 1048k | 2026-12-16 |
| `kimi-k3.1-pro` | **dead** | — | ctx 1048k | 2026-12-16 |
| `nemotron-3-ultra` | **dead** | — | — | 2026-12-16 |
| `hy4` | **dead** | — | — | 2026-12-16 |
| `gpt-oss:20b` | **dead** | — | — | 2026-12-16 |
| `deepseek-v4.1-flash:1214` | **dead** | — | — | 2026-12-16 |
| `beam` | **dead** | — | — | 2026-12-16 |
| `clef:27b` | **not-chat** | — | — | 2026-12-16 |
| `mimo-v2.6-flash` | **dead** | — | — | 2026-12-16 |
| `ergo` | **dead** | — | — | 2026-12-16 |
| `gpt-oss:120b` | **dead** | — | — | 2026-12-16 |
| `mistral-large-4` | **dead** | — | ctx 1000k | 2026-12-16 |
| `gemma4:31b` | **dead** | — | — | 2026-12-16 |
| `mimo-v2.6-pro` | **dead** | — | — | 2026-12-16 |
| `muse-spark-open` | **dead** | — | — | 2026-12-16 |
| `glm-5.4` | **dead** | — | — | 2026-12-16 |
| `deepseek-v4-pro:0813` | **dead** | — | ctx 1000k | 2026-12-16 |
| `minimax-m3` | **dead** | — | — | 2026-12-16 |
| `deepseek-v4.1-flash:1017` | **dead** | — | — | 2026-12-16 |
| `minimax-m3.1-flash` | **dead** | — | — | 2026-12-16 |

</details>

<details><summary><b>cohere</b> — 0/1 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `command-r7b-12-2024` | **deprecated** | 230ms | ctx 128k, tools | 2026-12-16 |

</details>

<details><summary><b>openrouter</b> — 4/13 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `scaledown/toolcall-fast:free` | **not-chat** | — | ctx 100k, tools | 2026-12-16 |
| `~recursive/flint-latest:free` | **active** | 776ms | — | 2026-12-16 |
| `recursive/flint-v1.1:free` | **active** | 698ms | ctx 262k, tools, reasoning | 2026-12-16 |
| `scaledown/toolcall:free` | **not-chat** | — | ctx 1000k, tools | 2026-12-16 |
| `liquid/lfm-3-1.7b:free` | **dead** | — | ctx 262k, tools, reasoning | 2026-12-16 |
| `nvidia/nemotron-3.5-super-vl:free` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-16 |
| `~z-ai/glm-latest:free` | **active** | 3161ms | ctx 1048k, tools, reasoning, vision | 2026-12-16 |
| `z-ai/glm-5.3:free` | **active** | 849ms | ctx 1048k, tools, reasoning | 2026-12-16 |
| `nvidia/nemotron-3.5-lightning:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-16 |
| `nvidia/nemotron-3-ultra-550b-a55b:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-16 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | **dead** | — | ctx 256k, tools, reasoning, vision | 2026-12-16 |
| `google/gemma-4-26b-a4b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-16 |
| `google/gemma-4-31b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-16 |

</details>

<details><summary><b>llm7</b> — 3/10 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `DeepSeek-V4-Flash-0731` | **retired** | — | ctx 1000k | 2026-12-16 |
| `GLM-5.3-Flash` | **not-chat** | — | — | 2026-12-16 |
| `codestral-latest` | **not-chat** | — | — | 2026-12-16 |
| `gemma4:31b` | **active** | 1023ms | — | 2026-12-16 |
| `glm-5.2` | **dead** | — | — | 2026-12-16 |
| `gpt-oss:20b` | **active** | 755ms | — | 2026-12-16 |
| `minimax-m2.7` | **active** | 272ms | — | 2026-12-16 |
| `minimax-m3` | **dead** | — | — | 2026-12-16 |
| `mistral-Nemo-Instruct-2407` | **rate-limited** | — | — | 2026-12-16 |
| `nemotron-3-nano:30b` | **not-chat** | — | — | 2026-12-16 |

</details>


## Right model for the right job (verified-active only)

**Long context** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1,048,576 tokens
2. `qwen/qwen4-35b-a3b` (nvidia) — 1,048,576 tokens
3. `thinkingmachines/inkling-2-mini` (nvidia) — 1,048,576 tokens
4. `thinkingmachines/inkling-2-small` (nvidia) — 1,048,576 tokens
5. `~z-ai/glm-latest:free` (openrouter) — 1,048,576 tokens
6. `z-ai/glm-5.3:free` (openrouter) — 1,048,576 tokens
7. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1,000,000 tokens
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
19. `qwen/qwen3.8-27b` (groq) — 131,072 tokens
20. `openai/gpt-oss-120b` (groq) — 131,072 tokens
21. `ministral-3b-2512` (mistral) — 131,072 tokens
22. `ministral-3b-latest` (mistral) — 131,072 tokens
23. `glm-4.6v-flash` (zai) — 131,072 tokens
24. `nvidia/nemotron-3.5-bolt-e4b` (nvidia) — 65,536 tokens
25. `voxtral-small-2507` (mistral) — 32,768 tokens
26. `voxtral-small-latest` (mistral) — 32,768 tokens
27. `nvidia/riva-translate-4b-instruct-v2` (nvidia) — 8,192 tokens
28. `allam-2-7b` (groq) — 4,096 tokens

**Speed** (ranked):
1. `openai/gpt-oss-20b` (groq) — 86ms probe
2. `poolside/laguna-xs-2.1` (nvidia) — 107ms probe
3. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 161ms probe
4. `openai/gpt-oss-120b` (groq) — 162ms probe
5. `nvidia/nemotron-3.5-bolt-e4b` (nvidia) — 254ms probe
6. `allam-2-7b` (groq) — 267ms probe
7. `ministral-3b-latest` (mistral) — 269ms probe
8. `ministral-3b-2512` (mistral) — 270ms probe
9. `minimax-m2.7` (llm7) — 272ms probe
10. `codestral-latest` (mistral) — 281ms probe
11. `qwen/qwen3.8-27b` (groq) — 293ms probe
12. `voxtral-small-latest` (mistral) — 303ms probe
13. `codestral-2508` (mistral) — 304ms probe
14. `qwen/qwen4-35b-a3b` (nvidia) — 312ms probe
15. `thinkingmachines/inkling-2-mini` (nvidia) — 320ms probe
16. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 323ms probe
17. `voxtral-small-2507` (mistral) — 330ms probe
18. `ministral-8b-2512` (mistral) — 334ms probe
19. `ministral-14b-latest` (mistral) — 343ms probe
20. `ministral-14b-2512` (mistral) — 351ms probe
21. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 374ms probe
22. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 401ms probe
23. `ministral-8b-latest` (mistral) — 453ms probe
24. `glm-4.6v-flash` (zai) — 663ms probe
25. `recursive/flint-v1.1:free` (openrouter) — 698ms probe
26. `gpt-oss:20b` (llm7) — 755ms probe
27. `~recursive/flint-latest:free` (openrouter) — 776ms probe
28. `z-ai/glm-5.3:free` (openrouter) — 849ms probe
29. `nvidia/riva-translate-4b-instruct-v2` (nvidia) — 897ms probe
30. `gemma4:31b` (llm7) — 1023ms probe
31. `~z-ai/glm-latest:free` (openrouter) — 3161ms probe
32. `thinkingmachines/inkling-2-small` (nvidia) — 7464ms probe

**Tool calling** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
2. `qwen/qwen4-35b-a3b` (nvidia) — 1048k ctx
3. `thinkingmachines/inkling-2-mini` (nvidia) — 1048k ctx
4. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
5. `~z-ai/glm-latest:free` (openrouter) — 1048k ctx
6. `z-ai/glm-5.3:free` (openrouter) — 1048k ctx
7. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1000k ctx
8. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 262k ctx
9. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
10. `ministral-14b-2512` (mistral) — 262k ctx
11. `ministral-14b-latest` (mistral) — 262k ctx
12. `ministral-8b-2512` (mistral) — 262k ctx
13. `ministral-8b-latest` (mistral) — 262k ctx
14. `recursive/flint-v1.1:free` (openrouter) — 262k ctx
15. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
16. `codestral-2508` (mistral) — 256k ctx
17. `codestral-latest` (mistral) — 256k ctx
18. `openai/gpt-oss-20b` (groq) — 131k ctx
19. `qwen/qwen3.8-27b` (groq) — 131k ctx
20. `openai/gpt-oss-120b` (groq) — 131k ctx
21. `ministral-3b-2512` (mistral) — 131k ctx
22. `ministral-3b-latest` (mistral) — 131k ctx
23. `glm-4.6v-flash` (zai) — 131k ctx
24. `nvidia/nemotron-3.5-bolt-e4b` (nvidia) — 65k ctx
25. `voxtral-small-2507` (mistral) — 32k ctx
26. `voxtral-small-latest` (mistral) — 32k ctx

**Reasoning** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
2. `qwen/qwen4-35b-a3b` (nvidia) — 1048k ctx
3. `thinkingmachines/inkling-2-mini` (nvidia) — 1048k ctx
4. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
5. `~z-ai/glm-latest:free` (openrouter) — 1048k ctx
6. `z-ai/glm-5.3:free` (openrouter) — 1048k ctx
7. `nvidia/nemotron-3-ultra-550b-a55b` (nvidia) — 1000k ctx
8. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 262k ctx
9. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
10. `recursive/flint-v1.1:free` (openrouter) — 262k ctx
11. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
12. `openai/gpt-oss-20b` (groq) — 131k ctx
13. `qwen/qwen3.8-27b` (groq) — 131k ctx
14. `openai/gpt-oss-120b` (groq) — 131k ctx
15. `glm-4.6v-flash` (zai) — 131k ctx
16. `nvidia/nemotron-3.5-bolt-e4b` (nvidia) — 65k ctx

**Vision (image input)** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
2. `qwen/qwen4-35b-a3b` (nvidia) — 1048k ctx
3. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
4. `~z-ai/glm-latest:free` (openrouter) — 1048k ctx
5. `ministral-14b-2512` (mistral) — 262k ctx
6. `ministral-14b-latest` (mistral) — 262k ctx
7. `ministral-8b-2512` (mistral) — 262k ctx
8. `ministral-8b-latest` (mistral) — 262k ctx
9. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
10. `qwen/qwen3.8-27b` (groq) — 131k ctx
11. `ministral-3b-2512` (mistral) — 131k ctx
12. `ministral-3b-latest` (mistral) — 131k ctx
13. `glm-4.6v-flash` (zai) — 131k ctx

_Not covered by any current lane: embeddings — all lanes are text chat models. These leaderboards apply when such lanes are added._


## Lane quotas (daily snapshot)

Where each lane stands on its free allowance. Quota comes from rate-limit headers captured off the probe responses (zero extra requests), except OpenRouter which needs one daily call to its key endpoint. Keys never leave the private verifier repo; only aggregate remaining counts are published here.

| Lane | Source | Requests remaining | Request limit | Reset / note |
|---|---|---|---|---|
| groq | response-headers | 99 | 100 | resets in 14m24s |
| nvidia | none | — | — | no quota API; dashboard only |
| mistral | response-headers | 59 | 60 |  |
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
