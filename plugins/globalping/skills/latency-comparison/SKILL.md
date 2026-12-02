---
name: latency-comparison
description: Compare network latency to a target across different regions, continents, or providers using Globalping's ping tool.
---

# Latency comparison

Compare response times to a target from multiple geographic regions or network providers. Use this skill when a user wants to understand how their service performs across the globe or evaluate CDN effectiveness.

## When to use

- "Compare latency to my API from US, Europe, and Asia"
- "How does my CDN perform across different regions?"
- "Which cloud region is closest to my users in South America?"
- Any performance comparison across locations

## Workflow

1. **Clarify the comparison.** Ask the user for:
   - The target hostname, IP, or URL
   - What to compare: regions (NA vs EU vs AS), countries, cities, cloud providers, or ISPs
   - Number of probes per location (default: 3 for statistical relevance)

2. **Run ping measurements** from all comparison locations simultaneously.
   - Use the `ping` tool with multiple location values.
   - Request enough probes per location for meaningful averages.

3. **Present results as a comparison table** sorted by average latency:

   | Location | Min | Avg | Max | Loss |
   |----------|-----|-----|-----|------|
   | ...      | ... | ... | ... | ...  |

4. **Analyze the results:**
   - Leave failed and offline probes out of the ranking; report them per the measurement-interpretation rule.
   - Highlight the best and worst performing locations.
   - Flag any locations with packet loss.
   - Note significant latency differences that suggest routing issues vs geographic distance.
   - If comparing CDN performance, check whether edge locations are being hit (low latency) vs origin fallback (high latency).

5. **Provide actionable insights:**
   - For CDN evaluation: identify regions where the CDN isn't caching or has no PoP.
   - For cloud region selection: recommend the region with lowest latency to the target user base.
   - For performance debugging: identify if certain ISPs or networks have consistently worse performance.
   - Suggest running HTTP tests (using the `http` tool) if deeper application-level timing is needed.
