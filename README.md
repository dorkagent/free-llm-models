# Free LLM Models — daily-verified registry

Which free API models actually work *right now*, verified daily with real free-tier keys — not copied from pricing pages.

_Last verified: 2026-12-20T18:12:59Z_

## Models by lane

Full per-lane tables are collapsible below. Statuses: **active** = answered the probe · **deprecated** = works but retirement announced · **retired** = gone per aimodelwatch · **dead/unhealthy** = probe failed (unhealthy = 3+ days) · **not-chat** = not a chat model · **rate-limited** = 429 on probe day.

<details><summary><b>groq</b> — 4/11 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `whisper-large-v3-turbo` | **not-chat** | — | ctx 0k | 2026-12-20 |
| `whisper-large-v3` | **not-chat** | — | ctx 0k | 2026-12-20 |
| `meta-llama/llama-prompt-guard-2-86m` | **not-chat** | — | ctx 0k | 2026-12-20 |
| `openai/gpt-oss-safeguard-20b` | **not-chat** | — | ctx 131k, tools, reasoning | 2026-12-20 |
| `allam-2-7b` | **active** | 259ms | ctx 4k | 2026-12-20 |
| `qwen/qwen3.8-27b` | **active** | 80ms | ctx 131k, tools, reasoning, vision | 2026-12-20 |
| `meta-llama/llama-prompt-guard-2-22m` | **not-chat** | — | ctx 0k | 2026-12-20 |
| `canopylabs/orpheus-arabic-saudi` | **not-chat** | — | ctx 4k | 2026-12-20 |
| `canopylabs/orpheus-v1-english` | **not-chat** | — | ctx 4k | 2026-12-20 |
| `openai/gpt-oss-20b` | **active** | 168ms | ctx 131k, tools, reasoning | 2026-12-20 |
| `openai/gpt-oss-120b` | **active** | 242ms | ctx 131k, tools, reasoning | 2026-12-20 |

</details>

