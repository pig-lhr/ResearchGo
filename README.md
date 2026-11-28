# ResearchGo
科研选题、计划、文献、笔记和实验记录放在一个页面里完成。直接打开 index.html 就能用，选题、检索和记录都在浏览器里完成，不依赖本机后端。

功能

侧边栏有五个模块。

选题辅助。 填写研究领域、截止日期和研究兴趣后，页面会检索相关文献，并生成三条选题：方法改进、应用落地、问题发现。每条选题给出创新性、可行性、应用价值三项分数，以及加权后的匹配度（权重依次为 0.45、0.30、0.25）。点击一条选题，会按截止日期拆成计划任务。

计划看板。 任务分在待办、进行中、已完成、阻塞四列。可以改状态，查看完成数、进行中、阻塞和平均进度，并导出 Markdown。

文献检索。 先请求 OpenAlex。当前网络连不上、超时，或该公网 IP 的每日免费额度用完时，自动改查 Crossref。结果包含标题、作者、期刊、年份、摘要、被引次数，可复制 GB/T 7714 引用、收藏，或把关键词带回选题页。

研究笔记。 类型为灵感、文献笔记、会议记录、其他。可以关联选题或文献标题，并按标题、内容、关联搜索。

实验记录。 按目的、方法、结果、结论记录，状态为进行中、成功或失败，可导出实验报告 Markdown。

本地打开

用浏览器打开本目录的 index.html。检索需要能访问 OpenAlex 或 Crossref。

计划、收藏、笔记和实验记录保存在当前浏览器的 localStorage 中，键名分别是 researchgo-plan、researchgo-fav-papers、researchgo-notes、researchgo-experiments。换浏览器或清除站点数据后，这些内容不会保留，也不会自动同步到其他设备。

主要接口

方法	路径	说明
POST	/api/generate-topic	调用模型生成 3 个选题

GET	/api/history	选题历史

POST	/api/plans/generate	生成计划

GET	/api/plans	计划列表

GET	/api/plans/{plan_id}/tasks	计划下的任务

PATCH	/api/tasks/{task_id}/status	更新任务状态

POST	/api/literature/search	服务端检索 OpenAlex 并写入数据库

GET	/api/papers	已保存的文献

GET	/api/directions	研究方向

GET	/health	健康检查
