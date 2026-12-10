# Cloudflare Zero Wire for n8n

Track new critical CVEs for the software you use. This n8n workflow checks Cloudflare Radar’s Zero Wire feed every five minutes, keeps advisories that match your watchlist, and hands them off to a notification node of your choice.

[![Download workflow JSON](https://img.shields.io/badge/Download-workflow%20JSON-9A3412?style=for-the-badge&logo=n8n&logoColor=white)](https://github.com/apps-m8/n8n-cloudflare-zero-wire/raw/refs/heads/main/Publish%20-%20Cloudflare%20Security%20Alerts.json)

## Workflow preview

```mermaid
flowchart LR
    rss["Zero Wire RSS<br/>Every 5 minutes"] --> topics["Set topics<br/>Your software watchlist"]
    topics --> details["Extract CVE details<br/>and match topics"]
    details --> filter{"Critical advisory<br/>and topic match?"}
    filter -->|Kept| index["Index CVE and<br/>topics in n8n"]
    filter -->|Kept| handoff["Alert handoff<br/>Your destination"]
    classDef source fill:#fff0dd,stroke:#a34f13,color:#572507
    classDef match fill:#ede9ff,stroke:#7257ae,color:#33205b
    classDef output fill:#dff4ef,stroke:#2d7765,color:#164338
    class rss source
    class topics,details,filter match
    class index,handoff output
```

## Quick start

1. **Import the JSON.** Download the file above. In a new n8n workflow, open the **⋯** menu and choose **Import JSON**. If your browser opens the file as text, save it as a `.json` file first.
2. **Set your watchlist.** Open **Set Topics to Monitor** and replace `topics` with the products you use. Separate names with commas or line breaks.
3. **Connect a destination.** Replace **Critical Alert Handoff Placeholder** with your Discord, Slack, email, or other notification node. Configure that node’s credentials and destination.
4. **Run a test, then publish.** A manual run checks the newest feed item. The notification step runs only when that item matches your watchlist.

### Example watchlist

```text
Firefox, PostgreSQL, Node.js
```

Topics match whole words or phrases in the product portion of the advisory title, ignoring case. Add product aliases as separate topics. An empty list produces zero matches.

Each match carries the **CVE ID**, **severity**, **CVSS score** when available, and **matched topics**. The index branch records the CVE ID and topics in n8n execution data.

[Cloudflare Radar Zero Wire](https://radar.cloudflare.com/zero-wire/cves) · [Critical CVE feed](https://radar.cloudflare.com/zero-wire/cves/feed?severity=critical) · [n8n import docs](https://docs.n8n.io/workflows/export-import/) · [MIT License](./LICENSE)
