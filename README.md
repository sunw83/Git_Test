# PBI MCP Project

Power BI **Modeling MCP** (local) configuration for Cursor.

## MCP Configuration

Project-level MCP config lives in [`.cursor/mcp.json`](.cursor/mcp.json). It uses Microsoft's official package:

```bash
npx -y @microsoft/powerbi-modeling-mcp@latest --start
```

## Prerequisites

- [Node.js](https://nodejs.org/) 20+
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (for local `.pbix` models), or
- Power BI Project (PBIP/TMDL) files, or
- Fabric workspace access (for remote semantic models)

## Usage in Cursor

1. Open this project in Cursor.
2. Go to **Settings → MCP & Integrations** and confirm `powerbi-modeling-mcp` is enabled.
3. Connect to a semantic model, for example:
   - `Connect to 'MyReport' in Power BI Desktop`
   - `Open semantic model from PBIP folder 'src/MyModel.SemanticModel/definition'`

## About the local `mcps/` folder

On your Windows machine, Cursor caches MCP tool descriptors under:

```
C:\Users\<you>\.cursor\projects\<project-id>\mcps\user-powerbi-modeling-mcp\
```

That folder is **auto-generated** by Cursor when the MCP server connects — it is not checked into git. Commit `.cursor/mcp.json` instead; Cursor will recreate the `mcps/` cache locally.

## Cloud Agent note

The Modeling MCP runs locally against Power BI Desktop / Fabric / PBIP. It does not run inside Cursor Cloud Agents (Linux, no Power BI Desktop). Use this config when working locally in Cursor IDE.