<details><summary><b>nvidia</b> — 7/33 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `bigcode/starcoder2-15b` | **dead** | — | — | 2026-12-20 |
| `fastino/gliner2-pii` | **dead** | — | — | 2026-12-20 |
| `google/gemma-3-12b-it` | **dead** | — | — | 2026-12-20 |
| `google/gemma-3-4b-it` | **dead** | — | — | 2026-12-20 |
| `minimaxai/minimax-m3.1-flash` | **dead** | — | ctx 262k, tools, reasoning, vision | 2026-12-20 |
| `moonshotai/kimi-k3.1-pro` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-20 |
| `nvidia/ai-synthetic-video-detector` | **not-chat** | — | — | 2026-12-20 |
| `nvidia/cosmos-reason2-8b` | **dead** | — | — | 2026-12-20 |
| `nvidia/embed-qa-4` | **not-chat** | — | — | 2026-12-20 |
| `nvidia/ising-calibration-1.5-31b` | **not-chat** | — | ctx 131k, vision | 2026-12-20 |
| `nvidia/llama-3.1-nemoguard-8b-topic-control` | **not-chat** | — | — | 2026-12-20 |
| `nvidia/llama-3.1-nemotron-safety-guard-8b-v3` | **not-chat** | — | ctx 8k | 2026-12-20 |
| `nvidia/llama-3.2-nemoretriever-1b-vlm-embed-v1` | **not-chat** | — | — | 2026-12-20 |
| `nvidia/llama-3.2-nv-embedqa-1b-v1` | **not-chat** | — | — | 2026-12-20 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | **active** | 280ms | ctx 256k, tools, reasoning, vision | 2026-12-20 |
| `nvidia/nemotron-3-ultra-550b-a55b` | **not-chat** | — | ctx 1000k, tools, reasoning | 2026-12-20 |
| `nvidia/nemotron-3.5-bolt-e4b` | **dead** | — | ctx 65k, tools, reasoning | 2026-12-20 |
| `nvidia/nemotron-3.5-decision-8b` | **dead** | — | — | 2026-12-20 |
| `nvidia/nemotron-3.5-embed-1b` | **not-chat** | — | — | 2026-12-20 |
| `nvidia/nemotron-3.5-embed-8b` | **not-chat** | — | — | 2026-12-20 |
| `nvidia/nemotron-3.5-lightning-30b-a3b` | **active** | 441ms | ctx 1048k, tools, reasoning | 2026-12-20 |
| `nvidia/nemotron-3.5-super-vl-120b-a12b` | **active** | 354ms | ctx 1048k, tools, reasoning, vision | 2026-12-20 |
| `nvidia/nv-embedqa-mistral-7b-v2` | **not-chat** | — | — | 2026-12-20 |
| `nvidia/nvclip` | **dead** | — | — | 2026-12-20 |
| `nvidia/riva-translate-4b-instruct-v2` | **dead** | — | ctx 8k | 2026-12-20 |
| `perplexity-ai/pplx-decider-v1.3` | **dead** | — | — | 2026-12-20 |
| `poolside/laguna-xs-2.1` | **active** | 7921ms | ctx 262k, tools, reasoning | 2026-12-20 |
| `qwen/qwen4-35b-a3b` | **active** | 597ms | ctx 1048k, tools, reasoning, vision | 2026-12-20 |
| `snowflake/arctic-embed-l` | **not-chat** | — | — | 2026-12-20 |
| `stepfun-ai/step-5-preview` | **dead** | — | ctx 1048k, tools, reasoning, vision | 2026-12-20 |
| `thinkingmachines/inkling-2-mini` | **active** | 18384ms | ctx 1048k, tools, reasoning | 2026-12-20 |
| `thinkingmachines/inkling-2-small` | **active** | 1740ms | ctx 1048k, tools, reasoning, vision | 2026-12-20 |
| `z-ai/glm-5.3-flash` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-20 |

</details>

<details><summary><b>mistral</b> — 10/51 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `codestral-2508` | **active** | 748ms | ctx 256k, tools | 2026-12-20 |
| `codestral-latest` | **active** | 393ms | ctx 256k, tools | 2026-12-20 |
| `mistral-code-latest` | **rate-limited** | — | — | 2026-12-20 |
| `mistral-code-fim-latest` | **rate-limited** | — | — | 2026-12-20 |
| `ministral-14b-2512` | **active** | 383ms | ctx 262k, tools, vision | 2026-12-20 |
| `ministral-14b-latest` | **active** | 384ms | ctx 262k, tools, vision | 2026-12-20 |
| `ministral-3b-2512` | **active** | 420ms | ctx 131k, tools, vision | 2026-12-20 |
| `ministral-3b-latest` | **active** | 357ms | ctx 131k, tools, vision | 2026-12-20 |
| `ministral-8b-2512` | **active** | 431ms | ctx 262k, tools, vision | 2026-12-20 |
| `ministral-8b-latest` | **active** | 459ms | ctx 262k, tools, vision | 2026-12-20 |
| `mistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-20 |
| `mistral-medium` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-20 |
| `mistral-medium-3-5` | **rate-limited** | — | — | 2026-12-20 |
| `mistral-medium-3.5` | **rate-limited** | — | — | 2026-12-20 |
| `mistral-medium-3` | **rate-limited** | — | — | 2026-12-20 |
| `mistral-medium-2604` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-20 |
| `mistral-vibe-cli-latest` | **rate-limited** | — | — | 2026-12-20 |
| `mistral-vibe-cli-with-tools` | **rate-limited** | — | — | 2026-12-20 |
| `magistral-medium-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-20 |
| `mistral-small-2603` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-20 |
| `mistral-small-latest` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-20 |
| `mistral-vibe-cli-fast` | **rate-limited** | — | — | 2026-12-20 |
| `magistral-small-latest` | **rate-limited** | — | — | 2026-12-20 |
| `voxtral-small-2507` | **active** | 458ms | ctx 32k, tools | 2026-12-20 |
| `voxtral-small-latest` | **active** | 386ms | ctx 32k, tools | 2026-12-20 |
| `codestral-embed` | **not-chat** | — | ctx 8k | 2026-12-20 |
| `codestral-embed-2505` | **not-chat** | — | ctx 8k | 2026-12-20 |
| `mistral-embed-2312` | **not-chat** | — | ctx 8k | 2026-12-20 |
| `mistral-embed` | **not-chat** | — | ctx 8k | 2026-12-20 |
| `mistral-moderation-2603` | **not-chat** | — | — | 2026-12-20 |
| `mistral-ocr-2512` | **not-chat** | — | — | 2026-12-20 |
| `mistral-ocr-3-0` | **not-chat** | — | — | 2026-12-20 |
| `mistral-ocr-3` | **not-chat** | — | — | 2026-12-20 |
| `mistral-ocr-latest` | **not-chat** | — | — | 2026-12-20 |
| `mistral-ocr-4` | **not-chat** | — | — | 2026-12-20 |
| `mistral-ocr-4-1` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-mini-2602` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-mini-latest` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-mini-transcribe-3` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-mini-transcribe-3-0` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-mini-transcribe-realtime-2602` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-mini-realtime-2602` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-mini-realtime-latest` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-mini-transcribe-realtime-3` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-mini-transcribe-realtime-3-0` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-small-transcribe-3` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-small-transcribe-3-0` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-mini-tts-2603` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-mini-tts-latest` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-mini-tts-3-0` | **not-chat** | — | — | 2026-12-20 |
| `voxtral-mini-tts-3` | **not-chat** | — | — | 2026-12-20 |

