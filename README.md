<p align="center"><img src="assets/banner.svg" alt="ReviewPulse MCP by Mawlii Digital" width="100%"></p>p>

# ReviewPulse MCP

ReviewPulse MCP by Mawlii Digital finds iOS apps and ranks complaints from public 1 and 2 star App Store reviews, with severity scores, verbatim quotes, and competitor comparisons.

Web version: [https://reviewpulse-mcp.mawlii.workers.dev/](https://reviewpulse-mcp.mawlii.workers.dev/)

## Components

- `.mcp.json` connects to the hosted ReviewPulse MCP server over Streamable HTTP.
- `skills/reviewpulse-mcp/SKILL.md` explains how to use the tools.

| Tool | Purpose |
| --- | --- |
| `search_ios_apps` | Find iOS apps and their App Store IDs, ratings, and rating counts. |
| `analyze_ios_app_reviews` | Rank complaints from an app's public 1 and 2 star reviews. |
| `compare_competitor_reviews` | Compare complaints across 2 or 3 competing apps. |

Example request: "Use ReviewPulse to find the main complaints in WhatsApp's App Store reviews."

The free tier allows 5 analyses per day per IP address. All three tools are read-only.

## Network endpoints and credentials

- `https://reviewpulse-mcp.mawlii.workers.dev/mcp`: receives MCP requests containing app search terms, App Store IDs, country codes, and review limits, and returns public App Store review analysis.
- Optional reference links, opened only by the user: `https://reviewpulse-mcp.mawlii.workers.dev/` and the service health endpoint `https://reviewpulse-mcp.mawlii.workers.dev/health`.

This plugin contains **zero secrets** and requires **no credentials**. It does not read local files, environment variables, or tokens. The hosted service supports an optional paid key, but this plugin does not configure or request one.

## Permissions

The plugin runs only when the user requests an audit or analysis. It installs no hooks, runs no install scripts, downloads no executable code, and collects no separate telemetry.

## Support

Maintained by J.A. Miller / Mawlii Digital. Contact: [contact@mawlii.com](mailto:contact@mawlii.com).

- Follow [@mawliidigital on X](https://x.com/mawliidigital)
- Subscribe on [YouTube](https://www.youtube.com/@mawliidigital?sub_confirmation=1)

## License

[MIT](LICENSE), copyright 2026 J.A. Miller / Mawlii Digital.


























