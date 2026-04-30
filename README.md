# cron-copilot-ops

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-brightgreen)](https://agentskills.io)

> 通过 AI 助手，用自然语言管理 [CronCopilot](https://gitee.com/eden2f/cron-copilot) 定时任务 —— 创建调度、注册脚本、排查故障，一句话搞定。

本项目遵循 [Agent Skills 开放标准](https://agentskills.io)，为主流 AI 编程助手提供对 CronCopilot 的完整操作能力，覆盖**任务调度、脚本隔离、依赖编排、监控告警、异常自愈**，并内置中国法定假期识别。

---

## 支持的 AI 产品

| AI 产品 | 厂商 | 兼容性 |
|---------|------|--------|
| Claude Code | Anthropic | ✅ 完全支持 |
| Qoder | — | ✅ 完全支持 |
| Trae | 字节跳动 | ✅ 完全支持 |
| OpenClaw / QClaw / CoClaw | — | ✅ 完全支持 |
| Windsurf | Codeium | ✅ 完全支持 |
| GitHub Copilot CLI / VS Code Copilot | GitHub | ✅ 完全支持 |
| Cursor | Cursor | ⚠️ 部分兼容 |

---

## 安装方式

### 方式一：手动安装（推荐）

**第一步：克隆仓库**

```bash
git clone https://gitee.com/eden2f/skill-cron-copilot-ops.git
cd skill-cron-copilot-ops
```

**第二步：复制 Skill 到对应 AI 产品的 skills 目录**

- **Claude Code**：

  ```bash
  cp -r cron-copilot-ops ~/.claude/skills/
  ```

- **Qoder**：

  ```bash
  cp -r cron-copilot-ops ~/.qoder/skills/
  ```

- **Trae**：

  ```bash
  cp -r cron-copilot-ops ~/.trae/skills/
  ```

- **OpenClaw / QClaw / CoClaw**：

  ```bash
  cp -r cron-copilot-ops ~/.openclaw/skills/
  ```

- **Windsurf**：

  ```bash
  cp -r cron-copilot-ops ~/.codeium/windsurf/skills/
  ```

- **GitHub Copilot / VS Code**：

  ```bash
  cp -r cron-copilot-ops ~/.copilot/skills/
  ```

  或

  ```bash
  cp -r cron-copilot-ops ~/.agents/skills/
  ```

- **Cursor**：

  Cursor 使用 Rules 系统而非 Skills，但开启 **"Include third-party Plugins, Skills, and other configs"** 选项后，可识别 `~/.claude/skills/` 目录中的 Skill。建议先安装到 Claude Code 路径：

  ```bash
  cp -r cron-copilot-ops ~/.claude/skills/
  ```

### 方式二：项目级安装

如果只想在特定项目中使用，可将 Skill 目录复制到项目根目录下对应的 `.{product}/skills/` 目录中。例如：

```bash
# 在项目根目录
mkdir -p .claude/skills
cp -r /path/to/cron-copilot-ops .claude/skills/
```

### 方式三：升级现有安装

如已安装 CronCopilot，可通过以下方式升级到最新版本：

**生产部署升级：**

```bash
pip install --upgrade croncopilot
croncopilot stop
croncopilot start --daemon
```

**开发模式升级：**

```bash
cd /path/to/cron-copilot
git pull
croncopilot stop && croncopilot start --daemon
```

**节假日数据更新：**

```bash
pip install -U chinesecalendar
```

---

## 使用方式

安装完成后，AI 助手会根据对话上下文**自动识别并使用**此 Skill，无需额外配置。

也可以通过 `/cron-copilot-ops` 手动触发（部分产品支持）。

**示例对话场景：**

- "帮我创建一个每天凌晨 2 点执行的备份定时任务"
- "配置一个仅工作日执行的数据报表任务"
- "查看当前定时任务的执行历史和状态"

---

## 项目结构与 Skill 文件说明

```
skill-cron-copilot-ops/
├── README.md
├── LICENSE
└── cron-copilot-ops/
    ├── SKILL.md
    └── REFERENCE.md
```

| 文件 | 说明 |
|------|------|
| `SKILL.md` | 核心指令文件，包含 CronCopilot 的快速入门、CLI 命令速查、调度配置等关键信息 |
| `REFERENCE.md` | 详细参考文档，包含完整的 CLI 参数、配置字段、故障排查指南和使用示例 |

---

## 相关项目

- **CronCopilot** — 定时任务管理系统：[GitHub](https://github.com/eden2f/cron-copilot) · [Gitee](https://gitee.com/eden2f/cron-copilot)
- **Agent Skills 标准**：[https://agentskills.io](https://agentskills.io)

---

## 许可证

本项目基于 [MIT License](LICENSE) 开源。
