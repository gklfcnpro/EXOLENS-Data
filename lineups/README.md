# EXOLENS · 道具库

按地图独立更新。每个文件包含新加坡 Major 赛事教学样本与往期精选。仅供非商业研究与教学。出手、助跑起点和投掷方式由比赛轨迹估算，使用前请在游戏中复核。

|地图|新加坡 Major|往期精选|压缩大小|
|---|---:|---:|---:|
|[de_dust2](de_dust2.json.gz)|2423|726|1192 KiB|
|[de_ancient](de_ancient.json.gz)|1534|790|968 KiB|
|[de_inferno](de_inferno.json.gz)|1707|607|783 KiB|
|[de_cache](de_cache.json.gz)|1407|394|787 KiB|
|[de_mirage](de_mirage.json.gz)|2120|681|1067 KiB|
|[de_anubis](de_anubis.json.gz)|893|797|633 KiB|
|[de_nuke](de_nuke.json.gz)|586|740|627 KiB|

客户端先读取 [index.json](index.json)，再按当前地图的 SHA-256 校验和更新缓存。更新时请将变动地图的 gzip 文件与索引一起提交，保留 schema 1、地图名和比赛编号。其他地图及职业比赛 ZIP 可独立更新。
