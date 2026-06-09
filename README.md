# PBI-MCP

Power BI **Modeling MCP** 专用配置仓库，供 Cursor 团队共享 MCP 设置。

## 仓库用途

本仓库只存放 **MCP 配置与文档**，不包含 Power BI 模型文件（PBIP/TMDL 请放在业务项目仓库中）。

| 提交到 Git | 不要提交 |
|-----------|---------|
| `.cursor/mcp.json` | `mcps/` 缓存目录 |
| `README.md` | Token、密钥（`AZURE_CLIENT_SECRET` 等） |

## MCP 配置

配置文件：[`.cursor/mcp.json`](.cursor/mcp.json)

```bash
npx -y @microsoft/powerbi-modeling-mcp@latest --start
```

## 前置条件

- [Node.js](https://nodejs.org/) 20+
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/)，或 PBIP/TMDL 项目，或 Fabric 工作区访问权限

## 快速开始

### 首次 clone

```powershell
git clone https://github.com/sunw83/PBI-MCP.git
cd PBI-MCP
```

### 在 Cursor 中使用

1. 用 Cursor 打开本仓库
2. **Settings → MCP & Integrations** → 确认 `powerbi-modeling-mcp` 已启用
3. 在 Chat 中连接模型，例如：
   - `Connect to 'MyReport' in Power BI Desktop`
   - `Open semantic model from PBIP folder 'path/to/definition'`

### 更新配置后同步

```powershell
git pull origin main
```

## 与业务项目配合

```
PBI-MCP/                          ← 本仓库：MCP 配置
revenue-task-analysis-agent-project/  ← 业务仓库：PBIP、报表、Agent Skills
```

在业务项目中开发时，MCP 配置会自动从本仓库（或项目内 `.cursor/mcp.json`）加载。

## 说明

- `C:\Users\<you>\.cursor\projects\...\mcps\user-powerbi-modeling-mcp\` 是 Cursor **自动生成**的工具缓存，无需也不应提交到 Git
- Modeling MCP 需在本地 Windows 运行，Cloud Agent 环境无法连接 Power BI Desktop
