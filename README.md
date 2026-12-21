![DOTs](assets/hero-banner.png)

<p align="center"><img src="assets/drop-mark.png" width="72" alt="The DOTs mercury drop mark"></p>

# DOTs: dots-models

The model catalog of DOTs, kept as a public record.

The DOTs catalog at [dots.pm](https://dots.pm) carries 448 models from 57 providers. This repository is the public record of that catalog: how it is organized, the provider groups with their live counts, the full list of models by their application names, and the rules under which models are added and removed.

Counts and names on this page were verified against the live API (`GET https://dots.pm/v1/models`) and the application catalog on December 20, 2026.

## Equal access

Every model in the catalog is available to every holder, on the same terms.

There are no holder tiers in the catalog, no models locked behind a larger balance, and no per-model pricing for users. Inference is free for holders of at least 1 $DOTs. The only pacing is the shared per-wallet rate limit described in [dots-app/docs/access.md](https://github.com/dots-ai-labs/dots-app/blob/main/docs/access.md).

## How the catalog is organized

The catalog is organized the way the picker presents it: **grouped by provider**.

- A provider group is the company or lab that builds the models.
- Inside a group, models are listed by the name the application shows.
- The picker shows one combined list. A holder picks a provider's model the same way in every group.

Grouping by provider is deliberate: holders already think in providers, choosing a lab's models for code, for reasoning, or for fast everyday work. The catalog follows that instead of inventing a DOTs taxonomy.

One group is functional rather than a provider: **Auto routing** (6 models). Its entries select a model from the catalog per request instead of answering as a single fixed model.

## Provider groups

Live counts served by the catalog at dots.pm: 448 models across 57 provider groups.

| Provider group | Models |
| --- | --- |
| OpenAI | 82 |
| Google | 60 |
| Qwen | 48 |
| Anthropic | 26 |
| DeepSeek | 25 |
| Z.AI | 24 |
| Mistral | 21 |
| Meta | 17 |
| MoonshotAI | 11 |
| xAI | 10 |
| NVIDIA | 10 |
| Amazon | 7 |
| MiniMax | 6 |
| Auto routing | 6 |
| Thinking Machines | 6 |
| AionLabs | 6 |
| Cohere | 5 |
| Perplexity | 5 |
| InclusionAI | 5 |
| Tencent | 5 |
| ScaleDown | 4 |
| Xiaomi | 4 |
| Sakana | 3 |
| ByteDance Seed | 3 |
| Liquid | 3 |
| Morph | 3 |
| TheDrummer | 3 |
| Baidu | 2 |
| Inference.net | 2 |
| Perceptron | 2 |
| Prime Intellect | 2 |
| Prism ML | 2 |
| Recursive | 2 |
| Reka | 2 |
| Relace | 2 |
| StepFun | 2 |
| Upstage | 2 |
| ByteDance | 1 |
| Cognitive Computations | 1 |
| Elorian | 1 |
| Fireworks | 1 |
| Gryphe | 1 |
| IBM Granite | 1 |
| Juice | 1 |
| KT | 1 |
| Microsoft | 1 |
| Motif | 1 |
| Nex AGI | 1 |
| Nous Research | 1 |
| Particle | 1 |
| RadixArk | 1 |
| Reflection | 1 |
| Ricursive | 1 |
| Sao10k | 1 |
| TNGTech | 1 |
| Typesafe | 1 |
| Writer | 1 |

Muse Spark and Muse Wonder are served under Meta.

## The full catalog, by application name

These are the 448 models the application picker carries at launch, listed by provider group under the names shown in the app. The machine-readable list, with model ids and context windows, is public at [dots.pm/v1/models](https://dots.pm/v1/models).

### Anthropic (26)

- Claude Fable 5.2
- Claude Fable 5.2 (batch)
- Claude Haiku 5.5
- Claude Haiku 5.5 (batch)
- Claude Sonnet 5.5
- Claude Sonnet 5.5 (batch)
- Claude Opus 5.5
- Claude Opus 5.5 (batch)
- Claude Fable 5.1
- Claude Fable 5.1 (batch)
- Claude Opus 5
- Claude Opus 5 (batch)
- Claude Sonnet 5
- Claude Fable Latest
- Claude Fable 5
- Claude Opus 4.8
- Claude Haiku Latest
- Claude Sonnet Latest
- Claude Opus Latest
- Claude Opus 4.7
- Claude Sonnet 4.6
- Claude Opus 4.6
- Claude Opus 4.5
- Claude Haiku 4.5
- Claude Sonnet 4.5
- Claude Opus 4.1

### OpenAI (82)

- GPT-6.3 Astra
- GPT-6.3 Astra (batch)
- GPT-6.2 Astra Pro
- GPT-6.2 Astra Pro (batch)
- GPT-6.2 Astra
- GPT-6.2 Astra (batch)
- GPT-6.2 Sol Pro
- GPT-6.2 Sol Pro (batch)
- GPT-6.2 Sol
- GPT-6.2 Sol (batch)
- GPT-6.1 Terra Pro
- GPT-6.1 Terra Pro (batch)
- GPT-6.1 Terra
- GPT-6.1 Terra (batch)
- GPT-6.1 Sol Pro
- GPT-6.1 Sol Pro (batch)
- GPT-6.1 Sol
- GPT-6.1 Sol (batch)
- GPT-6 Luna Pro
- GPT-6 Luna Pro (batch)
- GPT-6 Luna
- GPT-6 Luna (batch)
- GPT-6 Sol Pro
- GPT-6 Sol Pro (batch)
- GPT-6 Sol
- GPT-6 Sol (batch)
- GPT Astra Latest
- GPT Sol Latest
- GPT Terra Latest
- GPT Luna Latest
- GPT-6 Astra
- GPT-6 Astra (batch)
- GPT-6 Astra Pro
- GPT-6 Astra Pro (batch)
- GPT-5.6 Luna Pro
- GPT-5.6 Luna Pro (batch)
- GPT-5.6 Luna
- GPT-5.6 Luna (batch)
- GPT-5.6 Terra Pro
- GPT-5.6 Terra Pro (batch)
- GPT-5.6 Terra
- GPT-5.6 Terra (batch)
- GPT-5.6 Sol Pro
- GPT-5.6 Sol Pro (batch)
- GPT-5.6 Sol
- GPT-5.6 Sol (batch)
- GPT Chat Latest
- GPT Mini Latest
- GPT-5.5 Pro
- GPT-5.5
- GPT-5.4 Image 2
- GPT-5.4 Nano
- GPT-5.4 Mini
- GPT-5.4 Pro
- GPT-5.4
- GPT-5.3-Codex
- GPT Audio
- GPT Audio Mini
- GPT-5.2-Codex
- GPT-5.2 Pro
- GPT-5.2
- GPT-5.1-Codex-Max
- GPT-5.1
- GPT-5.1-Codex
- GPT-5.1-Codex-Mini
- gpt-oss-safeguard-20b
- GPT-5
- GPT-5 Mini
- GPT-5 Nano
- gpt-oss-120b
- gpt-oss-120b (batch)
- gpt-oss-20b
- gpt-oss-20b (batch)
- GPT-4.1
- GPT-4.1 Mini
- GPT-4.1 Nano
- GPT-4o (2024-11-20)
- GPT-4o (2024-08-06)
- GPT-4o-mini
- GPT-4o-mini (2024-07-18)
- GPT-4o
- GPT-4o (2024-05-13)

### Google (60)

- Gemini Helium Latest
- Gemini Helium
- Gemini Helium (batch)
- Lyria 4
- Nano Banana 3
- Gemini Carbon Latest
- Gemini Neon Latest
- Gemini 4 Neon
- Gemini 4 Neon (batch)
- Gemini 4 Hydrogen
- Gemini 4 Hydrogen (batch)
- Gemini 4 Carbon
- Gemini 4 Carbon (batch)
- Gemini Omni 1.2 Flash
- Gemini Omni 1.1 Flash
- Gemini 4 Argon
- Gemini 4 Argon (batch)
- Nano Banana 2.1
- Nano Banana 2.1 (batch)
- Gemini 3.8 Flash
- Gemini 3.8 Flash (batch)
- Gemini 3.7 Flash
- Gemini 3.7 Flash (batch)
- Gemini 3.6 Flash
- Gemini 3.6 Flash (batch)
- Gemini 3.5 Flash Lite
- Gemini 3.5 Flash Lite (batch)
- Nano Banana 2 Lite (Gemini 3.1 Flash Lite Image)
- Nano Banana 2 Lite (Gemini 3.1 Flash Lite Image) (batch)
- Nano Banana 2 (Gemini 3.1 Flash Image)
- Nano Banana Pro (Gemini 3 Pro Image)
- Gemini 3.5 Flash
- Gemini 3.5 Flash (batch)
- Gemini 3.1 Flash Lite
- Gemini 3.1 Flash Lite (batch)
- Gemini Pro Latest
- Gemini Flash Latest
- Gemma 4 26B A4B
- Gemma 4 26B A4B  (free)
- Gemma 4 26B A4B  (TEE)
- Gemma 4 31B
- Gemma 4 31B (free)
- Gemma 4 31B (TEE)
- Lyria 3 Pro Preview
- Lyria 3 Clip Preview
- Gemini 3.1 Flash Lite Preview
- Nano Banana 2 (Gemini 3.1 Flash Image Preview)
- Gemini 3.1 Pro Preview Custom Tools
- Gemini 3.1 Pro Preview
- Gemini 3.1 Pro Preview (batch)
- Gemini 3 Flash Preview
- Gemini 3 Flash Preview (batch)
- Nano Banana Pro (Gemini 3 Pro Image Preview)
- Nano Banana (Gemini 2.5 Flash Image)
- Gemini 2.5 Flash Lite
- Gemini 2.5 Pro Preview 06-05
- Gemma 3 4B
- Gemma 3 12B
- Gemma 3 27B
- Gemma 2 27B

### DeepSeek (25)

- DeepSeek V4.1 Flash 1214
- DeepSeek V4.1 Flash 1214 (batch)
- DeepSeek V4.1 Flash 1214 (TEE)
- DeepSeek V4.1 Flash 1017
- DeepSeek V4.1 Flash 1017 (batch)
- DeepSeek V4.1 Flash 1017 (TEE)
- DeepSeek Pro Latest
- DeepSeek Flash Latest
- DeepSeek Flash Latest (TEE)
- DeepSeek V4.1 Flash
- DeepSeek V4.1 Flash (batch)
- DeepSeek V4 Flash Vision Exp
- DeepSeek V4 Pro 0813
- DeepSeek V4 Flash Latest
- DeepSeek V4 Flash 0731
- DeepSeek V4 Flash 0731 (batch)
- DeepSeek V4 Pro 0423
- DeepSeek V4 Flash 0423
- DeepSeek V3.2
- DeepSeek V3.2 Exp
- DeepSeek V3.1 Terminus
- DeepSeek V3.1
- R1 0528
- DeepSeek V3 0324
- DeepSeek V3

### Meta (17)

- Muse Glimmer 1.5
- Muse Ember 1.1
- Muse Ember
- Muse Spark Open
- Muse Wonder
- Muse Spark 1.3
- Muse Glimmer 30B
- Muse Glimmer 30B (batch)
- Muse Spark 1.2
- Muse Spark 1.1
- Llama Guard 4 12B
- Llama 4 Maverick
- Llama 4 Scout
- Llama 3.3 70B Instruct
- Llama 3.2 3B Instruct
- Llama 3.1 70B Instruct
- Llama 3.1 8B Instruct

### xAI (10)

- SpaceXSI: Grok 4.7
- SpaceXSI: Grok 4.7 (batch)
- SpaceXSI: Grok 4.6
- SpaceXSI: Grok 4.6 (batch)
- SpaceXSI: Grok 4.5
- Grok Latest
- SpaceXSI: Grok 4.3
- SpaceXSI: Grok 4.3 (batch)
- SpaceXSI: Grok 4.20 Multi-Agent
- SpaceXSI: Grok 4.20

### Qwen (48)

- Qwen4 35B A3B
- Qwen4 35B A3B (batch)
- Qwen4 35B A3B (TEE)
- Qwen4 Max
- Qwen3.8 Max Prime
- Qwen3.8 Omni Flash
- Qwen3.8 Max (0902)
- Qwen3.8 Max (0902) (batch)
- Qwen3.8 Flash
- Qwen3.8 27B
- Qwen3.8 27B (batch)
- Qwen3.8 27B (TEE)
- Qwen3.8 2.4T A95B
- Qwen3.7 Flash
- Qwen3.7 Plus
- Qwen3.7 Plus (batch)
- Qwen3.7 Max
- Qwen3.5 Plus 2026-04-20
- Qwen3.6 Flash
- Qwen3.6 35B A3B
- Qwen3.6 27B
- Qwen3.6 27B (TEE)
- Qwen3.6 Plus
- Qwen3.5-9B
- Qwen3.5-35B-A3B
- Qwen3.5-27B
- Qwen3.5-27B (TEE)
- Qwen3.5-122B-A10B
- Qwen3.5-Flash
- Qwen3.5 Plus 2026-02-15
- Qwen3.5 397B A17B
- Qwen3 Coder Next
- Qwen3 VL 8B Instruct
- Qwen3 VL 30B A3B Instruct
- Qwen3 VL 235B A22B Instruct
- Qwen3 Coder Flash
- Qwen3 Next 80B A3B Instruct
- Qwen3 Coder 30B A3B Instruct
- Qwen3 30B A3B Instruct 2507
- Qwen3 Coder 480B A35B
- Qwen3 235B A22B Instruct 2507
- Qwen3 30B A3B
- Qwen3 14B
- Qwen3 32B
- Qwen2.5 VL 72B Instruct
- Qwen-Plus
- Qwen2.5 Coder 32B Instruct
- Qwen2.5 72B Instruct

### Mistral (21)

- Mistral 5 Flash
- Mistral 5 Nano
- Pixtral Large 2502
- Mistral Large 4
- Mistral Medium 3.5
- Mistral Medium 3.5 (batch)
- Mistral Small 4
- Mistral Small 4 (batch)
- Ministral 3 14B 2512
- Ministral 3 8B 2512
- Ministral 3 8B 2512 (batch)
- Ministral 3 3B 2512
- Mistral Large 3 2512
- Mistral Large 3 2512 (batch)
- Voxtral Small 24B 2507
- Codestral 2508
- Codestral 2508 (batch)
- Mistral Small 3.2 24B
- Mistral Small 3.1 24B
- Mistral Small 3
- Mistral Nemo

### MoonshotAI (11)

- Kimi Pro Latest
- Kimi K3.1 Pro
- Kimi K3.1 Pro (batch)
- Kimi K3
- Kimi K3 (batch)
- Kimi K3 (TEE)
- Kimi K2.7 Code
- Kimi Latest
- Kimi Latest (TEE)
- Kimi K2.6
- Kimi K2.5

### Z.AI (24)

- GLM 5.4
- GLM 5.3 FlashX Legal
- GLM 5.3 Prime
- GLM 5.3 FlashX
- GLM Flash Latest
- GLM Flash Latest (TEE)
- GLM 5.3 Flash
- GLM 5.3 Flash (batch)
- GLM 5.3 Flash (TEE)
- GLM Latest
- GLM Latest (free)
- GLM 5.3
- GLM 5.3 (batch)
- GLM 5.3 (free)
- GLM 5.2
- GLM 5.1
- GLM 5.1 (TEE)
- GLM 5V Turbo
- GLM 5
- GLM 4.7 Flash
- GLM 4.7
- GLM 4.6V
- GLM 4.6
- GLM 4.5 Air

### NVIDIA (10)

- Nemotron 3.5 Super VL
- Nemotron 3.5 Super VL (free)
- Nemotron 3.5 Lightning
- Nemotron 3.5 Lightning (free)
- Nemotron 3 Ultra
- Nemotron 3 Ultra (free)
- Nemotron 3 Nano Omni (free)
- Nemotron 3 Super
- Nemotron 3 Nano 30B A3B
- Switchyard

### MiniMax (6)

- MiniMax M4
- MiniMax M3.1 Flash
- MiniMax M3
- MiniMax M3 (batch)
- MiniMax M2.7
- MiniMax M2.5

### Cohere (5)

- Command A+
- Command A
- Command R7B (12-2024)
- Command R (08-2024)
- Command R+ (08-2024)

### Perplexity (5)

- Sonar Pro Search
- Sonar Reasoning Pro
- Sonar Pro
- Sonar Deep Research
- Sonar

### Amazon (7)

- Amazon Ergo
- Amazon Ergo (batch)
- Amazon Ergo (TEE)
- Nova 2 Lite
- Nova Lite 1.0
- Nova Micro 1.0
- Nova Pro 1.0

### Auto routing (6)

- Auto Router
- Auto Code
- Auto Router (Beta)
- Fusion
- Pareto Code Router
- Free Models Router

### Thinking Machines (6)

- Inkling 2 Mini
- Inkling 2 Mini (TEE)
- Inkling 2 Small
- Inkling Small
- Inkling Small (batch)
- Inkling

### AionLabs (6)

- Aion 3.5 Mini
- Aion 3.5
- Aion-3.0-Mini
- Aion-3.0
- Aion-2.0
- Aion-RP 1.0 (8B)

### Sakana (3)

- Fugu Ultra v2
- Fugu Max
- Fugu Ultra

### InclusionAI (5)

- LingSante 3.1 Air VL
- Ling 3.2 Air
- Ling 3.2 Flash
- Ling 3.1 Flash
- Ling 3.0 Flash

### Tencent (5)

- Hy4 flash
- Hy4
- Hy-MT2-1.8B
- Hy-MT2-30B-A3B
- Hy-MT2-7B

### Baidu (2)

- ERNIE-5.5-Flash-Preview
- ERNIE-Light-DT-1.0

### ByteDance (1)

- UI-TARS 7B

### ByteDance Seed (3)

- Seed 2.1 Turbo
- Seed-2.0-Lite
- Seed-2.0-Mini

### Cognitive Computations (1)

- Venice: Uncensored

### Elorian (1)

- Glimpse

### Fireworks (1)

- Ember-1

### Gryphe (1)

- MythoMax 13B

### IBM Granite (1)

- IBM: Granite 4.2 8B

### Inference.net (2)

- Schematron V2 Turbo
- Schematron V2 Small

### Juice (1)

- MagicPath: Juice 1

### KT (1)

- Mi:dm K 3.0 Pro

### Liquid (3)

- LiquidAI: LFM3-1.7B
- LiquidAI: LFM3-1.7B (free)
- LiquidAI: LFM2.5-24B-A2B

### Microsoft (1)

- Phi 4

### Morph (3)

- Morph V3 Large
- Morph V3 Large (batch)
- Morph V3 Fast

### Motif (1)

- Motif Technologies: Motif 3

### Nex AGI (1)

- Nex-IC

### Nous Research (1)

- Nous: Hermes 4 405B

### Particle (1)

- Particle AI: Particle-1

### Perceptron (2)

- Perceptron Mk1.5
- Perceptron Mk1

### Prime Intellect (2)

- INTELLECT-4
- INTELLECT-4 (free)

### Prism ML (2)

- PrismML: Ternary Bonsai 2 9B
- PrismML: Ternary Bonsai 2 27B

### RadixArk (1)

- DaisyRose 27B

### Recursive (2)

- Flint Latest (free)
- Flint 1.1 (free)

### Reflection (1)

- Beam 1.0 501B A23B

### Reka (2)

- Reka Edge
- Reka Flash 3

### Relace (2)

- Relace Search
- Relace Apply 3

### Ricursive (1)

- Ripple 65B Preview

### Sao10k (1)

- Llama 3 8B Lunaris

### ScaleDown (4)

- Toolcall Fast (free)
- Toolcall (free)
- Summarize
- Extract

### StepFun (2)

- Step 5
- Step 3.7 Flash

### TNGTech (1)

- TNG: DeepSeek R1T2 Chimera

### TheDrummer (3)

- Cydonia 24B V4.1
- Skyfall 36B V2
- UnslopNemo 12B

### Typesafe (1)

- Jev Router

### Upstage (2)

- Solar Mini 4.5
- Solar Pro 4

### Writer (1)

- Palmyra X5

### Xiaomi (4)

- MiMo-V2.6-Flash-MOPD
- MiMo-V2.6-Pro-UltraSpeed
- MiMo-V2.6-Flash
- MiMo-V2.6-Pro

## How models are added

A model enters the catalog when all of the following hold:

1. **It serves.** The model answers through the DOTs gateway with streaming responses, end to end, in the real chat.
2. **Its identity is verified.** Provider and model name are confirmed against the provider's own listing. The picker never shows a name the provider does not use.
3. **It is recorded here.** The catalog entry in this repository is updated in the same change that ships the model to the picker. If it is not written here, it is not announced.
4. **It opens to everyone at once.** A new model becomes available to every holder on the same terms on the day it lands. There are no early-access groups.

A model leaves the catalog when the provider retires it, or when it stops passing serving checks. Retired models are removed from the picker rather than left in place to fail, and the removal is recorded here.

## What the catalog will never contain

- A model listed under a name its provider does not use.
- A model marked premium, locked, or tier-only. Those tiers do not exist at DOTs.
- A price shown to users. Holders do not pay per use, so the picker has nothing to price.
- A quietly substituted model. The name in the picker is the model that answers.

## Links

- Site: [dots.pm](https://dots.pm)
- Live catalog: [dots.pm/v1/models](https://dots.pm/v1/models)
- X: [@dots_labs](https://x.com/dots_labs)
- Application: [github.com/dots-ai-labs/dots-app](https://github.com/dots-ai-labs/dots-app)
- Organization: [github.com/dots-ai-labs](https://github.com/dots-ai-labs)
