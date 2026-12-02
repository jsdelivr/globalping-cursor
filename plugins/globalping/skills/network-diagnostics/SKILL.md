---
name: network-diagnostics
description: Troubleshoot network connectivity issues using Globalping's ping, traceroute, and MTR tools from multiple worldwide locations.
---

# Network diagnostics

General-purpose network troubleshooting using Globalping. Use this skill when a user reports connectivity problems, slow responses, or wants to understand the network path to a target.

## When to use

- "Why is my site slow from Europe?"
- "I can't reach my server from certain locations"
- "Debug the network path to my API endpoint"
- Any general connectivity or performance investigation

## Workflow

1. **Clarify the target and scope.** Ask the user for:
   - The target hostname, IP, or URL
   - Regions of concern (or default to a diverse global set: NA, EU, AS)
   - Specific symptoms (slow, unreachable, intermittent)

2. **Start with ping** from 3-5 locations in the relevant regions. This establishes baseline latency and detects packet loss.
   - Use the `ping` tool with the target and locations.
   - Present results in a table: location, min/avg/max latency, packet loss.

3. **Run traceroute** from locations showing issues (high latency, packet loss, or unreachable). This reveals where in the path problems occur.
   - Treat a location as unreachable only if its failure counts against the target per the measurement-interpretation rule.
   - Use the `traceroute` tool from the problem locations.
   - Identify the hop where latency spikes or loss begins.

4. **Use MTR for deeper analysis** if traceroute shows ambiguous results. MTR combines ping and traceroute over multiple rounds for statistical reliability.
   - Use the `mtr` tool from 1-2 key locations.
   - Focus on the loss% and average latency columns.

5. **Summarize findings.** Present a diagnosis:
   - Where the problem is (last-mile, transit, origin server, specific region)
   - Whether it's latency, packet loss, or unreachability
   - Likely cause (congestion, routing issue, server-side, geo-blocking)

6. **Suggest next steps** based on findings:
   - If DNS-related: suggest the dns-audit skill
   - If region-specific blocking: suggest the reachability-check skill
   - If latency varies by region: suggest the latency-comparison skill
   - If origin server issue: suggest checking server logs and configuration
