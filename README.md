# 个人问题 & 想法追踪

用 Git 记录问题、想法和进展。每条记录一个 Markdown 文件，方便搜索、版本管理和回顾。

## 目录结构

```
ideas/       # 想法、灵感、待探索的方向
problems/    # 遇到的问题、Bug、待解决事项
templates/   # 新建条目时复制的模板
```

## 快速开始

### 记录一个新想法

```bash
cp templates/idea.md ideas/$(date +%Y-%m-%d)-简短标题.md
```

### 记录一个新问题

```bash
cp templates/problem.md problems/$(date +%Y-%m-%d)-简短标题.md
```

编辑文件，填写内容，然后提交：

```bash
git add .
git commit -m "idea: 简短描述"
git push
```

## 状态标签

在文件 front matter 里用 `status` 字段跟踪进度：

| 状态 | 含义 |
|------|------|
| `open` | 新建，尚未处理 |
| `in-progress` | 正在处理 |
| `resolved` | 已解决 / 已完成 |
| `archived` | 归档，不再跟进 |
| `wontfix` | 决定不做 |

## 分类建议

**想法 (ideas)**：`feature` · `research` · `refactor` · `learning` · `other`

**问题 (problems)**：`bug` · `question` · `blocker` · `tech-debt` · `other`

## 和 Cursor Agent 配合

在这个仓库里可以直接对 Agent 说：

- 「帮我把这个问题记下来：`xxx`」
- 「总结一下我这周解决了哪些问题」
- 「有哪些 open 状态的想法？」
- 「帮我把 `problems/xxx.md` 标记为 resolved，并写上解决方案」

Agent 会读写 Markdown 文件，帮你整理和更新状态。

## 命名规范

文件名格式：`YYYY-MM-DD-简短英文或拼音标题.md`

示例：
- `ideas/2026-06-09-automation-workflow.md`
- `problems/2026-06-09-git-push-failed.md`
