# Brain-Repo — 个人知识库

> 文件系统即知识库，Markdown 即格式，Git 即版本控制。

## 这是什么

Brain-Repo 是一套**个人知识管理模板**，用文件系统目录树组织工程师的日常工作知识。灵感来自 PARA 方法（Projects / Areas / Resources / Archives），针对物联网/通信模组测试工程师的专业场景做了定制。

不需要数据库，不需要 App —— 你只需要一个文本编辑器和一个 Git 仓库。

## 目录结构

| 目录 | 用途 | 示例内容 |
|------|------|----------|
| `inbox/` | 快速捕获 | 临时想法、截屏、链接、代码片段 |
| `projects/` | 进行中的项目 | 项目计划、进度跟踪 |
| `modules/` | 模组/组件技术资料 | ML307H 规格、AT 指令集 |
| `designs/` | 设计文档 | 架构图、接口定义、方案设计 |
| `testcases/` | 测试用例 | 用例步骤、预期结果、执行记录 |
| `defects/` | 缺陷记录 | Bug 描述、复现步骤、修复状态 |
| `meetings/` | 会议纪要 | 议题、决议、待办事项 |
| `chats/` | AI 对话记录 | 有价值的 AI 交互、代码生成 |
| `emails/` | 邮件归档 | 按年-月分类（如 `2026-06/`） |
| `manuals/` | 参考手册 | 芯片手册、协议规范、工具文档 |
| `persons/` | 联系人 | 同事、厂商、技术支持的联络方式 |
| `archive/` | 归档 | 已完成/不再活跃的内容 |

## 快速开始

```bash
git clone <your-repo-url> brain-repo
cd brain-repo

# 快速捕获一个想法
echo "# 标题\n\n内容" > inbox/$(date +%Y%m%d)_想法.md

# 查看 inbox 待整理
ls inbox/

# 整理到对应目录后提交
git add -A && git commit -m "整理知识" && git push
```

## 使用建议

1. **Inbox 优先**：任何东西先扔 `inbox/`，每周整理一次
2. **Markdown 格式**：所有内容用 `.md` 文件，便于搜索和版本管理
3. **文件名规范**：`日期_主题.md`（如 `20260602_MQTT连接异常分析.md`）
4. **Git 同步**：定期 push，多设备间通过 Git 同步
5. **渐进整理**：不需要一开始就完美分类，边用边调整

## 技术栈

| 层级 | 技术 | 说明 |
|------|------|------|
| 存储 | 文件系统 (exFAT/APFS) | 目录 + Markdown 文件 |
| 版本控制 | Git | 变更追踪、多设备同步、GitHub 备份 |
| 编辑器 | 任意文本编辑器 | VS Code / Obsidian / Typora |
| 搜索 | grep / ripgrep / VS Code | 全文搜索 |
