# Install Claude Code on Android Using Termux

This guide explains an experimental community setup for running Claude Code in Termux.

> **Compatibility warning:** Anthropic does not officially support Android or Termux. The steps below may not work on every device or Termux version. This is not an officially supported installation method.

## 1. Install Termux

Install Termux from a trusted source:

- [Termux on GitHub](https://github.com/termux/termux-app)
- [Termux installation documentation](https://github.com/termux/termux-app#installation)

Avoid mixing Termux installations from different sources.

## 2. Update Termux

Open Termux and run:

```bash
pkg update && pkg upgrade -y
cat > .gitignore <<'EOF'
.env
.env.*
!.env.example
*.key
secrets/
configs/private/
