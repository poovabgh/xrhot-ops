# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-07 04:06 PST（例行 20:00 BJT 2026-12-07）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Mon, 07 Dec 2026 12:06:10 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Sun, 06 Dec 2026 08:07:22 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-07 20:00 BJT

- 预检 18 账号；最新 id 高于上一轮 watermark 且本轮已拉时间线：XREAL_Global、pimaxofficial、SadlyItsBradley。与上一轮（16:00 BJT 2026-12-07）most_recent 相同、未重拉：BigscreenVR（仍为自回复 2127493170095370391 store link）、RokidGlobal（仍为自回复 2128314713671131138，根帖已入库）、VRChat（仍为 Vket 2026 Winter 自回复 2129021842446766390，已合成入库）、nathie（仍非原创，since_id 仅返回已合成自回复 2129308246607274144）、Dilmerv（仍为转发自己已筛掉的 Muse Charm 原帖 2129094391579152423）。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、getVITURE、Play_for_dream、magicleap、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- XREAL_Global most_recent 2129886664927682832 为转发 @XREALJapan（XREAL AURATHON 评审介绍）。已拉时间线（since_id 2127976647475314724，exclude replies+retweets 后 result_count 0）。无新原创，未入库。
- pimaxofficial most_recent 2129855808498282976 为原创帖（2026-12-07T08:29:30.000Z）：VR Forever Festival is live on Steam（Steam 上为期七天、200+ 精选 VR 游戏/试玩折扣）。已拉时间线（since_id 2128739694238216201，exclude replies+retweets 后 result_count 1）。XR 初筛留下，入库 1 条。
- SadlyItsBradley most_recent 2129882963122733535 为回复 @Spyfoxls（Which headset?）。已拉时间线（since_id 2129431248510861680，exclude replies+retweets 后 result_count 1），仅已于 08:00 BJT 2026-12-07 筛掉的博主生活/闲聊帖 2129720810193760268。未入库。
- **official 100→100（+1/−1 cap）：** pimaxofficial VR Forever Festival 2129855808498282976。丢掉最旧 1 条：BeatSaber 2124218919296659517 "Purr" by @azazalmeow。
- **media-kol 100 不变（+0）。**
- top guid 抽查均在（official 现为 pimaxofficial 2129855808498282976 / PICOXR_Dev Atlas/PICO Space Pro quote 2129463837795717125 / VRChat Vket 2026 Winter 2129021840655839497 / MetaVR_Official Georgia vs. Texas 8K VR 2129003242264891708）；media-kol 仍为 SadlyItsBradley 2129431248510861680 / nathie MGS VR 2129304878388216009。
- 上一有变更档：2026-12-06 16:00 BJT official +1 / media-kol +1（b354485）。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-08 **00:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
