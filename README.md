# kol-linkedin-import-skill

Claude Code skill：将一批 LinkedIn KOL 主页链接批量录入 Notion，自动抓取粉丝数、headline 备注，智能推断账号标签。

## 功能

- 批量解析 LinkedIn URL（支持混贴 X.com DM 链接）
- 自动处理 LinkedIn Cookie 登录（引导用户导出 → 格式修复 → 注入）
- 抓取每个账号的：粉丝数、headline（备注）、区域
- 智能推断账号标签：AI / Vibe Coding / No Code / Productivity / Dev
- 并行批量写入 Notion，字段：名字 / 账号链接 / X链接 / 粉丝 / 备注 / 账号标签 / 回复状态 / 区域

## 安装

```bash
curl -o ~/.claude/commands/kol-linkedin-import.md \
  https://raw.githubusercontent.com/YoriHan/kol-linkedin-import-skill/main/kol-linkedin-import.md
```

## 使用

```
/kol-linkedin-import https://www.linkedin.com/in/username1/ https://www.linkedin.com/in/username2/
```

或直接输入 `/kol-linkedin-import`，然后粘贴链接列表。

## 依赖

- [gstack browse](https://github.com/garrytan/gstack)（LinkedIn 页面访问）
- Notion MCP（写入数据库）
- Cookie-Editor（Chrome 插件，导出 LinkedIn cookies）

## Notion 数据库

默认写入「LinkedIn KOL 总表」（`e5c1a20031874a99a56a4466f79e1d50`），可在 skill 文件第一步修改为自己的数据库链接。

数据库 schema 要求：

| 字段 | 类型 | 说明 |
|------|------|------|
| 名字 | title | 账号姓名 |
| 账号链接 | url | LinkedIn 主页 |
| X链接 | url | X/Twitter 主页或 DM |
| 区域 | select | 英文 / 中文 / 印度 |
| 粉丝 | text | 如 102,754 |
| 账号标签 | multi_select | AI / Vibe Coding / No Code / Productivity / Dev |
| 回复状态 | multi_select | reach out / 推进中 / 未报价 / 已合作 |
| 备注 | text | LinkedIn headline 原文 |
