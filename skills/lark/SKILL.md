---
name: lark
description: 操作飞书或 Lark，处理飞书链接、消息、文档、表格、多维表格、知识库、云盘、日历、会议、邮件、任务、审批和开放平台 API。
metadata:
  requires:
    bins: ["lark-cli"]
---

# 飞书

按下表选择模块。首次执行时并行读取 `references/lark-shared/guide.md` 和 `references/lark-<模块>/guide.md`。认证与权限问题只读 shared。后续路径相对于引用它的指南解析，仅按当前步骤读取需要的文件。同一会话已读内容无需重复加载。

| 需求 | 模块 |
| --- | --- |
| 登录、身份、授权 | shared |
| 消息、群聊 / 通讯录 / 邮件 | im / contact / mail |
| 云文档正文 / 知识库节点 / 云盘、分享和评论 | doc / wiki / drive |
| 电子表格 / 多维表格 / 幻灯片 / 画板 | sheets / base / slides / whiteboard |
| 飞书 Markdown 格式 / 笔记 | markdown / note |
| 日历 / 会议 / 任务 / 目标 | calendar / meeting / task / okr |
| 审批 / 考勤 | approval / attendance |
| 会议总结 / 站会日报 | workflow-meeting-summary / workflow-standup-report |
| 应用管理 / 事件订阅 / 查找开放接口 / 创建技能 | apps / event / openapi-explorer / skill-maker |

链接按路径分流，`/docx/` 和 `/wiki/` 正文用 doc，`/sheets/` 用 sheets，`/base/` 用 base。先确认目标和执行身份，发送、分享或修改前确认用户已授权对应操作。