</details>

<details><summary><b>zai</b> — 2/3 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `glm-4.7-flash` | **active** | 863ms | ctx 202k, tools, reasoning | 2026-12-20 |
| `glm-4.5-flash` | **active** | 1319ms | ctx 131k, tools, reasoning | 2026-12-20 |
| `glm-4.6v-flash` | **rate-limited** | — | ctx 131k, tools, reasoning, vision | 2026-12-20 |

</details>

<details><summary><b>ollama</b> — 0/29 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `mimo-v2.6-pro` | **dead** | — | — | 2026-12-20 |
| `gpt-oss:20b` | **dead** | — | — | 2026-12-20 |
| `kimi-k2.7-code` | **dead** | — | ctx 262k | 2026-12-20 |
| `nemotron-3-super` | **dead** | — | — | 2026-12-20 |
| `clef-2:35b-a3b` | **not-chat** | — | — | 2026-12-20 |
| `beam` | **dead** | — | — | 2026-12-20 |
| `deepseek-v4.1-flash:1214` | **dead** | — | — | 2026-12-20 |
| `deepseek-v4-pro:0813` | **dead** | — | ctx 1000k | 2026-12-20 |
| `mistral-large-4` | **dead** | — | ctx 1000k | 2026-12-20 |
| `glm-5.3` | **dead** | — | — | 2026-12-20 |
| `kimi-k3` | **dead** | — | ctx 1048k | 2026-12-20 |
| `muse-spark-open` | **dead** | — | — | 2026-12-20 |
| `ergo` | **dead** | — | — | 2026-12-20 |
| `kimi-k2.6` | **dead** | — | ctx 262k | 2026-12-20 |
| `hy4` | **dead** | — | — | 2026-12-20 |
| `kimi-k3.1-pro` | **dead** | — | ctx 1048k | 2026-12-20 |
| `clef:27b` | **not-chat** | — | — | 2026-12-20 |
| `minimax-m3` | **dead** | — | — | 2026-12-20 |
| `nemotron-3-ultra` | **dead** | — | — | 2026-12-20 |
| `inkling-2-small` | **dead** | — | — | 2026-12-20 |
| `deepseek-v4.1-flash` | **dead** | — | — | 2026-12-20 |
| `deepseek-v4.1-flash:1017` | **dead** | — | — | 2026-12-20 |
| `glm-5.3-flash` | **dead** | — | — | 2026-12-20 |
| `glm-5.4` | **dead** | — | — | 2026-12-20 |
| `minimax-m3.1-flash` | **dead** | — | — | 2026-12-20 |
| `glm-5.2` | **dead** | — | — | 2026-12-20 |
| `gpt-oss:120b` | **dead** | — | — | 2026-12-20 |
| `mimo-v2.6-flash` | **dead** | — | — | 2026-12-20 |
| `gemma4:31b` | **dead** | — | — | 2026-12-20 |

