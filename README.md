# Skills

Portable AI agent skills for web3 and social APIs.

Compatible with [Claude Code](https://docs.anthropic.com/claude/docs/claude-code), [OpenClaw](https://openclaw.dev), Codex, Cursor, GitHub Copilot, and other [AgentSkills](https://agentskills.io)-compatible agents.

## Skills

| Skill | Description | Env Var |
|-------|-------------|---------|
| [etherscan](./etherscan) | Contract ABIs & source code across 60+ EVM chains | `ETHERSCAN_API_KEY` |
| [x-api](./x-api) | Tweets, profiles, timelines, search on X/Twitter | `X_BEARER_TOKEN` |

## Installation

### Manual

Copy the skill folder to your agent's skills directory:

```bash
# Claude Code
cp -r etherscan ~/.claude/skills/

# OpenClaw
cp -r etherscan ~/.openclaw/skills/
```

### Via Git

```bash
git clone https://github.com/0xbits/skills.git
# Then copy or symlink desired skills
```

## API Keys

### Etherscan

1. Go to https://etherscan.io/myapikey
2. Create a free API key
3. `export ETHERSCAN_API_KEY=your_key`

### X/Twitter

1. Go to https://developer.x.com/en/portal/dashboard
2. Create an app → get Bearer Token
3. `export X_BEARER_TOKEN=your_token`

## Contributing

PRs welcome. Each skill should:

- Follow [AgentSkills spec](https://agentskills.io/specification)
- Have clear API key documentation
- Include working examples

## License

MIT
