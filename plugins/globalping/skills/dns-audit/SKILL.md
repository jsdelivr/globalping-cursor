---
name: dns-audit
description: Audit DNS resolution for a domain across multiple locations and resolvers using Globalping's DNS tool. Check propagation, consistency, and configuration.
---

# DNS audit

Audit DNS resolution globally to verify propagation, check consistency across resolvers, and diagnose DNS-related issues. Use this skill when a user has made DNS changes, suspects DNS problems, or wants to verify their DNS configuration.

## When to use

- "Check if my DNS changes have propagated globally"
- "Why does my domain resolve to different IPs in different regions?"
- "Verify my DNS configuration across major resolvers"
- Any DNS propagation, consistency, or configuration investigation

## Workflow

1. **Clarify the audit scope.** Ask the user for:
   - The domain name to audit
   - Record type of interest (A, AAAA, CNAME, MX, TXT — default to A)
   - Whether they recently made changes (to set propagation expectations)
   - Specific resolvers to check (or default to: ISP default, Google 8.8.8.8, Cloudflare 1.1.1.1)

2. **Run DNS lookups from diverse locations** using the `dns` tool.
   - Query from at least 5 geographically diverse locations (NA, EU, AS, SA, OC).
   - For each location, query with both the default resolver and a public resolver (e.g., 8.8.8.8).

3. **Compile results into a comparison table:**

   | Location | Resolver | Record | Value | TTL |
   |----------|----------|--------|-------|-----|
   | ...      | ...      | ...    | ...   | ... |

4. **Analyze consistency:**
   - Are all locations returning the same records? If not, propagation may be incomplete or geo-DNS is in use.
   - Compare ISP resolver results vs public resolver results — differences suggest caching delays.
   - Check TTL values — if the previous TTL was high, old records may be cached for hours.
   - Look for NXDOMAIN responses that indicate the record hasn't reached certain resolvers yet.

5. **Report findings:**
   - Propagation status: fully propagated, partially propagated, or not yet visible.
   - If geo-DNS is detected (intentionally different records by region), confirm this is expected.
   - Flag SERVFAIL or other unexpected answers; report failed probes per the measurement-interpretation rule.
   - Estimate remaining propagation time based on TTL values.

6. **Recommend actions:**
   - If propagation is incomplete: wait for old TTL to expire, or suggest lowering TTL before future changes.
   - If inconsistencies are unexpected: check authoritative nameservers, verify zone file, check for conflicting records.
   - If DNSSEC issues detected: suggest validating the DNSSEC chain.
