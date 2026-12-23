# EXOLENS · 职业训练库

41 张比赛地图，885 回合，64 Hz。仅供非商业研究与教学。

[七队比赛复盘与逐图成绩](teams-2026.md) · [道具教学包](lineups/) · [职业包目录](catalog.json)

本次新增 21 张比赛地图、450 回合和 4,215 条教学投掷。EXOLENS 2.6.0 起可在「道具库 → 往期精选」按图同步，在「职业参考」下载对应比赛。

| 地图 | 场次 | 目录 |
| --- | ---: | --- |
| Ancient | 4 | [de_ancient](maps/de_ancient) |
| Anubis | 4 | [de_anubis](maps/de_anubis) |
| Cache | 5 | [de_cache](maps/de_cache) |
| Dust II | 7 | [de_dust2](maps/de_dust2) |
| Inferno | 8 | [de_inferno](maps/de_inferno) |
| Mirage | 6 | [de_mirage](maps/de_mirage) |
| Nuke | 7 | [de_nuke](maps/de_nuke) |

## 如何同步

EXOLENS 2.3 及以上版本可在「职业参考」中选择「一键同步全部」，也可以按地图、选手或比赛单独下载。客户端只读访问公开目录，无需 GitHub 账号、令牌或 GitHub CLI。已经缓存且版本相同的文件会跳过。程序安装包不包含比赛录像。

## 文件约定

- [catalog.json](catalog.json) 给出版本、地图、赛事、HLTV 编号、选手、回合数、文件大小及 SHA-256。main 是发布分支。
- 每场单独一个 ZIP。meta.json 是可检索元信息，match.json.gz 包含统计、事件及低频坐标，0.json.gz 起的分回合文件提供逐 tick 轨迹。标签在同一版本内唯一。
- 客户端仅下载选中的数据包，完整校验后缓存。个人录像、鼠标记录、报告、令牌及游戏资产均不上传。这里没有原始录像或模型权重。
- 更新时用 EXOLENS 源码中的 tools/pack.py 对已转换的轨迹重新打包，将数据包、目录及说明放进同一个提交。已下载用户点击「检查更新」后选择同步差异。

## 来源和限制

39 场由 [CS2 S-Tier Demos](https://github.com/weyoung-open-lab/cs2-s-tier-demos) 的逐 tick 数据和事件重编。原始转换来自 zhangx1ang 在 Kaggle 发布的数据集，比赛录像来自 HLTV.org，赛事元数据来自 [Liquipedia](https://liquipedia.net/counterstrike/)（[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)）。整理后的赛事元数据沿用该许可。遵守[上游使用条款](https://github.com/weyoung-open-lab/cs2-s-tier-demos/blob/main/TERMS.md)，限非商业研究与教学，勿用于选手公开职业活动之外的识别或联系。部分场次缺少真实受闪时长、蹲姿和完整背包记录，火焰范围、投掷物落点和姿态可能为估算。

另两场来自 [Awpy fixtures](https://github.com/pnxenopoulos/awpy-fixtures/blob/main/manifest.json)，B8 对 Vitality（2394170）和 9z 对 PARIVISION（2395492），由 demoinfocs-golang v5.3.0 提取。数据仅供复盘，项目与 Valve、HLTV、队伍或选手无隶属关系。
