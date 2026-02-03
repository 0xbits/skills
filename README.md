# Bits Skills

A collection of AI agent skills for web3, social, and API integrations.

Compatible with Claude Code, OpenClaw, Codex, Cursor, GitHub Copilot, and other AgentSkills-compatible agents.

## Installation

### OpenClaw / ClawHub
```bash
clawhub install bits-skills/etherscan
clawhub install bits-skills/x-api
```

### Manual
Copy the skill folder to your agent's skills directory:
- Claude Code: `~/.claude/skills/`
- OpenClaw: `~/.openclaw/skills/`
- Codex: `~/.codex/skills/`
- GitHub Copilot: `~/.copilot/skills/`

## Skills

| Skill | Description | API Key Required |
|-------|-------------|------------------|
| [etherscan](./etherscan) | Query contract ABIs and source code across 60+ EVM chains | `ETHERSCAN_API_KEY` |
| [x-api](./x-api) | Fetch tweets, user profiles, timelines, and search X/Twitter | `X_BEARER_TOKEN` |

## API Keys

Each skill requires its own API key set as an environment variable.

### Etherscan
1. Go to https://etherscan.io/myapikey
2. Create a free API key
3. Set `ETHERSCAN_API_KEY` in your environment

### X/Twitter
1. Go to https://developer.x.com/en/portal/dashboard
2. Create an app and get Bearer Token
3. Set `X_BEARER_TOKEN` in your environment

## Contributing

PRs welcome! Each skill should:
- Follow [AgentSkills spec](https://agentskills.io/specification)
- Include clear API key documentation
- Support relevant pagination where applicable

## License

MIT
