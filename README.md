# Editable Deck Builder · Skill

一个把"内容→主题→生成HTML→可编辑→同步→部署"封装成一条龙工作流的skill。

## 用途

- 业务汇报、阶段总结、跨部门评审
- 频繁更新内容的演示（周报、项目进度、销售数据）
- 多人协作、跨设备编辑同一份deck
- 不想用PPT/Keynote,想要可分享链接

## 核心特性

- 🎨 集成 theme-factory 10个预设主题
- ⚡ 集成 frontend-slides 12个风格预设
- ✏️ 集成 html-report-generator 双击编辑能力
- 🔄 JSON 跨设备同步
- 🚀 一键部署到 GitHub Pages

## 安装

将本仓库的 `SKILL.md` 放到 `~/.openclaw/workspace/skills/editable-deck-builder/SKILL.md`。

或使用 OpenClaw Skill Workshop:
```bash
openclaw skills apply editable-deck-builder
```

## 使用

在 OpenClaw 聊天中说:
> "用 editable-deck-builder 做一个 XX 项目汇报"

Agent 会自动:
1. 问 4 个关键问题（场合/氛围/内容/页数）
2. 生成 3 个风格预览 HTML
3. 让你选一个风格
4. 生成完整 deck
5. 本地试用
6. 部署到 GitHub Pages

## 文件清单

- `SKILL.md` — skill 完整定义(7步工作流)
- `README.md` — 本文件
- `LICENSE` — MIT License

## License

MIT
