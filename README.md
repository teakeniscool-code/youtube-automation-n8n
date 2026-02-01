# YouTube Automation N8n

An N8n workflow automation project for YouTube content management and automation.

## Project Overview

This project uses N8n (running in Docker) to create automated workflows for YouTube operations. It's integrated with Claude Code via the Model Context Protocol (MCP) for AI-assisted workflow development.

## Setup

### N8n Instance
- **URL:** http://localhost:5678
- **Running via:** Docker
- **Status:** Active

### N8n MCP Server
The N8n MCP server is configured and connected to Claude Code, allowing AI-assisted workflow creation and management.

**Configuration:**
- Server: `n8n-mcp` (via npx)
- API URL: `http://localhost:5678`
- MCP Mode: stdio
- Status: Connected ✓

### GitHub
- **Repository:** Not yet created
- **Username:** teakeniscool-code
- **Email:** teakeniscool@gmail.com
- **Git:** Configured with SSH authentication

## Project Structure

```
YouTube Automation N8n/
├── README.md           # This file
├── workflows/          # N8n workflow exports (JSON)
├── docs/              # Documentation
└── scripts/           # Helper scripts
```

## Getting Started

1. Access N8n interface at http://localhost:5678/home/workflows
2. Use Claude Code with the N8n MCP to build workflows
3. Export workflows to the `workflows/` directory for version control

## Next Steps

1. Create GitHub repository
2. Design first YouTube automation workflow
3. Test and iterate
4. Document workflows

## Resources

- [N8n Documentation](https://docs.n8n.io/)
- [N8n MCP Server](https://github.com/czlonkowski/n8n-mcp)
- [Model Context Protocol](https://modelcontextprotocol.io/)
