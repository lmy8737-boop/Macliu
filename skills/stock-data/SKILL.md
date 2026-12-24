---
name: stock-data
description: 全市场结构化股票数据 Skill（A股+港股+美股，台日韩欧等用 Yahoo 后缀）。行情、K线/前复权、估值历史、财报、SEC XBRL、公告、研报、资金流、龙虎榜、两融、解禁/分红、板块、期权、机构持仓、技术指标，以及量化批量数据湖。结构化金融数据优先用本 skill；网页搜索与抓取交给 web-harvest。
origin: custom
version: 5.9.1
updated: 2026-11-21
---

# Stock Data

Use this skill as the first choice for structured market and financial data across A股、港股、美股. It is a data router plus executable tooling, not a generic web-search skill.

## Quick Start

Prefer the bundled runtime entry for repeatable queries. On first use it creates the
skill-local `.venv` from `requirements-runtime.txt`; later calls reuse it:

```bash
python3 scripts/run_stock_data.py quote 600519 00700 AAPL
python3 scripts/run_stock_data.py kline AAPL --period 6mo --interval 1d
python3 scripts/run_stock_data.py akline 600519 --count 250      # 前复权日K (A股腾讯 fqkline, 港股 Yahoo 自算)
python3 scripts/run_stock_data.py longhubang --date 2026-09-03   # 全市场龙虎榜 (东财 datacenter)
python3 scripts/run_stock_data.py longhubang --code 002475 --days 30  # 个股上榜记录+席位
python3 scripts/run_stock_data.py margin 600519 --days 30        # 个股融资融券日级明细
python3 scripts/run_stock_data.py marketmargin --days 20         # 全A两融余额历史(沪深北合计)
python3 scripts/run_stock_data.py chip 600519 --start 2025-01-01 # 筹码分布(获利比例/成本区间/峰值价)
python3 scripts/run_stock_data.py search "英伟达"                 # 腾讯 smartbox 全球代码搜索
python3 scripts/run_stock_data.py swindustry --code 000001 --asof 2016-01-01  # 当时申万行业(消除前视偏差)
python3 scripts/run_stock_data.py valuation 600519 --start 2016-01-01  # PE/PB/PS/PCF历史(baostock,不支持北交所)
python3 scripts/run_stock_data.py basic 600519                    # 上市/退市日期与状态
python3 scripts/run_stock_data.py newsflash --count 20           # 全市场实时快讯(东财)
python3 scripts/run_stock_data.py corpaction 600519 --type lockup
python3 scripts/run_stock_data.py announcements 600519 --count 20
python3 scripts/run_stock_data.py holders AAPL                   # 机构持仓(仅美股/港股)
python3 scripts/run_stock_data.py fundflow 600519
python3 scripts/run_stock_data.py boardrank --kind concept
python3 scripts/run_stock_data.py hotstocks
python3 scripts/run_stock_data.py indicator 600519 --type macd
python3 scripts/run_stock_data.py options AAPL
python3 scripts/run_stock_data.py reports 600519
python3 scripts/run_stock_data.py sec AAPL --metrics Revenues NetIncomeLoss EarningsPerShareDiluted
python3 scripts/run_stock_data.py healthcheck
# —— v5.8 量化数据湖（详见 references/cli-notes.md「⑩」）——
python3 scripts/run_stock_data.py lake                            # 数据湖盘点：已下载/缺口/日期范围
python3 scripts/run_stock_data.py bulk --kind 5m --workers 4      # baostock 批量 5分钟线(不复权, 可断点续传)
python3 scripts/run_stock_data.py bulk --kind daily --workers 4   # 日线 + 复权因子
python3 scripts/run_stock_data.py thsdump daily-k                 # 同花顺全市场10年日K：默认只查大小不下载
python3 scripts/run_stock_data.py thsdump daily-k --confirm-download
python3 scripts/run_stock_data.py ths /api/meta/tickers/search --param q=600519 --param limit=1
```

Use inline snippets from references only when the CLI does not cover the request.

## Routing

