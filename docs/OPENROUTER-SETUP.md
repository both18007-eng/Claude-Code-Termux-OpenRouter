# Configure OpenRouter with Claude Code

OpenRouter provides access to AI models through a unified API.

## 1. Create an account

1. Visit https://openrouter.ai/
2. Sign up or log in.
3. Visit https://openrouter.ai/settings/keys
4. Create an API key.
5. Store it securely.

## 2. Configure Claude Code

Set these environment variables in Termux:

    export OPENROUTER_API_KEY="YOUR_OPENROUTER_API_KEY"
    export ANTHROPIC_BASE_URL="https://openrouter.ai/api"
    export ANTHROPIC_AUTH_TOKEN="$OPENROUTER_API_KEY"
    export ANTHROPIC_API_KEY=""

Replace YOUR_OPENROUTER_API_KEY with your actual key when configuring your own setup.

## 3. Start Claude Code

    cd ~/claude-test
    claude

Inside Claude Code, use /status to inspect the connection.

## 4. Security

- Never publish your API key.
- Never commit secrets to GitHub.
- Do not share screenshots containing credentials.

## 5. Model compatibility

Not all OpenRouter models are guaranteed to work with Claude Code. Tool calling and other features may vary.

## Official links

- https://openrouter.ai/
- https://openrouter.ai/docs
- https://openrouter.ai/docs/guides/coding-agents/claude-code-integration
- https://code.claude.com/docs
