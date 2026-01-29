# TODO - 下一步行动清单

> 最后更新：2026-01-29

---

## 用户需要做的事情

### 1. ✅ 配置 Notion MCP (用于同步关注点) - 已完成

关注点页面已配置：
```
https://www.notion.so/panoramichillscapital/Overview-19e6667972a480c98d46ff61735ea6b5
```

### 2. 配置 Google API (用于读取 Gmail)

```
步骤：
1. 访问 Google Cloud Console: https://console.cloud.google.com/
2. 创建新项目 (或使用已有项目)
3. 启用 Gmail API:
   - 搜索 "Gmail API" → 启用
4. 创建 OAuth 2.0 凭证:
   - API 和服务 → 凭证 → 创建凭证 → OAuth 客户端 ID
   - 应用类型选 "桌面应用"
   - 下载 JSON 文件
5. 把 JSON 文件发给我或放到项目目录
```

### 3. 提供平台账号信息

需要以下平台的登录凭证（后续安全存储）：

- [ ] Alpha派 账号密码
- [ ] Twitter 账号密码
- [ ] 久谦 (9k) 账号密码
- [ ] AI News (smol.ai) 账号密码

### 4. 提供详细关注点

可以选择：
- **方式A**：通过 Notion MCP 同步（推荐）
- **方式B**：直接给我一个文档/文字说明

需要了解的内容：
- 具体关注哪些 AI 公司/产品？
- 有哪些核心标的在跟踪？
- Twitter List 有哪些？关注哪些账号？
- Watchlist 有哪些股票？

### 5. 回答几个问题

- [ ] 每天什么时候跑？早上还是晚上？
- [ ] 需要总结多长时间的内容？24小时？
- [ ] LLM 总结用 Claude API 还是其他？（需要 API Key）

---

## 我（Claude）的开发计划

### 第一步：环境搭建
- 创建 Python 项目结构
- 安装依赖 (playwright, google-api-python-client, etc.)
- 配置文件模板

### 第二步：Gmail 接入 (最简单，先跑通)
- OAuth 认证流程
- 读取 Substack 邮件
- 提取正文内容
- 基础总结输出

### 第三步：逐个接入其他源
- Alpha派 → Twitter → 久谦 → AI News
- 每个源单独写 Playwright 脚本
- 处理登录态保持

### 第四步：智能功能
- 集成 Notion 关注点
- 实现记忆系统
- 认知变化检测

---

## 当前状态

```
[等待用户输入]

下一步：请先完成上面的 1-5 项准备工作，
        或者告诉我你想先从哪个部分开始。
```

---

## 问题 & 阻塞

| 问题 | 状态 | 说明 |
|---|---|---|
| Notion Token | ✅ 已完成 | MCP 已配置，页面已关联 |
| Google OAuth | 待获取 | 需要用户配置 |
| 平台凭证 | 待获取 | 需要用户提供 |
| 关注点详情 | ✅ 已完成 | 通过 Notion 页面同步 |