</details>

<details><summary><b>cohere</b> — 0/1 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `command-r7b-12-2024` | **deprecated** | 239ms | ctx 128k, tools | 2026-12-20 |

</details>

<details><summary><b>openrouter</b> — 5/14 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `prime-intellect/intellect-4:free` | **dead** | — | ctx 1048k, tools, reasoning | 2026-12-20 |
| `scaledown/toolcall-fast:free` | **not-chat** | — | ctx 100k, tools | 2026-12-20 |
| `~recursive/flint-latest:free` | **active** | 950ms | — | 2026-12-20 |
| `recursive/flint-v1.1:free` | **active** | 1605ms | ctx 262k, tools, reasoning | 2026-12-20 |
| `scaledown/toolcall:free` | **not-chat** | — | ctx 1000k, tools | 2026-12-20 |
| `liquid/lfm-3-1.7b:free` | **dead** | — | ctx 262k, tools, reasoning | 2026-12-20 |
| `nvidia/nemotron-3.5-super-vl:free` | **dead** | — | ctx 1000k, tools, reasoning, vision | 2026-12-20 |
| `~z-ai/glm-latest:free` | **active** | 1106ms | ctx 1048k, tools, reasoning, vision | 2026-12-20 |
| `z-ai/glm-5.3:free` | **active** | 2744ms | ctx 1048k, tools, reasoning | 2026-12-20 |
| `nvidia/nemotron-3.5-lightning:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-20 |
| `nvidia/nemotron-3-ultra-550b-a55b:free` | **dead** | — | ctx 1000k, tools, reasoning | 2026-12-20 |
| `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | **dead** | — | ctx 256k, tools, reasoning, vision | 2026-12-20 |
| `google/gemma-4-26b-a4b-it:free` | **active** | 453ms | ctx 262k, tools, reasoning, vision | 2026-12-20 |
| `google/gemma-4-31b-it:free` | **rate-limited** | — | ctx 262k, tools, reasoning, vision | 2026-12-20 |

</details>

<details><summary><b>llm7</b> — 3/10 active</summary>

| Model | Status | Latency | Capabilities | Last check |
|---|---|---|---|---|
| `DeepSeek-V4-Flash-0731` | **retired** | — | ctx 1000k | 2026-12-20 |
| `GLM-5.3-Flash` | **not-chat** | — | — | 2026-12-20 |
| `codestral-latest` | **not-chat** | — | — | 2026-12-20 |
| `gemma4:31b` | **active** | 13516ms | — | 2026-12-20 |
| `glm-5.2` | **dead** | — | — | 2026-12-20 |
| `gpt-oss:20b` | **active** | 938ms | — | 2026-12-20 |
| `minimax-m2.7` | **not-chat** | — | — | 2026-12-20 |
| `minimax-m3` | **dead** | — | — | 2026-12-20 |
| `mistral-Nemo-Instruct-2407` | **active** | 262ms | — | 2026-12-20 |
| `nemotron-3-nano:30b` | **not-chat** | — | — | 2026-12-20 |

</details>


## Right model for the right job (verified-active only)

