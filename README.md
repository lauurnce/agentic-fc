# Agentic FC

AI agent teams for 5v5 agentic football, built with the
[Strands Agents SDK](https://github.com/strands-agents/sdk-python) and deployed on
[Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/).

Each team consists of five AI agents, one per player position (GK, DEF, MID, FWD1,
FWD2). Every agent receives the live game state each tick and decides its player's
next action — move, pass, shoot, tackle, or hold — using an LLM on Amazon Bedrock.

## Teams

| Team | Style | Highlights |
|------|-------|------------|
| [`ai-team-strands-balanced`](ai-team-strands-balanced/) | Balanced | Baseline team — sensible positioning and decision-making for all positions |
| [`ai-team-strands-extremely-aggressive`](ai-team-strands-extremely-aggressive/) | All-out attack | Pushes players forward, shoots early and often |
| [`ai-team-strands-extremely-defensive`](ai-team-strands-extremely-defensive/) | Park the bus | Prioritizes marking, clearances, and low-risk passing |
| [`ai-team-strands-gateway`](ai-team-strands-gateway/) | Tool-assisted | Agents call MCP tactical tools (pass options, shot evaluation, open space, marking assignments) via AgentCore Gateway |
| [`ai-team-strands-memory`](ai-team-strands-memory/) | Learning | Uses AgentCore Memory to recall past plays and adapt tactics across matches |

## Repository Layout

```
.
├── lib/                                   # Shared library used by all teams
│   ├── agent_base.py                      #   Agent factory and common config
│   ├── state.py                           #   Game state models
│   ├── parsing.py                         #   LLM response parsing
│   ├── fallback.py                        #   Heuristic fallback when LLM fails
│   └── test_helpers.py                    #   Local test utilities
├── ai-team-strands-balanced/
├── ai-team-strands-extremely-aggressive/
├── ai-team-strands-extremely-defensive/
├── ai-team-strands-gateway/
└── ai-team-strands-memory/
```

Each team folder contains one directory per agent (`ai-gk`, `ai-def`, `ai-mid`,
`ai-fwd1`, `ai-fwd2`) with its source, requirements, AgentCore config template,
and a local test script, plus a `deploy-all.sh` that deploys the whole team.

## Prerequisites

- Python 3.10+
- AWS CLI with valid credentials
- [AgentCore CLI](https://docs.aws.amazon.com/bedrock-agentcore/) (`agentcore`)
- Amazon Bedrock model access in your region (Nova / Claude models depending on team)

## Quick Start

Deploy a team to AgentCore:

```bash
cd ai-team-strands-balanced
AWS_DEFAULT_REGION=us-east-1 ./deploy-all.sh
```

Deploy a single agent:

```bash
AWS_DEFAULT_REGION=us-east-1 ./deploy-all.sh ai-gk
```

Test an agent locally before deploying:

```bash
cd ai-team-strands-balanced/ai-gk
python test_local.py
```

See each team's README for team-specific setup (the gateway team also provisions
Lambda tools and an MCP gateway; the memory team provisions AgentCore Memory).

## License

[MIT No Attribution (MIT-0)](LICENSE).
