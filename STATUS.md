# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-07 16:17 PST（例行 08:00 BJT 2026-12-08）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Tue, 08 Dec 2026 00:17:23 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Tue, 08 Dec 2026 00:17:23 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-08 08:00 BJT

- 预检 18 账号；最新 id 高于上一轮（00:00 BJT 2026-12-08）watermark 且本轮已拉时间线：getVITURE、BeatSaber、nathie、Dilmerv、SadlyItsBradley。与上一轮 most_recent 相同、未重拉：BigscreenVR（仍为自回复 2127493170095370391）、XREAL_Global（仍为转发 2129886664927682832）、RokidGlobal（仍为自回复 2128314713671131138，根帖已入库）、VRChat（仍为自回复 2129021842446766390，已合成入库）。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、pimaxofficial、Play_for_dream、magicleap、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- getVITURE most_recent 2130065668175519876 为回复 @HelveticVault（Yes! It's completely plug-and-play!）。已拉时间线（since_id 2128985840114454989，exclude replies+retweets 后 result_count 1）：原创 2129984288741372388（2026-12-07T17:00:02.000Z）VITURE x Cyberpunk Edgerunners Drop 02 / Luma Cyber XR。XR 初筛留下，入库 1 条。
- BeatSaber most_recent 2129994410825830764 为原创帖（2026-12-07T17:40:15.000Z）：Rock Mixtape 2: Heavy Hitters drops DECEMBER 9。已拉时间线（since_id 2127866912587600199，exclude replies+retweets 后 result_count 1）。XR 内容（Beat Saber 曲包），初筛留下，入库 1 条。
- nathie most_recent 2130052508165001515 为原创帖（2026-12-07T21:31:07.000Z）：So, quick poll: what VR games are you playing these days?（投票选项 Modded VR Games / Native VR Games，正文未另附选项）。已拉时间线（since_id 2129304878388216009，exclude replies+retweets 后 result_count 2），另一条为已合成自回复 2129308246607274144。XR 初筛留下，入库 1 条。
- Dilmerv most_recent 2130010786403889248 为回复 @StarKeeperVR（Wish you the best my friend!）。已拉时间线（since_id 2127801876708032735，exclude replies+retweets 后 result_count 7）：新原创 2129974989264941176（2026-12-07T16:23:05.000Z）Meta VR Start Developer Competition 即将公布获奖者，XR 初筛留下，入库 1 条；其余 6 条为已筛掉的 Muse Charm 非 XR 原帖/自回复，未入库。
- SadlyItsBradley most_recent 2130055997532328129 为转发 @devtom7（GTA VI in mixed reality）。已拉时间线（since_id 2129431248510861680，exclude replies+retweets 后 result_count 1），仅已于 08:00 BJT 2026-12-07 筛掉的博主生活/闲聊帖 2129720810193760268。未入库。
- **official 100→100（+2/−2 cap）：** BeatSaber Rock Mixtape 2 2129994410825830764；getVITURE VITURE x Cyberpunk Drop 02 2129984288741372388。丢掉最旧 2 条：RokidGlobal 2124518275514310957 Prefer to shop on Amazon?；VRChat 2124249109003747407 Early on November 21 JST…
- **media-kol 100→100（+2/−2 cap）：** nathie VR games poll 2130052508165001515；Dilmerv Meta VR Start winners soon 2129974989264941176。丢掉最旧 2 条：SadlyItsBradley 2123832203306221870 Step two is complete!；SadlyItsBradley 2123534916025511973 Very impressed by all the Meta Start Competition submissions…
- top guid 抽查：official 现为 BeatSaber 2129994410825830764 / getVITURE 2129984288741372388 / pimaxofficial VR Forever Festival 2129855808498282976；media-kol 现为 nathie 2130052508165001515 / Dilmerv 2129974989264941176 / SadlyItsBradley 2129431248510861680。
- 上一有变更档：2026-12-07 20:00 BJT official +1（1837ab1）。00:00 BJT 2026-12-08 无变更、未 commit。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-08 **12:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
