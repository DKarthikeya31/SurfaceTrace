# SurfaceTrace: Attack Surface and Third-Party Risk Monitoring for Bank-Scale Environments

**Problems**

A bank's internet-facing footprint changes every week: new subdomains, cloud buckets, APIs, SaaS tools and vendor scripts. Security teams usually track this in spreadsheets, so forgotten assets and unmonitored vendors are found late. Most scanners also output long lists sorted by CVSS alone, which doesn't tell the team what to fix first.

**What We Are Building**

SurfaceTrace builds a live inventory of everything the organisation exposes and depends on, and ranks the findings by actual risk.

It answers five questions:

- What is exposed?
- What do we depend on?
- What is vulnerable?
- What changed since last week?
- Where is the greatest risk?

**How It Works**

1. **Scope first.** Every scan is tied to a signed-off scope file (domains, IP ranges, cloud accounts). Anything outside it is rejected by the system.
2. **Passive discovery.** We use certificate transparency logs, DNS records, WHOIS and public internet-scan data. No traffic is sent to targets at this stage.
3. **Asset graph.** Discovered assets, technologies and vendors are stored as a graph, so we can see that a payment page depends on a third-party script, which depends on a CDN.
4. **Vulnerability matching.** Detected technologies and versions are matched against NVD, CISA KEV and EPSS, and dependencies against OSV.
5. **Risk scoring.** Each finding gets a 0 to 100 score with a visible breakdown: exploit likelihood, severity, exposure and business criticality.
6. **Change detection.** Each run is compared with the previous one, producing a weekly "what changed" report.
7. **AI assistant.** An LLM writes plain-language summaries, suggests the owner team, drafts remediation tickets, and answers questions like "which internet-facing assets use outdated TLS?". It does not set scores or run scans.

**Safety and Governance**

- Active checks run only on authorised assets, are rate-limited, and need an analyst's approval.
- The AI layer is read-only, and every action is written to an audit log.
- Every risk score shows the reasons behind it.

**Prototype Scope**

For the demo we will run SurfaceTrace against a domain we own, hosting intentionally vulnerable applications. We do not scan any third-party or live bank systems.

**Path to Production**

Containerised services, a job queue for scan scheduling, role-based access, SIEM and ticketing integration (Jira, ServiceNow), and mapping of findings to RBI cyber security and IT outsourcing expectations.
