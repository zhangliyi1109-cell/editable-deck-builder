---
name: "editable-deck-builder"
description: "用HTML生成可编辑、可同步、可部署的演示文稿。集成视觉主题+风格预设+双击编辑+JSON跨设备同步+GitHub Pages部署。"
status: proposal
version: "v1"
date: "2026-06-16T05:57:07.570Z"
---

# Editable Deck Builder

把"内容→主题风格→生成HTML→可编辑→跨设备同步→部署"封装成一条龙流程。

## 适用场景

- 业务汇报、阶段总结、跨部门评审
- 频繁更新内容的演示（销售数据、周报、项目进度）
- 多人协作、跨设备编辑同一份deck
- 不想用PPT/Keynote,想要可分享链接

## 核心价值

| 传统PPT | Editable Deck |
|---------|---------------|
| 静态内容,改一处重新导出 | 双击就地编辑,实时生效 |
| 单设备使用 | JSON同步,多设备接力 |
| 邮件发送文件 | 链接分享,自动部署 |
| 受限于软件版本 | 纯HTML,任何浏览器打开 |

## 工作流(7步)

### Phase 0: 触发检测

用户提到:汇报/deck/幻灯片/演示/进展展示/项目汇报/阶段总结
且同时具备下列任一条件时触发:
- 需要频繁更新内容
- 需要跨设备/多人协作
- 需要分享链接而非文件

### Phase 1: 内容收集(必问)

Agent 用 AskUserQuestion 一次性问清:

**Q1 场合** (header: "场景")
- 🎯 内部汇报(老板/管理层)
- 💼 正式提案(跨部门评审)
- 🚀 启动会(宣布立项)
- 📚 教学分享(团队培训)

**Q2 氛围** (header: "氛围", multiSelect, max 2)
- 🅰 专业可信
- 🅱 创新前沿
- 🅲 数据驱动
- 🅳 温和易读

**Q3 内容覆盖** (header: "内容", multiSelect)
- 三大项目状态卡片
- 卡点 & 风险
- 需要决策的事项
- 时间线 & 下阶段计划
- 其他自定义

**Q4 页数** (header: "页数")
- 5-8页(精简版)
- 8-12页(标准版)
- 12+页(详尽版)

### Phase 2: 风格预览(三选一)

根据 Q1+Q2 从 `STYLE_PRESETS.md` 推荐 3 个候选:
- 内置 10 个主题(`theme-factory` 集成)
- 内置 12 个风格预设(`frontend-slides` 集成)
- 组合展示技术细节(颜色/字体/动画/布局)

**强制要求**:
- 生成 3 个真实的可打开的 HTML 预览
- 保存到 `~/.openclaw/workspace/.editable-deck-previews/style-{a,b,c}.html`
- 每个预览包含:导航+主题色板+字体示例+典型布局
- 浏览器打开后用户能直接对比选择

### Phase 3: 用户选择风格

AskUserQuestion(header: "风格"):
- Style A: [名称] - [一句话描述]
- Style B: [名称] - [一句话描述]  
- Style C: [名称] - [一句话描述]
- 🔀 混合(列出具体混合点)

### Phase 4: 生成完整 Deck

读取用户的实际内容(从 Q3 收集)+ 选定的风格,生成:

1. **单 HTML 文件**(`index.html`),零依赖
2. **技术约束**(强制):
   - 每张 slide 严格 `height: 100vh; overflow: hidden`
   - 字体用 `clamp()` 响应式
   - 包含 `viewport-base.css` 全部内容
   - 响应式断点:700px / 600px / 500px
   - 支持 `prefers-reduced-motion`
3. **编辑能力集成**(`html-report-generator`):
   - `EditModeProvider` 等价实现
   - 每个文字元素带 `data-key` 唯一标识
   - 双击触发 `contentEditable`
   - 自动保存到 `localStorage`
4. **同步能力**:
   - 顶部"编辑模式"开关
   - "同步"按钮 → 弹窗显示 JSON
   - 一键导出 JSON / 导入 JSON / 复制到剪贴板
