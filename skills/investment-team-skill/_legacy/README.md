# _legacy（不加载）

旧版 Mattermost 群聊机器人、"偷懒排行"考核、日常交易自动化 SOP、MySQL 持仓库的遗留文件，2026-11-21 移入。
当前研究流程（LIGHT_COMMITTEE / FULL_7_AGENT、知识库写入）不读取本目录；agent 不得把这里的内容当现行指令。
仅当用户明确要求恢复旧的交易自动化流程时才查阅。

- roles/_chat_reply_protocol.md：Mattermost 群聊双区块输出格式（bot 形态）
- references/accountability.md：角色考核与偷懒排行
- references/team_sop.md：旧日常交易 SOP
- scripts/router/review_router.py：基于 sqlite 的偷懒排行榜
- templates/mysql_schema.sql：远程 MySQL 持仓库建表
