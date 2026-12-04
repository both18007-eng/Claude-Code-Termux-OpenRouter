# Claude Code + OpenRouter Troubleshooting

This guide covers common problems when experimenting with Claude Code and OpenRouter on Android using Termux.

## 1. Claude command not found

**Error:** `claude: command not found`

Possible solutions:

- Check whether Claude Code installed successfully.
- Check the npm global installation directory.
- Ensure the npm global binary directory is in your PATH.
- Restart Termux and try again.

Check:

    npm list -g --depth=0
    which claude
    echo "$PATH"

## 2. npm installation fails

Possible causes:

- Outdated Node.js or npm.
- Network connectivity problems.
- Android or Termux compatibility limitations.
- Missing package dependencies.

Try:

    pkg update && pkg upgrade -y
    pkg install nodejs-lts -y
    npm --version
    node --version

Then consult the official Claude Code installation documentation.

## 3. Authentication error

**Possible causes:**

- Incorrect API key.
- Revoked API key.
- Missing environment variables.
- Previous authentication session still active.

Check the environment variable names:

    echo "$ANTHROPIC_BASE_URL"
    test -n "$OPENROUTER_API_KEY" && echo "API key is set" || echo "API key is missing"

Do not print or share the actual API key.

Expected base URL:

    https://openrouter.ai/api

## 4. HTTP 401 Unauthorized

Possible causes:

- Invalid API key.
- Incorrect authentication configuration.
- API key revoked or disabled.

Generate a new key if necessary and update your local environment securely.

## 5. HTTP 402 or insufficient credits

Check your OpenRouter account balance, provider limits, and model pricing.

Free models may have separate usage limits.

https://openrouter.ai/activity

## 6. HTTP 429 Too Many Requests

This usually indicates a rate limit.

Possible solutions:

- Wait before retrying.
- Check the model's rate limits.
- Try another currently available model.
- Review your OpenRouter account limits.

## 7. Model not found

Check the exact model ID in the OpenRouter model directory.

https://openrouter.ai/models

Model IDs and availability can change.

## 8. Tool calling does not work

Not every model supports the capabilities Claude Code expects.

Try a model with documented tool-calling support. Even then, compatibility is not guaranteed.

## 9. Connection or network errors

Check your internet connection and try again.

You can test basic connectivity with:

    curl -I https://openrouter.ai

Also check whether OpenRouter is experiencing an outage.

## 10. Android compatibility problems

Claude Code does not officially support Android or Termux.

Some failures may be caused by unsupported platform features rather than incorrect commands.

Check official documentation and community-supported Android installation methods before changing system files.

## 11. Still having problems?

Collect the following information before asking for help:

- Android version.
- Termux installation source.
- Node.js version.
- Claude Code version.
- Exact error message.
- Selected OpenRouter model ID.

Never include API keys, passwords, or other private credentials in bug reports.

## Official Resources

- Claude Code: https://code.claude.com/docs
- OpenRouter: https://openrouter.ai/docs
- OpenRouter Activity: https://openrouter.ai/activity
- Termux: https://github.com/termux/termux-app
