# Cloudflare Zero Wire for n8n

Track new critical CVEs for the software you use. This n8n workflow checks Cloudflare Radar’s Zero Wire feed every five minutes, keeps advisories that match your watchlist, and hands them off to a notification node of your choice.

[![Download workflow JSON](https://img.shields.io/badge/Download-workflow%20JSON-9A3412?style=for-the-badge&logo=n8n&logoColor=white)](https://github.com/apps-m8/n8n-cloudflare-zero-wire/raw/refs/heads/main/Publish%20-%20Cloudflare%20Security%20Alerts.json)

## Workflow preview

[![Screenshot of the Cloudflare Zero Wire workflow in n8n](./docs/workflow-screenshot.jpg)](./docs/workflow-screenshot.jpg)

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