**Long context** (ranked):
1. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 1,048,576 tokens
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1,048,576 tokens
3. `qwen/qwen4-35b-a3b` (nvidia) — 1,048,576 tokens
4. `thinkingmachines/inkling-2-mini` (nvidia) — 1,048,576 tokens
5. `thinkingmachines/inkling-2-small` (nvidia) — 1,048,576 tokens
6. `~z-ai/glm-latest:free` (openrouter) — 1,048,576 tokens
7. `z-ai/glm-5.3:free` (openrouter) — 1,048,576 tokens
8. `poolside/laguna-xs-2.1` (nvidia) — 262,144 tokens
9. `ministral-14b-2512` (mistral) — 262,144 tokens
10. `ministral-14b-latest` (mistral) — 262,144 tokens
11. `ministral-8b-2512` (mistral) — 262,144 tokens
12. `ministral-8b-latest` (mistral) — 262,144 tokens
13. `recursive/flint-v1.1:free` (openrouter) — 262,144 tokens
14. `google/gemma-4-26b-a4b-it:free` (openrouter) — 262,144 tokens
15. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256,000 tokens
16. `codestral-2508` (mistral) — 256,000 tokens
17. `codestral-latest` (mistral) — 256,000 tokens
18. `glm-4.7-flash` (zai) — 202,752 tokens
19. `qwen/qwen3.8-27b` (groq) — 131,072 tokens
20. `openai/gpt-oss-20b` (groq) — 131,072 tokens
21. `openai/gpt-oss-120b` (groq) — 131,072 tokens
22. `ministral-3b-2512` (mistral) — 131,072 tokens
23. `ministral-3b-latest` (mistral) — 131,072 tokens
24. `glm-4.5-flash` (zai) — 131,072 tokens
25. `voxtral-small-2507` (mistral) — 32,768 tokens
26. `voxtral-small-latest` (mistral) — 32,768 tokens
27. `allam-2-7b` (groq) — 4,096 tokens

**Speed** (ranked):
1. `qwen/qwen3.8-27b` (groq) — 80ms probe
2. `openai/gpt-oss-20b` (groq) — 168ms probe
3. `openai/gpt-oss-120b` (groq) — 242ms probe
4. `allam-2-7b` (groq) — 259ms probe
5. `mistral-Nemo-Instruct-2407` (llm7) — 262ms probe
6. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 280ms probe
7. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 354ms probe
8. `ministral-3b-latest` (mistral) — 357ms probe
9. `ministral-14b-2512` (mistral) — 383ms probe
10. `ministral-14b-latest` (mistral) — 384ms probe
11. `voxtral-small-latest` (mistral) — 386ms probe
12. `codestral-latest` (mistral) — 393ms probe
13. `ministral-3b-2512` (mistral) — 420ms probe
14. `ministral-8b-2512` (mistral) — 431ms probe
15. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 441ms probe
16. `google/gemma-4-26b-a4b-it:free` (openrouter) — 453ms probe
17. `voxtral-small-2507` (mistral) — 458ms probe
18. `ministral-8b-latest` (mistral) — 459ms probe
19. `qwen/qwen4-35b-a3b` (nvidia) — 597ms probe
20. `codestral-2508` (mistral) — 748ms probe
21. `glm-4.7-flash` (zai) — 863ms probe
22. `gpt-oss:20b` (llm7) — 938ms probe
23. `~recursive/flint-latest:free` (openrouter) — 950ms probe
24. `~z-ai/glm-latest:free` (openrouter) — 1106ms probe
25. `glm-4.5-flash` (zai) — 1319ms probe
26. `recursive/flint-v1.1:free` (openrouter) — 1605ms probe
27. `thinkingmachines/inkling-2-small` (nvidia) — 1740ms probe
28. `z-ai/glm-5.3:free` (openrouter) — 2744ms probe
29. `poolside/laguna-xs-2.1` (nvidia) — 7921ms probe
30. `gemma4:31b` (llm7) — 13516ms probe
31. `thinkingmachines/inkling-2-mini` (nvidia) — 18384ms probe

