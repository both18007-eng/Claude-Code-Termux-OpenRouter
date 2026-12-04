# OpenRouter Free Models Guide

OpenRouter provides access to multiple AI models, including models available on free tiers.

Free model availability, limits, and supported features can change over time.

## 1. Find free models

Visit the official model directory:

https://openrouter.ai/models?max_price=0

You can use the free-price filter to discover currently available free models.

## 2. How to choose a model

Before selecting a model, check:

- Whether the model is marked as free.
- Context window size.
- Supported input types.
- Tool calling support.
- Rate limits.
- Provider availability.
- Compatibility with Claude Code.

## 3. Free model limitations

Free models may have:

- Daily or monthly usage limits.
- Request rate limits.
- Slower response times during busy periods.
- Limited context windows.
- Temporary provider outages.
- Different tool-calling capabilities.

Free access does not mean unlimited access.

## 4. Using a model with Claude Code

1. Open the OpenRouter model directory.
2. Select a model.
3. Copy its exact model ID.
4. Check the latest Claude Code integration instructions.
5. Configure the model using the supported method for your Claude Code version.
6. Test a simple request before using it for a larger coding task.

Do not assume every free model supports Claude Code.

## 5. Important compatibility warning

Claude Code is designed around Anthropic models and APIs.

Third-party models may not fully support:
- Tool calling.
- Structured responses.
- Long coding sessions.
- Agent workflows.
- Claude-specific features.

A model appearing on OpenRouter does not guarantee that it will work correctly with Claude Code.

## 6. Monitor usage

Check your OpenRouter account activity and limits:

https://openrouter.ai/activity

Check current pricing and model information before using a model.

## Official resources

- Free models: https://openrouter.ai/models?max_price=0
- Model directory: https://openrouter.ai/models
- OpenRouter documentation: https://openrouter.ai/docs
- Claude Code integration: https://openrouter.ai/docs/guides/coding-agents/claude-code-integration
