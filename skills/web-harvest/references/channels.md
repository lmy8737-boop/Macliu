# web-harvest 各通道用法

2026-11-21 从 SKILL.md 移出，内容未改（仅把 `<your-skills-root>` 换成 `skills`、"线程"换成"会话"）。

## 使用 AnySearch

当任务需要实时搜索、找入口、批量搜索、垂直领域搜索或 URL 正文提取时，优先使用已注册的 `AnySearch MCP`：

- `search`: 普通搜索、实时信息、源头发现。
- `batch_search`: 多个独立查询并行搜索。
- `get_sub_domains`: finance、academic、health、security、social_media 等垂直领域搜索前置发现。
- `extract`: 已知 URL 的正文 Markdown 提取。

如果当前会话没有暴露 `mcp__anysearch__*` 工具、MCP 报错、网络失败或限流，再加载 `skills/anysearch/SKILL.md`，并使用其 `runtime.conf` 中的命令：

```bash
python3 skills/anysearch/scripts/anysearch_cli.py search "query" --max_results 5
python3 skills/anysearch/scripts/anysearch_cli.py batch_search --query "q1" --query "q2"
python3 skills/anysearch/scripts/anysearch_cli.py extract "https://example.com/page"
```

对于 finance、academic、travel、health、code、legal、security、business、social_media 等领域，先调用 `get_sub_domains`，再用返回的 `sub_domain` 和必填参数搜索。AnySearch 查询和 URL 会发送到 `https://api.anysearch.com`；不要把密码、个人隐私、未公开商业秘密等敏感内容放进查询。

## 金融数据例外

当用户要的是股票行情、K 线、财报、资金流、股东结构、分红、ETF、研报、指数或 A/H/美股结构化数据时，优先使用 `stock-data` skill。`web-harvest` 在这些任务中承担补充角色：

- 找公司公告、新闻、官网页面、交易所页面、监管文件入口。
- 抓取 `stock-data` 覆盖不到的网页表格或 PDF/HTML 来源。
- 需要登录态、动态页面、反爬或批量页面采集时，用 `web-access`/Scrapling 执行。
- 对金融结论做来源核验时，用 AnySearch 找一手来源，再用网页读取或 Scrapling 提取。

## 使用 web-access

当任务需要用户真实浏览器时，加载并遵循 `skills/web-access/SKILL.md`。如果该路径不可用，先查找 `web-access` skill。

运行前置检查：

```bash
node skills/web-access/scripts/check-deps.mjs
```

如果提示未连接远程调试，让用户在 Chrome 打开 `chrome://inspect/#remote-debugging`，或在 Edge 打开 `edge://inspect/#remote-debugging`，勾选 `Allow remote debugging for this browser instance`。

## 使用 Agent Reach

Agent Reach 是平台能力安装器和诊断层，不替代 `web-harvest` 的总路由，也不替代 AnySearch、stock-data、web-access 或 Scrapling。调用平台工具前：

```bash
agent-reach doctor --json
```

按返回的 `active_backend` 选择命令。当前基础渠道包括 Exa、Jina、YouTube、B站搜索、RSS、V2EX和GitHub CLI；涉及Cookie或登录态的平台不得自动导入浏览器凭证，必须由用户明确授权。

默认分工：

- AnySearch：中文/通用实时发现、批量搜索、垂直搜索和URL提取。
- Exa：英文技术、代码上下文和语义相似内容的补充召回。
- Agent Reach平台后端：视频、社区、RSS、GitHub等平台原生结构。
- web-access：真实浏览器交互与用户已登录页面。
- Scrapling：规模化、可恢复的网页采集。

## 使用 Scrapling

先检查环境：

```bash
python3 skills/web-harvest/scripts/check_stack.py
```

如未安装 Scrapling，在用户允许联网安装后执行：

```bash
python3 -m pip install --user "scrapling[all]"
scrapling install
```

单页验证示例：

```python
from scrapling.fetchers import Fetcher

page = Fetcher.get("https://example.com", impersonate="chrome")
print(page.css("title::text").get())
```

批量任务不要直接上大规模。先抓样本，再写 Spider，加并发、延迟、checkpoint 和导出。

## 组合策略

- 用 `web-access` 发现真实页面行为、登录态 URL、接口参数、站点内自然链接。
- 把已验证的公开 URL 模式、选择器、分页规则迁移到 Scrapling Spider 批量执行。
- 对必须使用登录态的资源，不要把 cookie/token 硬编码到脚本；优先在浏览器中完成读取或让用户提供授权方式。
- 对反机器人页面，不要无脑重试；记录状态码、页面提示、挑战类型、IP/账号风险，再决定是否继续。


## 一条重要的调试经验：不要相信"status: ok"

这条经验来自一次真实的全链路体检，值得沉淀成一般方法论：**诊断脚本的"已安装"检查，不等于"当前真的能用"**。

实测中发现过几类典型问题，模式都类似：

- 某个搜索通道的健康检查只确认了"账号已注册/配置文件存在"，从未真正验证过一次搜索请求确实返回了结果——直到真的执行一次端到端调用，才发现它其实从来没跑通过。
- 一个平台的登录态健康检查，测的是"公开接口是否可访问"，而公开接口不需要登录也能通过；这不能证明真正需要登录态的接口（比如查看需要登录才能看到的内容）也是通的——两者必须分开验证。
- 一个第三方浏览器自动化组件"已安装 Python 包"不等于它依赖的浏览器内核也已经下载好，直到实际渲染一个 JS 页面才会暴露出来。

**这次体检的方法论，建议作为通用习惯保留**：不轻信任何一处"status: ok"，逐条拿真实请求跑一遍，且要挑真正依赖该能力的调用去测（公开接口和需登录接口必须分开验证，健康检查脚本自带的探测项，很可能只测了最弱的那条路径，不能代表全部）。诊断脚本的静态检查只能证明"文件/配置存在"，不能证明"链路真的通"。
