# 面试经验贴网页 — 实现计划（已完成）

> 状态：✅ 全部实现完毕 | 2026-03-06

## 项目背景

以互联网大厂算法工程师的视角，将7篇关于"简历深挖"的面试经验文章整合成一个精美的个人经验贴网页。模仿苹果官网风格——极简、高对比度、沉浸式动画。

---

## 内容分类（7篇PDF → 7栏目）✅

| 栏目 | 原文来源 | 核心主题 | 状态 |
|------|---------|---------|------|
| 🔍 CH01 深挖的底层逻辑 | 面试官为什么要"深挖"简历 | 验证理解深度的理由 | ✅ |
| 📡 CH02 5大触发信号 | 简历深挖的5个信号 | 不匹配感/数据/关键词/时间/完美 | ✅ |
| 🧠 CH03 面试官心理模型 | 深挖背后的心理模型 | 四层验证框架 | ✅ |
| ⚡ CH04 致命追问解析 | 破防了，问题不是表面那么简单 | 各类追问拆解 | ✅ |
| 🔄 CH05 好奇 vs 质疑 | 从"好奇"到"质疑" | 触发态度转变的5个因素 | ✅ |
| 🤔 CH06 完美陷阱 | 为什么回答完美了反而被追问 | 信息不对称原理 | ✅ |
| 🚀 CH07 春招实战 | 春招必读：识别水货候选人 | 四维深挖框架 | ✅ |

---

## 技术实现 ✅

### 技术栈
- **HTML5** 语义化结构
- **Vanilla CSS** + CSS Variables 设计系统（无框架依赖）
- **Vanilla JavaScript**（无框架）

### 目录结构
```
interview-site/
├── index.html              ✅ 主页面
├── index_standalone.html   ✅ 单文件版（CSS+JS内联）
├── style.css               ✅ 完整设计系统
├── script.js               ✅ 交互逻辑
├── README.md               ✅ 项目说明
├── task.md                 ✅ 任务清单
├── implementation_plan.md  ✅ 本文件
└── walkthrough.md          ✅ 验收记录
```

### 设计系统（苹果风格）✅
- 纯黑背景 `#000` + 苹果白 `#f5f5f7`
- 蓝 `#2997ff` / 紫 `#bf5af2` / 金 `#ffd60a` 三色强调
- Glassmorphism 卡片（`backdrop-filter: blur`）
- 系统字体栈（无Google Fonts依赖，国内完全可用）
- Canvas粒子动画 + IntersectionObserver滚动进场

---

## 已修复问题

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| Chrome打不开 | Google Fonts被墙 | 改用系统字体栈 |
| 微信分享样式丢失 | CSS/JS文件未打包 | 生成单文件内联版 |

---

## 部署方案 ✅

- **GitHub Pages**（仓库：`sulicquer/interview-experience`）
- **网址（已上线）**：https://sulicquer.github.io/interview-experience ✅
