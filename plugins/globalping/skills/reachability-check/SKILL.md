---
name: reachability-check
description: Verify if a target host or URL is reachable from specific regions or networks using Globalping's ping and HTTP tools. Diagnose blocking, filtering, or routing issues.
---

# Reachability check

Test whether a target is accessible from specific regions, countries, or networks. Use this skill when a user suspects geo-blocking, network filtering, or regional outages.

## When to use

- "Is my site reachable from China?"
- "Can users in Russia access my service?"
- "Check if my API is accessible from corporate networks"
- Any investigation into regional or network-specific accessibility

## Workflow

1. **Clarify the check.** Ask the user for:
   - The target hostname, IP, or URL
   - Regions or networks of concern
   - The protocol that matters: ICMP (ping), HTTP, or both
   - Expected behavior (should it be reachable or blocked?)

2. **Run ping tests** from the target regions using the `ping` tool.
   - Use 2-3 probes per region for reliability.
   - This tests basic network-level reachability (ICMP).

3. **Run HTTP tests** from the same regions using the `http` tool.
   - HTTP may succeed where ping fails (ICMP blocked) or vice versa.
   - Check status codes, response times, and any redirect chains.

4. **Compare results across regions.** Build a reachability matrix:

   | Location | Ping | HTTP Status | HTTP Time | Notes |
   |----------|------|-------------|-----------|-------|
   | ...      | ...  | ...         | ...       | ...   |

5. **Diagnose the pattern:**
   - Apply the probe failure guidance in each region and protocol. Keep target and plain `failed` results as evidence. List exclusions in Notes and mark Ping or HTTP unknown without usable results.
   - Compare ping and HTTP only where both have usable results.
   - **Reachable:** Limit the verdict to regions and protocols with usable results.
   - **Unreachable from specific country:** Likely geo-blocking (firewall, government filtering, or CDN geo-restriction).
   - **Ping fails but HTTP works:** ICMP is blocked, but the service is functional. Common with cloud providers and firewalls.
   - **HTTP fails but ping works:** Application-level issue — server may be down, returning errors, or blocking by User-Agent/IP.
   - **Unreachable from specific network/ISP:** Possible IP reputation blocking, peering issues, or ISP-level filtering.
   - **Intermittent results:** Possible DDoS mitigation, rate limiting, or unstable routing.

6. **Recommend actions:**
   - If geo-blocked: check CDN/WAF geo-restriction rules, server-side IP filtering, or DNS-level blocking.
   - If network-specific: check IP reputation, peering agreements, or ISP-level issues.
   - If the target should be accessible: investigate firewall rules, security groups, and CDN configuration.
   - Suggest running traceroute (network-diagnostics skill) to pinpoint where traffic is being dropped.
