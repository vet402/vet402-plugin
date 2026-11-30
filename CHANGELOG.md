# Changelog

## 1.1.0

- Renamed the skill `check-before-paying-x402` to `check-x402-before-paying`. It now says what to do without the MCP server (GET /api/v1/check, no key).
- Added `gemini-extension.json` for Gemini CLI.
- Added Anthropic directory listing fields to `.claude-plugin/plugin.json`.
- The repository moved to github.com/vet402/vet402-plugin. The marketplace is added with `vet402/vet402-plugin`.

## 1.0.0

- Added the `vet402` MCP server pointing at `https://vet402.com/mcp`.
- Added the skills `check-before-paying-x402` and `fix-my-x402-endpoint`.
- No auth. The server is read-only.
