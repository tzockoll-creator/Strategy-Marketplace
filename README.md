# Strategy Marketplace

A Claude Code plugin marketplace for Strategy Cloud (MicroStrategy) — analytics, dashboards, DAX, and enterprise orchestration.

## Plugins

| Plugin | Description |
|---|---|
| **strategy-analyst** | Automates BI analysis across Strategy Cloud dashboards — detects anomalies, enriches with web research, and delivers prioritized tasks in Asana. |
| **strategy-dashboard-builder** | Builds dashboards in Strategy Cloud using natural language — creates KPI widgets, charts, maps, and tables via the browser UI. |
| **dax-expert** | Expert DAX formula writing and Power Pivot data modeling — time intelligence, sales analytics, budget variance, and advanced patterns. |
| **strategy-command-center** | Orchestrates BI analysis across Strategy Cloud and routes actionable insights to 7 enterprise apps — HubSpot, Jira, Confluence, Asana, Slack, Canva, and Figma. |

## Installation

Add the marketplace:

```
/plugin marketplace add tzockoll-creator/Strategy-Marketplace
```

Install individual plugins:

```
/plugin install strategy-analyst@strategy-marketplace
/plugin install strategy-dashboard-builder@strategy-marketplace
/plugin install dax-expert@strategy-marketplace
/plugin install strategy-command-center@strategy-marketplace
```

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- Strategy Cloud (MicroStrategy) access (for strategy-analyst, strategy-dashboard-builder, and strategy-command-center)
- Chrome with Claude in Chrome extension (for browser-based plugins)

## License

MIT
