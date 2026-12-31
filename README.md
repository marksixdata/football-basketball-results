# 足球篮球赛果数据集 / Football & Basketball Match Results Dataset

由 [竞比分](https://jingbifen.net) 整理发布：足球与篮球已完场比赛的事实赛果数据，含中文队名对照，适合数据分析、模型研究与可视化练习。

A dataset of completed football (soccer) and basketball match results, compiled and published by [Jingbifen](https://jingbifen.net), with Chinese team-name mappings. Suitable for data analysis, modelling research and visualisation practice.

## 文件 / Files

| 文件 File | 内容 Content | 行数 Rows |
|---|---|---|
| `football-results.csv` | 足球赛果 Football results | 3,196 |
| `basketball-results.csv` | 篮球赛果 Basketball results | 640 |
| `lottery-draw-results.csv` | 16彩种开奖结果 Lottery draw results (16 lotteries) | 1,587 |

## 覆盖范围 / Coverage

- 足球 Football：2025-04-02 至 2026-12-31，50 个联赛/杯赛（欧冠、欧联、亚冠二级联赛、南美解放者杯、五大联赛等）。
- 篮球 Basketball：2026-09-19 至 2026-12-30，4 个联赛（NBA、欧洲篮球联赛、德国篮球联赛、澳大利亚篮球联赛）。
- 仅收录已完场比赛；比分字段完整无缺失，半场比分个别场次缺失时留空。
- 开奖 Lottery draws：16 个彩种（双色球、大乐透、福彩3D、排列3、排列5、7星彩、七乐彩、快乐8、浙江20选5、浙江6+1、黑龙江6+1、江苏7位数、福建36选7、福建22选5、福建31选7、河南4+1），共 1,587 期；全国彩种近 100–249 期，地方彩种按源头可查期数（10–100 期），最新一期至 2026-12-30。

## 字段说明 / Fields

| 字段 Field | 说明 Description |
|---|---|
| `date` | 比赛日期（北京时间）Match date (Asia/Shanghai) |
| `kickoff_time` | 开球/开赛时间（北京时间）Kickoff time (Asia/Shanghai) |
| `league` | 联赛/杯赛名称 Competition name |
| `home_team` | 主队（英文原名）Home team (original name) |
| `away_team` | 客队（英文原名）Away team (original name) |
| `home_team_cn` | 主队中文名 Home team (Chinese) |
| `away_team_cn` | 客队中文名 Away team (Chinese) |
| `home_score` | 主队全场比分 Home full-time score |
| `away_score` | 客队全场比分 Away full-time score |
| `home_ht_score` | 主队半场比分 Home half-time score |
| `away_ht_score` | 客队半场比分 Away half-time score |

开奖文件字段 Lottery file fields：`lottery_code` 彩种代码、`lottery_name` 彩种名、`issue_no` 期号、`draw_date` 开奖日期、`numbers` 开奖号码（空格分隔，特殊号排最后，如双色球蓝球、大乐透后区）。

## 更新频率 / Update frequency

每日更新：竞比分每日同步赛果后导出增量，数据集随之更新（Kaggle/Zenodo 按周同步版本）。实时比分、赛程与积分榜见 [jingbifen.net](https://jingbifen.net)。

Updated daily as new results are compiled (Kaggle/Zenodo versions synced weekly). For live scores, fixtures and standings, see [jingbifen.net](https://jingbifen.net).

## 数据来源 / Data sources

本数据集由竞比分自采整理：赛果为公开比赛事实数据（对阵、日期、比分），经本站同步、队名中英对照翻译与清洗后发布。不含任何第三方专有统计数据（如 xG）、不含队徽图片与球员照片。

Compiled by Jingbifen from publicly reported match facts (fixtures, dates, scores), with bilingual team-name mapping and cleaning by Jingbifen. Contains no proprietary third-party statistics (e.g. xG), no club crests and no player photos.

## 许可 / Licence

事实数据以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 发布。使用时请署名：**数据来源：竞比分 jingbifen.net**，并保留链接 https://jingbifen.net。

Released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please attribute: **Data: Jingbifen (jingbifen.net)** with a link to https://jingbifen.net.

## 引用 / Citation

> 竞比分足球篮球赛果数据集. Jingbifen, 2026. https://jingbifen.net

## 版本 / Version

v1，2026-12-03 首发；2026-12-31 更新至 3,196 场足球 + 640 场篮球，新增 16 彩种开奖 1,587 期，每日自动更新。

Source: https://jingbifen.net
