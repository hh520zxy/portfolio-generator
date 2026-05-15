# AI 作品集生成器

一个基于 Claude Code 的个人学习作品集自动生成工具。

## 功能

- 自动扫描本地项目目录
- 智能分析技术栈和代码结构
- 生成响应式个人作品集网站
- 支持 GitHub Pages 一键部署

## 使用方法

1. 安装 [Claude Code](https://claude.ai/code)
2. 克隆本仓库：`git clone https://github.com/your-username/portfolio-generator.git`
3. 进入目录：`cd portfolio-generator`
4. 启动 Claude Code：`claude`
5. 告诉 Agent："帮我生成作品集，项目目录在 ~/Desktop"
6. Agent 会自动扫描并生成网站
7. 生成的网站在 `output/index.html`

## 工作原理

```
用户请求 → Claude Code Agent → 扫描项目 → 分析技术栈 → 生成 HTML → 输出作品集
```

### Agent 协作流程

1. **代码分析 Agent** — 扫描目录结构，识别文件类型
2. **内容生成 Agent** — 基于分析结果生成项目描述
3. **可视化 Agent** — 创建技能图表和学习时间线

## 技术栈

- 纯 HTML/CSS/JavaScript（无外部依赖）
- Claude Code AI Agent
- DeepSeek API

## 输出示例

生成的作品集包含：
- 深色主题响应式设计
- 项目卡片网格展示
- 技能进度条可视化
- 学习时间线

## 项目结构

```
portfolio-generator/
├── CLAUDE.md          # Agent 指令文件
├── templates/         # HTML 模板
│   └── index.html
├── output/            # 生成的作品集
│   └── index.html
└── README.md
```

## 许可证

MIT License
