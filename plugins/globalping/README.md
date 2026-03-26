# Globalping plugin for Cursor

Run network measurements from thousands of locations worldwide, directly from Cursor's AI assistant.

## What's included

### MCP server

The plugin connects to the [Globalping MCP server](https://github.com/jsdelivr/globalping-mcp-server), giving Cursor's AI access to these tools:

| Tool | Description |
|------|-------------|
| `ping` | ICMP ping to a target from one or more locations |
| `traceroute` | Trace the network path to a target |
| `dns` | DNS lookup with optional resolver selection |
| `mtr` | Combined ping + traceroute for detailed path analysis |
| `http` | HTTP request with status, headers, and timing breakdown |
| `locations` | List available probe locations worldwide |
| `limits` | Check your current rate limits and quota |
| `getMeasurement` | Retrieve results of a previous measurement |
| `compareLocations` | Guidance on comparative measurements |
| `help` | Documentation on all available tools |

### Skills

- **network-diagnostics** — Troubleshoot connectivity with ping, traceroute, and MTR from multiple locations
- **latency-comparison** — Compare response times across regions, continents, or providers
- **dns-audit** — Audit DNS resolution and propagation across locations and resolvers
- **reachability-check** — Verify if a target is accessible from specific regions or networks

### Rules

- **globalping-context** (always active) — Gives the AI baseline knowledge of Globalping tools, location syntax, and authentication
- **measurement-interpretation** — Guides the AI on analyzing measurement results meaningfully
- **authentication** — Detailed instructions for helping users set up authentication

## Authentication

Authentication is required to use Globalping tools.

### OAuth (recommended)

The Globalping MCP server supports OAuth natively. On first use of any Globalping tool, Cursor automatically opens a browser window where you log in to your Globalping account. This is a one-time setup — Cursor stores the token for future sessions.

### API token

If you prefer manual token management or OAuth isn't available in your environment:

1. Go to [dash.globalping.io](https://dash.globalping.io)
2. Sign in and navigate to **Tokens**
3. Generate a new API token
4. Set the environment variable:
   ```bash
   export GLOBALPING_API_TOKEN="gp_your_token_here"
   ```
5. Restart Cursor

### Verifying authentication

Ask the AI to run the `limits` tool — a successful response confirms you're authenticated and shows your current quota.

## Usage examples

Once authenticated, use natural language in any Cursor AI feature:

- "Ping google.com from 3 locations in Europe"
- "Run a traceroute to github.com from Japan and compare with the US"
- "Check if my DNS changes for example.com have propagated globally"
- "Is jsdelivr.com reachable from China? Test with both ping and HTTP"
- "Compare latency to my API from AWS regions in US, EU, and Asia"

## Location syntax

Locations support flexible "magic" syntax:

- **Continents:** EU, NA, AS, AF, OC, SA
- **Countries:** US, DE, JP, BR
- **Cities:** London, Tokyo, New York
- **Networks:** Cloudflare, Google, AWS, Hetzner
- **ASNs:** AS13335, AS15169
- **Cloud regions:** aws-us-east-1, gcp-us-central1
- **Combined:** London+UK, Cloudflare+US, aws-eu-west-1+IE

## Links

- [Globalping](https://globalping.io) — Platform overview
- [Globalping Dashboard](https://dash.globalping.io) — Account management and API tokens
- [Globalping MCP Server](https://github.com/jsdelivr/globalping-mcp-server) — MCP server source code
- [Globalping API](https://www.jsdelivr.com/docs/api.globalping.io) — REST API documentation