**Tool calling** (ranked):
1. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 1048k ctx
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
3. `qwen/qwen4-35b-a3b` (nvidia) — 1048k ctx
4. `thinkingmachines/inkling-2-mini` (nvidia) — 1048k ctx
5. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
6. `~z-ai/glm-latest:free` (openrouter) — 1048k ctx
7. `z-ai/glm-5.3:free` (openrouter) — 1048k ctx
8. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
9. `ministral-14b-2512` (mistral) — 262k ctx
10. `ministral-14b-latest` (mistral) — 262k ctx
11. `ministral-8b-2512` (mistral) — 262k ctx
12. `ministral-8b-latest` (mistral) — 262k ctx
13. `recursive/flint-v1.1:free` (openrouter) — 262k ctx
14. `google/gemma-4-26b-a4b-it:free` (openrouter) — 262k ctx
15. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
16. `codestral-2508` (mistral) — 256k ctx
17. `codestral-latest` (mistral) — 256k ctx
18. `glm-4.7-flash` (zai) — 202k ctx
19. `qwen/qwen3.8-27b` (groq) — 131k ctx
20. `openai/gpt-oss-20b` (groq) — 131k ctx
21. `openai/gpt-oss-120b` (groq) — 131k ctx
22. `ministral-3b-2512` (mistral) — 131k ctx
23. `ministral-3b-latest` (mistral) — 131k ctx
24. `glm-4.5-flash` (zai) — 131k ctx
25. `voxtral-small-2507` (mistral) — 32k ctx
26. `voxtral-small-latest` (mistral) — 32k ctx

**Reasoning** (ranked):
1. `nvidia/nemotron-3.5-lightning-30b-a3b` (nvidia) — 1048k ctx
2. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
3. `qwen/qwen4-35b-a3b` (nvidia) — 1048k ctx
4. `thinkingmachines/inkling-2-mini` (nvidia) — 1048k ctx
5. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
6. `~z-ai/glm-latest:free` (openrouter) — 1048k ctx
7. `z-ai/glm-5.3:free` (openrouter) — 1048k ctx
8. `poolside/laguna-xs-2.1` (nvidia) — 262k ctx
9. `recursive/flint-v1.1:free` (openrouter) — 262k ctx
10. `google/gemma-4-26b-a4b-it:free` (openrouter) — 262k ctx
11. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
12. `glm-4.7-flash` (zai) — 202k ctx
13. `qwen/qwen3.8-27b` (groq) — 131k ctx
14. `openai/gpt-oss-20b` (groq) — 131k ctx
15. `openai/gpt-oss-120b` (groq) — 131k ctx
16. `glm-4.5-flash` (zai) — 131k ctx

**Vision (image input)** (ranked):
1. `nvidia/nemotron-3.5-super-vl-120b-a12b` (nvidia) — 1048k ctx
2. `qwen/qwen4-35b-a3b` (nvidia) — 1048k ctx
3. `thinkingmachines/inkling-2-small` (nvidia) — 1048k ctx
4. `~z-ai/glm-latest:free` (openrouter) — 1048k ctx
5. `ministral-14b-2512` (mistral) — 262k ctx
6. `ministral-14b-latest` (mistral) — 262k ctx
7. `ministral-8b-2512` (mistral) — 262k ctx
8. `ministral-8b-latest` (mistral) — 262k ctx
9. `google/gemma-4-26b-a4b-it:free` (openrouter) — 262k ctx
10. `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` (nvidia) — 256k ctx
11. `qwen/qwen3.8-27b` (groq) — 131k ctx
12. `ministral-3b-2512` (mistral) — 131k ctx
13. `ministral-3b-latest` (mistral) — 131k ctx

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