- **Realtime quotes / valuation snapshot**: use `scripts/run_stock_data.py quote`. `status` / `acquisition_status` only means a quote was acquired; use `freshness_status` and `t0_eligible` separately for timeliness.
- **K-line / technical indicator input**: use `scripts/run_stock_data.py kline`; `--count N` means at most the latest N valid, date-sorted bars after invalid-row removal and date de-duplication. For advanced indicators read `references/a-stock-data-v5-full.md` section `Layer 10.1`.
- **A股 research data**: use Tencent, Eastmoney datacenter/reportapi, 同花顺, 巨潮, mootdx patterns in `references/a-stock-data-v5-full.md`.
- **A股/港股 K线（前复权）**: `akline <code>`（A股腾讯 fqkline，港股 Yahoo + 现金分红自算；失败降级东财 + baostock 复权因子，结果带 `fallback_from` / `adjustment_method`）。**价差法与比例法的数字不能混用，算长窗口收益用比例法**；港股实物分派/供股、A股增发不调整。细节与已知坑见 `references/cli-notes.md`「akline 复权口径」。
- **龙虎榜（全市场 / 个股）**: use `scripts/run_stock_data.py longhubang`（东财 datacenter-web `RPT_DAILYBILLBOARD_DETAILSNEW` + 席位 `RPT_BILLBOARD_DAILYDETAILSBUY/SELL`）。
- **个股融资融券日级明细**: use `scripts/run_stock_data.py margin`（东财 datacenter-web `RPTA_WEB_RZRQ_GGMX`）。
- **A股市资金流 / 多股指标对比 / 个股资讯聚合**: TDX MCP 可用时优先补位（见下方优先级第 6 条），不可用回退东财/Tencent。
- **港股 / 美股 deep data**: use Yahoo, Eastmoney GMAININDICATOR, SEC, options and institutional holder patterns in `references/global-stock-data.md` or `references/a-stock-data-v5-full.md`.
- **SEC official data**: use `scripts/run_stock_data.py sec` first; read `references/a-stock-data-v5-full.md` section `10.8` if more fields are needed.
- **Options chain**: use Yahoo options reference; applies to US stocks only.
- **量化研究批量数据 / 数据湖 / 5分钟线 / 复权因子 / 同花顺全市场日K / 历史成分 / 数据源分工**: read `references/cli-notes.md` section `⑩`; use `bulk` / `thsdump` / `ths` / `lake`. 历史时点指数成分本 CLI 不提供，需自备数据源（见 ⑩）。
- **Unknown source discovery, news article extraction, login pages, dynamic crawling**: route to `web-harvest`, then return here for structured market/financial data.

## Market Normalization Rules

The CLI normalizes common inputs:

- A股: `600519`, `600519.SH`, `SH600519`, `000001.SZ`
- 港股: `00700`, `700`, `0700.HK`, `HK00700`
- 美股: `AAPL`, `NVDA`, `BRK.B`
- Indices: Yahoo symbols such as `^GSPC`, `^HSI`
- 其他市场（v5.9.1，走 Yahoo，需显式后缀）：台股 `2330.TW` / `.TWO`、日股 `8035.T`、韩股 `000660.KS` / `.KQ`，以及 `.L` `.DE` `.PA` `.AS` `.SW` `.TO` `.AX` `.SI`。支持 `quote` / `kline` / `indicator` / `holders`；不支持 akline、资金流、龙虎榜等 A/H 专属命令。**纯数字 `2330` 仍按港股 02330 处理，查台积电台股必须写 `2330.TW`**

Important: pure numeric Hong Kong tickers are ambiguous with A股 codes. The CLI treats 1-5 digit numeric inputs as 港股 only when they are not 6-digit A股 codes; `00700` and `700` therefore route to 港股 correctly.

## Quote And K-Line Contracts

