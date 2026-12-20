![DOTs AI Labs](assets/hero-banner.png)

# DOTs AI Labs: dots-models

The model catalog of DOTs AI Labs, kept as a lab document.

The DOTs chat at [dots.pm](https://dots.pm) serves 448 models at launch. This repository is the public record of that catalog: how it is organized, which provider groups it spans, which models are named individually in the application catalog, and the rules under which models are added and removed.

## Equal access

Every model in the catalog is available to every holder, on the same terms.

There are no holder tiers in the catalog, no models locked behind a larger balance, and no per-model pricing for users. Inference is free for holders of at least 1 $DOTs. The only pacing is the shared per-wallet rate limit described in [dots-app/docs/access.md](https://github.com/dots-ai-labs/dots-app/blob/main/docs/access.md).

## How the catalog is organized

The catalog is organized the way the picker presents it: **grouped by provider**.

- A provider group is the lab or company that builds the models.
- Inside a group, models are listed by name.
- The picker shows one combined list. A holder picks a provider's model the same way in every group.

Grouping by provider is deliberate: holders already think in providers, choosing a lab's models for code, for reasoning, or for fast everyday work. The catalog follows that instead of inventing a DOTs taxonomy.

## Provider groups

Group sizes below are the sizes recorded for the launch catalog groups. A long tail of smaller providers sits under the named groups.

| Provider | Models in group |
| --- | --- |
| OpenAI | 97 |
| Google | 55 |
| Qwen | 46, plus 2 further catalog entries |
| Anthropic | 38 |
| DeepSeek | 26 |
| Z.AI | 22 |
| Mistral | 21 |
| Meta | 17 |
| MoonshotAI | 11 |
| xAI | 9, plus 1 further catalog entry |
| MiniMax | 6 |
| AionLabs | 6 |
| Thinking Machines | 6 |
| Cohere | 5 |
| InclusionAI | 5 |
| NVIDIA | 5 |
| Perplexity | 5 |
| Tencent | 5 |
| Amazon | 3, plus 4 further catalog entries |
| Sakana | 4 |
| Xiaomi | 4 |
| ByteDance | 1, plus 3 further catalog entries |
| Baidu | 2 |
| Long tail | About 25 further providers with 1 to 3 models each |

Two cataloging notes:

- Muse Spark and Muse Wonder appear under Meta in the DOTs application catalog. An earlier catalog record grouped them elsewhere; the application catalog is the source of truth for the picker.
- Group counts describe the catalog record the launch picker was built from. The served catalog at launch is 448 models; entries that fail serving checks are held back rather than shown and left to fail. See the addition rules below.

## Models named in the launch application catalog

These are the models named individually in the application catalog at launch, listed by provider group. The served picker carries the full 448 model catalog in the same provider groups.

### Anthropic

- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5
- Claude Fable 5.1
- Claude Opus 4.1

### OpenAI

- GPT-6.1 Sol
- GPT-6 Luna
- GPT-6 Astra
- GPT-5.5 Pro
- GPT-5.4 Pro
- GPT-5.2 Pro
- GPT-5.4
- GPT-5 Nano
- gpt-oss-120b
- gpt-oss-20b

### Google

- Gemini 3.8 Flash
- Gemini 2.5 Flash Lite
- Gemma 4 26B A4B
- Gemini 4 Argon

### xAI

- Grok 4.7

### DeepSeek

- DeepSeek V4.1 Flash
- DeepSeek V4 Pro

### MoonshotAI

- Kimi K3.1 Pro

### Z.AI

- GLM 5.3 Flash
- GLM 5.4

### Qwen

- Qwen4 35B A3B
- Qwen3.7 Max

### Meta

- Llama 4 Scout
- Muse Spark
- Muse Wonder

### Mistral

- Mistral Nemo

### InclusionAI

- Ling 3.0 Flash

### NVIDIA

- Nemotron 3.5 Lightning

### Thinking Machines

- Inkling 2 Mini

### Sakana

- Sakana Fugu Ultra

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
- X: [@dots_labs](https://x.com/dots_labs)
- Application: [github.com/dots-ai-labs/dots-app](https://github.com/dots-ai-labs/dots-app)
- Organization: [github.com/dots-ai-labs](https://github.com/dots-ai-labs)
