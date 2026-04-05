# MarketIntelLabs Agent Skills

Open-source agent skills for [Hermes](https://hermes.sh) / [Paperclip](https://paperclip.sh) agent platforms.

## Skills

| Skill | Description | Install |
|-------|-------------|---------|
| [AI Image Generation (DeepInfra)](./ai-image-generation-deepinfra/) | Generate images via DeepInfra FLUX-2 models | `npx skills add MarketIntelLabs/agent-skills/ai-image-generation-deepinfra` |
| [AI Video Generation (DeepInfra)](./ai-video-generation-deepinfra/) | Generate short-form video via DeepInfra | `npx skills add MarketIntelLabs/agent-skills/ai-video-generation-deepinfra` |

## Requirements

Both skills use the [DeepInfra](https://deepinfra.com) inference API. You need a DeepInfra API key set as `DEEPINFRA_API_KEY` in your agent's environment. The same key works for LLM inference, image generation, and video generation — no additional subscriptions required.

## Usage

Install a skill into your Hermes agent:

```bash
npx skills add MarketIntelLabs/agent-skills/ai-image-generation-deepinfra
npx skills add MarketIntelLabs/agent-skills/ai-video-generation-deepinfra
```

Or browse all available skills at [skills.sh](https://skills.sh).

## License

MIT
