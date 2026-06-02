# PushToDisplay

PushToDisplay helps teams publish real-time updates to physical displays, dashboards, and status screens.

Use PushToDisplay to turn live events into always-visible wallboard updates, from software releases to production lines, clinic queues, and field operations.

## Open Source Repositories

### 1) pushtodisplay/action

GitHub Action for sending updates from GitHub workflows to PushToDisplay boards.

Best for:

- CI/CD pipeline status updates
- Release and deployment notifications
- Incident and on-call workflow alerts
- Build and test summaries on office TVs

Repository:

- https://github.com/pushtodisplay/action

### 2) pushtodisplay/cli

Official CLI and MCP server for PushToDisplay.

Best for:

- Sending updates from terminal scripts and automation jobs
- Board and device management from command line
- AI agent integrations through MCP (Model Context Protocol)
- Headless environments and remote infrastructure workflows

Repository:

- https://github.com/pushtodisplay/cli

## Why Teams Use PushToDisplay

- Real-time visibility for engineering and frontline operations teams
- Multi-panel board layouts for regional, service, or team-based views
- Works with HTTP API, shell scripts, AI agent workflows, and GitHub Actions
- Designed for status communication in technical and non-technical environments

## Common Use Cases

### Action-focused (DevOps and engineering)

- Display deployment status by environment (staging, production)
- Show incident timeline and service health summaries in shared spaces
- Broadcast QA results and release readiness in engineering hubs

### CLI and MCP-focused (cross-industry operations)

- Shop floor production status, shift handoff notes, and line alerts
- Clinic queue updates, triage flow status, and room readiness
- Retail operations updates, fulfillment metrics, and regional announcements
- Warehouse and logistics board updates (dock, route, or SLA status)
- Campus, hospitality, and event ops updates across multiple displays
- AI agent-driven updates from internal tools and automations

## Quick Start

### GitHub Action (Workflow Integration)

Use this in your workflow:

```yaml
- uses: pushtodisplay/action@v1
  with:
    api-key: ${{ secrets.PTD_API_KEY }}
    board-id: ${{ secrets.PTD_BOARD_ID }}
    text: "Deploy completed"
```

### CLI (Terminal Integration)

Install and send an update:

```bash
npx pushtodisplay auth login
npx pushtodisplay send "Hello, Display"
```

### MCP Server (AI Agent Integration)

Run the built-in MCP server:

```bash
npx pushtodisplay mcp
```

## Product Links

- Website: https://pushtodisplay.com
- Action docs: https://github.com/pushtodisplay/action
- CLI docs: https://github.com/pushtodisplay/cli