- Quote keeps source `market_at` and collection `retrieved_at` distinct. Tencent's A/H wall-clock field is localized with the corresponding IANA timezone; Tencent US remains `unknown` because that field's timezone is not verified. Yahoo `regularMarketTime` is handled as a Unix epoch and retained separately as `market_time`.
- Freshness values are `fresh`, `latest_close`, `stale`, `future`, or `unknown`. Automatic T0 eligibility requires a verifiable timezone and an exact exchange mapping backed by the pinned `exchange_calendars` runtime. The requested date window must also fall inside that calendar instance's advertised `first_session`/`last_session` coverage; uncovered dates fail closed as `unknown` and never count as holidays. Shanghai (`XSHG`), Hong Kong (`XHKG`), NYSE (`XNYS`), and Nasdaq (`XNAS`) are mapped separately. Shenzhen, Beijing, unknown Yahoo exchange codes, and Tencent US wall-clock timestamps remain `unknown`; no weekday-only or synonymous-exchange fallback is allowed.
- Top-level quote `as_of` is emitted only when calendar-certified quotes belong to one market. Mixed markets remain separated in `as_of_by_market`; their timestamps are never compared as strings to manufacture one global time.
- K-line `count` must be a positive integer and limits output to at most N valid bars. Output includes `requested_count`, `source_returned_count`, `source_valid_count`, `available_valid_count`, `returned_count`, invalid/duplicate counts, and `source_order`; the Tencent request parameter and exact response key are preserved. A/H minute K-lines remain rejected before any request.

The standard quote route uses Tencent for A/H and Yahoo for US so a verified Yahoo epoch,
timezone, and exact US exchange can reach calendar certification. If Yahoo fails, Tencent US
remains an acquisition fallback but its freshness stays `unknown`. To temporarily roll back
to the prior interpreter behavior without removing the isolated runtime, set
`STOCK_DATA_USE_SYSTEM_PYTHON=1` when invoking `scripts/run_stock_data.py`; missing calendar
support then fails closed instead of certifying a quote.

## Data Source Priority

### A股

1. Tencent quote API: realtime price, PE/PB, market cap, turnover, limit up/down.
2. Eastmoney datacenter/push2/reportapi: reports, 龙虎榜, 解禁, 两融, 大宗交易, 股东户数, 分红, funds flow, sectors.
3. 巨潮 cninfo: official announcements.
4. 同花顺 / 百度股市通: thematic reason tags, northbound realtime cache, concepts, K-line with MA.
5. mootdx: K-line, L2-like quote, F10 and finance snapshot when TCP access is available.
6. 通达信 MCP（connector/专家会话暴露时可用，仅作为补充源）: `tdx_indicator_select`（估值/财务指标，支持多股对比）、`tdx_screener`（主力净流入/DDX 资金流）、`tdx_quotes`（盘口）、`tdx_kline`（K线）、`wenda_news_query` / `wenda_notice_query`（个股资讯与公告聚合）。定位：指标对比、资金流、资讯聚合上补 1-5 的缺口。未暴露或调用失败时按降级惯例走 1-5，如实记录不可用原因，不得声称"数据不存在"。

### 港股

1. Tencent `hk` quote API for realtime quote and valuation fields.
2. Yahoo Finance for K-line, financials, key stats and indices.
3. Eastmoney `116.xxxxx` as quote/fundamental fallback.

### 美股

1. Yahoo Finance for K-line, key stats, financials, analyst estimates, options and indices.
2. SEC EDGAR for official filings and XBRL.
3. Tencent/Eastmoney as quote fallbacks.

## References

- `references/cli-notes.md`: 各命令接口来源、实测记录、已修复断点、量化数据湖（⑩）、不接入清单（原 SKILL.md 后半部分）。
- `references/a-stock-data-v5-full.md`: full original endpoint cookbook and known pitfalls.
- `references/global-stock-data.md`: imported 美股/港股 deep-data cookbook.

Load only the relevant reference section for the user request. Do not load both large references unless the task explicitly spans A股 and 美/港 deep data.

## Reliability Rules

- Always report source and timestamp/market-delay assumptions for price-sensitive answers.
- For investment conclusions, separate official filings/announcements, market data, sell-side research, and model estimates.
- If one source fails, try the next source in the priority list before saying data is unavailable.
- For stale or high-stakes data, run `healthcheck` or a minimal live query before relying on the endpoint.
- Do not expose API keys. 同花顺 fuyao（`ths`/`thsdump`）与 iwencai 需要 key；key 只从环境变量或 `~/.config/quant/fuyao.env` 读取，不得在对话、日志、代码中出现；其余内置端点为零鉴权公开 API。
- 批量下载（`bulk`）与大文件下载（`thsdump --confirm-download`）属于长耗时/写盘动作：先向用户说明来源、体积与耗时再执行；下载数据一律进数据湖，不进知识库目录。
