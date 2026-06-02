# Brain-Repo — 个人知识库

基于文件系统的个人知识管理系统，采用 PARA 式分类 + 工程师专业目录。

## 架构

```
brain-repo/
├── inbox/       ← 快速捕获，待整理
├── projects/    ← 进行中的项目
├── modules/     ← 模组/组件技术资料
├── designs/     ← 设计文档
├── testcases/   ← 测试用例
├── defects/     ← 缺陷记录
├── meetings/    ← 会议纪要
├── chats/       ← AI 对话记录
├── emails/      ← 邮件归档（年-月）
├── manuals/     ← 手册/参考文档
├── persons/     ← 联系人
├── archive/     ← 归档（不再活跃的内容）
└── CLAUDE.md    ← 本文件
```

## ⚠️ 文档同步约束

每次知识内容变更后，检查是否需要更新：
1. `README.md` — 目录结构或使用说明是否变化
2. `DESIGN.md` — 分类体系或工作流是否演进
3. `CHANGELOG.md` — 重要变更记录

## Claude Code 在此项目的职责

- 帮助整理 inbox 中的零散内容到对应分类
- 按模板创建 meeting/design/defect 文档
- 搜索和关联已有知识
- 定期检查文档一致性
