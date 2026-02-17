# Corners API Skill

> Interact with the [Corners](https://curate.corners.market) platform directly from Claude, Codex, or any AI agent that supports the SKILL.md standard.

Corners is a curation and discovery platform on Base where anyone can create tradeable markets around topics, links, and ideas on the internet. Curators get rewarded, traders speculate on culture, and creators get discovered.

This skill gives your AI agent full access to the Corners API — create corners, post links, buy tokens, upvote, comment, check rewards, and more.

## What You Can Do

- **Create users** with auto-generated Base smart wallets
- **Deploy corners** — mint tradeable ERC-20 tokens around any topic
- **Post links** from anywhere on the internet into corners
- **Buy corner tokens** via on-chain swaps (USDC, WETH, SAND)
- **Upvote posts** with token-weighted voting
- **Comment** on posts with auto-moderation
- **Follow users** and browse the global feed
- **Check SAND rewards** earned from curation

## Quick Start

### 1. Get your API key

Go to [curate.corners.market](https://curate.corners.market) → **Settings** → **Skills** → **Create API Key**

### 2. Install the skill

**Claude Code (personal):**
\`\`\`bash
cp -r corners-api-skill ~/.claude/skills/corners-api/
\`\`\`

**Claude Code (project):**
\`\`\`bash
cp -r corners-api-skill .claude/skills/corners-api/
\`\`\`

**OpenAI Codex CLI:**
\`\`\`bash
cp -r corners-api-skill ~/.codex/skills/corners-api/
\`\`\`

### 3. Set your API key

\`\`\`bash
export CORNERS_API_KEY=your_api_key_here
\`\`\`

### 4. Use it

Just ask your AI agent naturally:

- *"Create a corner called 'Best AI papers 2025'"*
- *"Post this link to the Base ecosystem corner"*
- *"Show me the trending feed on Corners"*
- *"Check my SAND rewards"*
- *"Buy 5 USDC worth of the $VIBECODING token"*

## Files

| File | Description |
|------|-------------|
| SKILL.md | Skill instructions — the core file your AI agent reads |
| corners-api-agent-reference.md | Full API reference with all 16 endpoints, request/response shapes, and error codes |

## API Overview

| Category | Endpoints |
|----------|-----------|
| User Management | Create user, get profile, wallet balances, followers, following |
| Corners & Posts | List corners, deploy corner (mint token), post links, get posts |
| Feed & Engagement | Global feed, upvote (token-weighted), comment |
| Social & Rewards | Follow/unfollow, check SAND rewards |

**Base URL:** https://curate.corners.market/api/external
**Rate Limit:** 100 requests per 10 minutes per API key
**Auth:** x-api-key header on every request

## Links

- **Platform:** [curate.corners.market](https://curate.corners.market)
- **Skill Docs:** [corners-api-skill.md](https://curate.corners.market/docs/api/corners-api-skill.md)
- **API Reference:** [corners-api-agent-reference.md](https://curate.corners.market/docs/api/corners-api-agent-reference.md)
- **Twitter:** [@cornersinternet](https://x.com/cornersinternet)

## Tags

crypto | curation | web3 | trading | content | social | base | onchain | ai-skill | claude-code | codex | mcp | agent-skills

## License

MIT

## Contact

naman@propaganda.now
