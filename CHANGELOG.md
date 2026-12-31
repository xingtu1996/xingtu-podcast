# Changelog

## 2026-12-31
- 小红书封控与恢复补记：导入成功后 18:00 账号被平台以「账号存在安全风险」处置（资料重置、禁发布/评论/私信、历史内容不展示、流量与商业权益受限），账号本人 App 自助人脸认证后恢复，18:15 昵称与笔记可见。触发原因推测与云端节点委托自动化有关（未证实）。经验：国内平台批量自动化前评估风控、真人认证可解除、后续放缓节奏。详见 docs/小红书播客同步记录_2026-12-31.md「封控与恢复」节。
- 小红书运营与商业化调研入仓：播客定位为信任与搜索资产，图文笔记+搜索词为主力，商业化顺序为免费流量→千粉蒲公英商单→低价虚拟产品验证→1v1咨询。见 docs/小红书运营与商业化调研_2026-12-31.md。
- 小红书播客接入：账号「行途」合集「行途播客」15 集同步成功。GitHub Pages feed 被小红书拒绝（对照实验证明为域名/托管限制，非 feed 字段问题），改用喜马拉雅专辑 RSS 订阅导入。全过程见 docs/小红书播客同步记录_2026-12-31.md。
- feed.xml 完善标准字段：channel 补 atom:self/copyright/lastBuildDate/image/itunes:subtitle/summary/keywords/type；15 集补 link/author/itunes:author/duration/explicit/episodeType/image；修正 4 集 v2 enclosure length 与实际文件一致（此前仍为旧版长度），guid/pubDate/音频 URL 不变。
- feed.xml 补标准 RSS owner 邮箱字段 managingEditor/webMaster（xingtutech@gmail.com），与 itunes:owner 一致，供小红书等平台 RSS 认领校验。
- 平台巡检：5 平台 15 集已发布，喜马拉雅播放 530，小宇宙订阅 1。
- 运营手册、开源边界、播客运营 Agent、仓库矩阵入仓 PR #15-#18。
- vault 台账 Draft PR #42。

## 2026-12-30
- 75 集母版，免费 15 集分发小宇宙/喜马拉雅/Apple/Spotify/Pocket Casts，豆瓣喜马拉雅 RSS 提交，网易云未认领，微信听书申请，YouTube 频道建。
- 品牌统一行途技术，邮箱 Gmail，公开仓建仓 PR #1-#14，Pages 启用。
