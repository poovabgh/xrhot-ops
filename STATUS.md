# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-05 08:05 PST（例行 00:00 BJT 2026-12-06）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Sat, 05 Dec 2026 04:04:25 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Sat, 05 Dec 2026 16:05:13 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-06 00:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：SadlyItsBradley、nathie、Dilmerv。与上一轮（20:00 BJT 2026-12-05）most_recent 相同、未重拉：BigscreenVR（仍为自回复 2127493170095370391 store link）、XREAL_Global（仍为转发 @ChewbacaTeam 2128432642219819400）、RokidGlobal（仍为自回复 2128314713671131138，根帖已入库 AI glasses moment 2128142145504661910）、VRChat（仍为 Vket 2026 Winter 自回复 2129021842446766390，已合成入库）。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、getVITURE、pimaxofficial、Play_for_dream、magicleap、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- SadlyItsBradley most_recent 2129210120358040019 为转发 @EOZ_VR EOZ VR Gloves 预售（原帖 2129194625609183437），不入库。已拉时间线（since_id 2129023096208195756，exclude replies+retweets 后 result_count 0）。
- nathie most_recent 2129204642844492234 为原创引用帖。已拉时间线（since_id 2128489299050115345，exclude replies+retweets 后 result_count 1）。入库 1：Looks like the VR mod hype has caught Kojima's eye. 2129204642844492234（引用 @HIDEO_KOJIMA_EN 2128860091311132998，被引帖无文字仅视频）。conversation 检索仅根帖，无自回复。
- Dilmerv most_recent 2129146950603915403 为对 @_JoshuaTimothy / @Muse 的回复（Muse Charm 设置串 2129084757376163893），不入库。已拉时间线（since_id 2127801876708032735，exclude replies+retweets 后 result_count 6）。仍为此前已按非 XR 丢弃的 6 条 Muse Charm 原创：pairing animations 2129109702923657396 / first impressions 2129094391579152423 / setup UI/UX 2129084757376163893 / arrived 2128186378030866436 / shipping Thursday 2127828583662121260 / Just ordered 2127824947976540564。无新原创。
- **official 100 不变（+0）。**
- **media-kol 100→100（+1/−1 cap）：** nathie Kojima VR mod quote 2129204642844492234。丢掉最旧 1 条：SadlyItsBradley 2123467399664107864 game decomps/recomps。
- top guid 抽查均在（official 仍为 VRChat Vket 2026 Winter 2129021840655839497 / MetaVR_Official Georgia vs. Texas 8K VR 2129003242264891708 / getVITURE GTA 6 quote 2128985840114454989 / VRChat Alpine Winter Shop 2128958312104558936）；media-kol 现为 nathie Kojima VR mod 2129204642844492234 / SadlyItsBradley OpenVR SDK 2129023096208195756 / 感谢视频 2129001813923836007 / Blender Spatial Preview 2128918561523687730）。
- 上一有变更档：2026-12-05 12:00 BJT official +1 / media-kol +1（28acb65）。16:00 BJT 与 20:00 BJT 2026-12-05 两轮无变更、未 commit。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-06 **08:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
