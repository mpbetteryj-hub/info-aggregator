# 对话记录

> 本文档记录项目需求沟通过程，保持更新

---

## 2026-01-29 初次沟通

### 用户需求描述

用户是金融分析师，希望开发一个自动化信息聚合工具：

1. **自动登录**：通过 Playwright 登录多个付费/订阅信息源
2. **自动阅读**：识别并点击未读内容（主要是最近一天的）
3. **智能总结**：根据用户关注角度总结 main idea
4. **记忆功能**：记住用户已知信息，随着每天阅读不断积累
5. **变化检测**：识别认知被推翻或重大边际变化
6. **结构化输出**：按用户关注结构输出 what happened

### 确认的信息源

| 源 | 说明 |
|---|---|
| Gmail (Substack) | 通过 Gmail 订阅的 newsletter，可用 API |
| Alpha派 | https://alphapai-web.rabyte.cn/reading/home/my-focus |
| Twitter | 用户有特定的 List |
| 久谦 (9k) | https://research.meritco-group.com/forum?type=forum&forumId=2278 |
| AI News | https://news.smol.ai/issues 每日推送 |
| yfinance | 监控 watchlist 价格异动 |
| 微信群 | 技术难度高，后续考虑 |

### 确认的关注维度

- **行业**：AI 模型、AI 应用
- **地区**：美股、A股、港股
- **关注变化**：AI 前沿产业变化、Earnings
- **暂不关注**：供应链

### 确认的输出要求

- 按主题分类
- 按重要程度排序
- Markdown 格式

### 技术环境

- Windows
- 本地运行

### 待办事项

用户提到：
- 可以给一个文档说明详细关注点
- 询问是否可以安装 Notion MCP 来同步关注点
- 需要配置 Google API

---

## 2026-01-29 第二次沟通 - 项目配置

### 已完成

1. **Notion MCP 配置** ✅
   - 用户已配置 Notion MCP
   - 关注点页面已设定（存于 config.local.yaml）

2. **项目文件结构** ✅
   - `README.md` - 项目说明
   - `config.yaml` - 配置模板（公开）
   - `config.local.yaml` - 本地敏感配置（不推送）
   - `.gitignore` - 排除敏感文件

3. **Git 初始化** ✅
   - 本地 git 仓库已创建
   - 已推送到 GitHub: https://github.com/mpbetteryj-hub/info-aggregator

### 待办（下次继续）

1. 配置 Google API (Gmail/Substack)
2. 提供平台账号 (Alpha派/Twitter/久谦/AI News)
3. 回答运行配置问题（时间、LLM 选择等）
4. 开始开发

---

## 待补充信息

1. ~~Notion 中关注点文档的具体结构~~ ✅ 已通过 Notion MCP 配置
2. Twitter List 的具体情况
3. Watchlist 具体股票列表
4. 各平台的账号信息（后续配置）
