# Claude Code + OpenRouter Command Reference

A collection of useful commands for setting up and managing Claude Code in Termux.

## 1. Update Termux

    pkg update && pkg upgrade -y

## 2. Install Required Packages

    pkg install nodejs-lts git curl wget nano -y

## 3. Check Installed Versions

    node --version
    npm --version
    git --version

## 4. Install Claude Code

    npm install -g @anthropic-ai/claude-code

## 5. Check Claude Code Version

    claude --version

## 6. Configure OpenRouter

Replace the placeholder with your own private API key:

    export OPENROUTER_API_KEY="YOUR_OPENROUTER_API_KEY"
    export ANTHROPIC_BASE_URL="https://openrouter.ai/api"
    export ANTHROPIC_AUTH_TOKEN="$OPENROUTER_API_KEY"
    export ANTHROPIC_API_KEY=""

## 7. Start Claude Code

    claude

## 8. Start Claude Code in a Project

    mkdir -p ~/my-project
    cd ~/my-project
    claude

## 9. Useful Claude Code Commands

Run these inside Claude Code:

    /help
    /status
    /clear
    /compact
    /cost
    /model
    /logout

Availability depends on the installed version.

## 10. Check OpenRouter Configuration

Check the API base URL:

    echo "$ANTHROPIC_BASE_URL"

Check whether the API key exists without displaying it:

    test -n "$OPENROUTER_API_KEY" && echo "API key is set" || echo "API key is missing"

## 11. Test OpenRouter Connectivity

    curl -I https://openrouter.ai

This checks basic website connectivity, not API authentication.

## 12. Git Commands

Initialize a repository:

    git init

Check repository status:

    git status

Stage all changes:

    git add .

Commit changes:

    git commit -m "Add project documentation"

Rename the branch:

    git branch -M main

Add a remote repository:

    git remote add origin YOUR_REPOSITORY_URL

Push to GitHub:

    git push -u origin main

## 13. Important Security Notes

- Never commit API keys.
- Never share private credentials.
- Do not upload your shell profile containing secrets.
- Review commands before executing them.
- Keep backups of important projects.

## Useful Links

- Termux: https://github.com/termux/termux-app
- Claude Code: https://code.claude.com/docs
- OpenRouter: https://openrouter.ai/
- OpenRouter Models: https://openrouter.ai/models
