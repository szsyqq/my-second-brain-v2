---
name: sl
description: "当用户在 #LittleRedBook 空间使用 /sl 命令归档链接或本地文件时使用此 skill。触发场景：用户说「/sl」+ URL/本地路径、保存链接、快速收藏 URL 到小红书知识库（v2：my-second-brain-v2）。若收录对象是语音转录/录音转写/会议纪要/电话记录/访谈稿（.md/.txt/.srt/.vtt/.docx），转交 meeting-record skill 按结构化信息记录规范（V1.0）处理，落 raw/inbox/meetings/。此 skill 为路由壳，具体流程见项目 _workflow 文件。"
agent_created: true
---

> 所属项目：小红书知识库 (#LittleRedBook)

# /sl —— 归档（路由壳）

此 skill 仅做斜杠命令路由。完整流程见项目工作流文件。

## 操作指引

1. 打开项目 `_workflow/sl-收录流程.md` 获取完整流程
2. 按工作流文件中的步骤执行

## 项目根路径

```
/Users/panyp/文稿-本地-不参与同步/WorkBuddy-local/my-second-brain-v2/
```

## 脚本目录

OCR 和 PDF 提取脚本在 `~/.workbuddy/skills/sl/scripts/` 目录下。