5. **导航**:
   - 键盘 ← → 空格 翻页
   - 触屏滑动
   - 右侧圆点导航
   - 顶部进度条

### Phase 5: 本地试用

1. 启动 `python3 -m http.server 8765` 在 deck 目录
2. 提示用户在浏览器打开 `http://localhost:8765/`
3. 试用清单:
   - 滚动/键盘翻页
   - 打开"编辑"模式,双击修改一段文字
   - 刷新页面验证编辑已保存
   - 导出 JSON,再清空,导入 JSON 验证恢复

### Phase 6: GitHub Pages 部署

1. **初始化 Git 仓库**(在 deck 目录):
   ```bash
   cd ~/path/to/deck
   git init
   git add index.html
   git commit -m "Initial deck"
   ```

2. **创建 GitHub 仓库**(`gh repo create` 或网页手动):
   - 仓库名: `<username>.github.io`(用户主页) 或 `deck-{项目名}`(项目页)
   - 公开(Private 也可,但 Pages 免费版要公开)

3. **推送代码**:
   ```bash
   git remote add origin git@github.com:<username>/<repo>.git
   git branch -M main
   git push -u origin main
   ```

4. **启用 Pages**:
   - 仓库 Settings → Pages
   - Source: `main` branch / `(root)` 目录
   - 保存后等待 1-2 分钟

5. **访问地址**:
   - 用户主页:`https://<username>.github.io/`
   - 项目页:`https://<username>.github.io/<repo>/`

### Phase 7: 交付 & 维护

交付给用户:
- ✅ GitHub Pages 链接
- ✅ 本地 HTML 文件(离线备用)
- ✅ 导出 JSON 备份(当前内容快照)
- ✅ 使用说明(双击编辑/JSON 同步/跨设备接力)

后续维护流程:
- 用户在 GitHub 网页直接编辑 `index.html` 提交
- 或本地编辑后 `git push`
- 1-2 分钟自动部署

## 集成组件

| 组件 | 来源 | 作用 |
|------|------|------|
| 视觉主题 | `theme-factory` | 10 个预设主题 + 自定义 |
| 风格预设 | `frontend-slides` | 12 个布局风格 |
| 视口适配 | `frontend-slides/viewport-base.css` | 强制响应式 |
| 编辑能力 | `html-report-generator` | 双击编辑 + 持久化 |
| 部署 | `frontend-slides/scripts/deploy.sh` | Vercel 部署(可选) |
| Pages 部署 | 本 skill 新增 | GitHub Pages 流程 |

## 输出文件结构

```
deck-{项目名}/
├── index.html          # 单文件 deck(所有 CSS/JS 内联)
├── README.md           # 部署地址 + 使用说明
├── content-backup.json # 内容备份(可选)
└── .gitignore          # 排除 .DS_Store 等
```

## 关键设计原则

1. **零依赖单文件** — 没有 npm / 构建 / 框架,纯 HTML+CSS+JS
2. **数据驱动内容** — 所有可编辑文字用 `data-key` 标识
3. **离线优先** — 字体走 CDN,但有 fallback
4. **一次生成,持续编辑** — 部署后还能在网页上直接改
5. **导出是源,导入是恢复** — JSON 是内容的真值来源

## 反例(不该用此 skill)

- 需要复杂动画/转场(用 reveal.js)
- 需要 PDF 导出(用 frontend-slides 的 export-pdf.sh)
- 内容只展示一次,不需要后续编辑(用普通 PPT)
- 纯图片展示,无文字编辑需求(用 Canva/Figma)

## 常见问题

**Q: 为什么不直接用 PPT?**
A: PPT 文件需要专门软件,改一处要重新导出发送链接,版本管理混乱。

**Q: 为什么不直接 Vite + React?**
A: 单 HTML 文件零依赖,任何环境都能打开,部署到 GitHub Pages 一步到位。

**Q: 私人内容能部署吗?**
A: GitHub Pages 公开仓库才能免费托管。私有内容用 Vercel/Netlify(支持密码保护)。