# 项目本机使用说明

本项目既有开发约定见 `CLAUDE.md`，相关任务继续遵守该文件。

## README 精选资源与 zhuiju.me 同步

- 以 `resources/resources.json` 为资源主数据，通过 `node scripts/sync-readme.mjs` 生成 README 精选资源，不手改生成区块。
- README 精选资源与 zhuiju.me 保持一致；在线影视仅同步 README 推荐指数达到五星的精选资源，其余分类同步全部精选资源。
- 新增资源、修改名称、简介、地址或分类时，同时更新主数据、README 和 zhuiju.me 对应条目；先检查是否已存在，避免重复添加。
- 收到资源修改请求时，先核对当前文件与远程最新提交，特别注意当天新收录的资源；保留本地已有未提交修改。
- 简介按用户指定的文字修改；后台操作后核验保存结果，并更新 `reports/navigation-sync.json` 的同步记录。

## 本机 Notion 官方 API 环境变量

2026-11-13：本机 Windows 已配置 `NOTION_TOKEN`。已授权的 Notion 任务优先使用现有连接；需官方 API 时从当前进程读取该变量，旧进程未继承时从 Windows User（必要时 Machine）范围读取并只注入当前进程。只记录变量名与用法，不把令牌值写入项目、`.env`、文档、脚本、Git、聊天或日志。检查只输出是否存在、认证结果和权限；没有本机执行通道的会话不能假设可读取该变量。此记录不授予额外 Notion 写入或分享权限。
