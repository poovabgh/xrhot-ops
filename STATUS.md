# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-04 20:04 PST（例行 12:00 BJT 2026-12-05）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Sat, 05 Dec 2026 04:04:25 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Sat, 05 Dec 2026 04:04:25 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-05 12:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：VRChat、SadlyItsBradley。与上一轮（08:00 BJT 2026-12-05）most_recent 相同、未重拉：BigscreenVR（仍为自回复 2127493170095370391 store link）、XREAL_Global（仍为转发 @ChewbacaTeam 2128432642219819400）、RokidGlobal（仍为自回复 2128314713671131138，根帖已入库 AI glasses moment 2128142145504661910）、nathie（仍为对 @fourweekmba 的回复 2128991712580387135）、Dilmerv（仍为对 @javierdavalos 的生日回复 2128932289346523154）。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、getVITURE、pimaxofficial、Play_for_dream、magicleap、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- VRChat most_recent 2129021842446766390 为 Vket 2026 Winter 串的自回复（Visit this page to enter Virtual Market）。已拉时间线（since_id 2128958314398593241，exclude replies+retweets 后 result_count 2）。合成入库 1：根帖 Vket 2026 Winter is LIVE NOW in VRChat 2129021840655839497 + 自回复 2129021842446766390（https://vket.com/en/2026Winter/worlds）。conversation 检索无额外自回复。
- SadlyItsBradley most_recent 2129056860569206967 为转发 @LousikAEy pico space pro对比quest3（原帖 2128403899619090679），不入库。已拉时间线（since_id 2129001813923836007，exclude replies+retweets 后 result_count 1）。入库 1：Notable update to the OpenVR (SteamVR) SDK 2129023096208195756。conversation 检索仅根帖，无自回复。
- **official 100→100（+1/−1 cap）：** VRChat Vket 2026 Winter 2129021840655839497。丢掉最旧 1 条：MetaVR_Official 2123918298136158415 LSU vs Tennessee 180° sideline。
- **media-kol 100→100（+1/−1 cap）：** SadlyItsBradley OpenVR (SteamVR) SDK 2129023096208195756。丢掉最旧 1 条：Dilmerv 2123348430684586250 ideate/build/submit a VR/MR game with AI。
- top guid 抽查均在（official 现为 VRChat Vket 2026 Winter 2129021840655839497 / MetaVR_Official Georgia vs. Texas 8K VR 2129003242264891708 / getVITURE GTA 6 quote 2128985840114454989 / VRChat Alpine Winter Shop 2128958312104558936）；media-kol 现为 SadlyItsBradley OpenVR SDK 2129023096208195756 / 感谢视频 2129001813923836007 / Blender Spatial Preview 2128918561523687730 / 3D lifestyle 2128890211514122580）。
- 上一有变更档：2026-12-05 08:00 BJT official +6 / media-kol +3。00:00 BJT 与 20:00 BJT 2026-12-04 两轮无变更、未 commit。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-05 **16:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
