# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in Meetful (`https://meetful.com/mcp`) or this repository's plugin/skill manifests, please report it responsibly instead of opening a public issue:

- **Email:** [hello@meetful.com](mailto:hello@meetful.com) (subject line: `[SECURITY] meetful-mcp`)
- **GitHub Security Advisories:** Use the private vulnerability reporting flow in this repository's Security tab (`https://github.com/FlicLabs/meetful-mcp/security/advisories`).

Please include reproduction steps, affected endpoint or file path, and potential impact. We acknowledge reports within 48 hours and coordinate disclosure once a fix is verified.

## Security Architecture

- **Declarative remote MCP manifests:** This repository publishes declarative manifests (`server.json`, `.mcp.json`, `mcp.json`, plugin manifests, and Markdown Agent Skills) pointing to `https://meetful.com/mcp`.
- **Scoped Bearer credentials:** Optional for public booking availability and anonymous room tools; connect a Meetful account token at https://meetful.com/connect (or use the read/draft-only https://meetful.com/mcp/core profile) for personal recordings, transcripts, and calendar tasks.
- **Privacy Policy:** [https://meetful.com/privacy](https://meetful.com/privacy)
