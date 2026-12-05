# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-04 16:09 PST（例行 08:00 BJT 2026-12-05）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Sat, 05 Dec 2026 00:09:12 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Sat, 05 Dec 2026 00:09:12 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-05 08:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：MetaVR_Official、getVITURE、VRChat、nathie、Dilmerv、SadlyItsBradley。与上一轮（00:00 BJT 2026-12-05）most_recent 相同、未重拉：BigscreenVR（仍为自回复 2127493170095370391 store link）、XREAL_Global（仍为转发 @ChewbacaTeam 2128432642219819400）、RokidGlobal（仍为自回复 2128314713671131138，根帖已入库 AI glasses moment 2128142145504661910）。equal-watermark 跳过：MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、pimaxofficial、Play_for_dream、magicleap、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- MetaVR_Official most_recent 2129003242264891708 为原帖 Georgia vs. Texas 8K 180° VR（Quest 3 / 3S）。已拉时间线（since_id 2127815751189090418，exclude replies+retweets 后 result_count 2）。conversation 检索（from:MetaVR_Official conversation_id:2129003242264891708 与 2128921158506659981）均仅根帖，无自回复。入库 2：Georgia vs. Texas 8K VR 2129003242264891708、Hot Dogs, Horseshoes & Hand Grenades 2 2128921158506659981。
- getVITURE most_recent 2128985840114454989 为引用 @BenGeskin 的原帖（GTA 6 / VITURE）。已拉时间线（since_id 2128589455963345218，exclude replies+retweets 后 result_count 2）。conversation 检索仅各根帖，无自回复。入库 2：GTA 6 quote 2128985840114454989、Game Informer 2026 Holiday Gift Guide / VITURE Pro 2 2128927869695086951。
- VRChat most_recent 2128958314398593241 为 Alpine Winter Vacation Shop 更新串的自回复。已拉时间线（since_id 2128628669438365929，exclude replies+retweets 后 result_count 5）。合成入库 2：Shop 更新根帖 2128958312104558936 + 自回复 2128958314398593241；Hatsune Miku PLAYBACK LIVE 根帖 2128913600177746295 + 自回复 Bundle 在售 2128913601742168194。另有自回复 2128628672857010598（已入库 Dec 3 Dev Update 2128628669438365929 的串），不作为新条目、不改已发出条目。conversation 检索无额外自回复。
- nathie most_recent 2128991712580387135 为对 @fourweekmba 的回复（They were sent to us on loan…），since_id 2128489299050115345 exclude replies+retweets 后 result_count 0，不入库。
- Dilmerv most_recent 2128932289346523154 为对 @javierdavalos 的生日回复，不入库。since_id 2127801876708032735 exclude replies+retweets 后 result_count 3，仍为已丢弃的 Muse Charm 签收 2128186378030866436 + 下单根帖 2127824947976540564 + 自回复 2127828583662121260（non-XR，2026-12-02 08:00 BJT 已筛），本次仍不入库。
- SadlyItsBradley most_recent 2129001813923836007 为原帖（感谢最新视频 / 后续包括圣诞集）。已拉时间线（since_id 2128646650167975985，exclude replies+retweets 后 result_count 5）。入库 3：感谢视频 2129001813923836007、Forked Blender / Spatial Preview Frameworks AR/VR 2128918561523687730、headset lifestyle 3D YouTube 2128890211514122580。丢掉：vocal fry / 录音闲聊 2128928420352721388（博主生活）。自回复 2128891562461409767（已入库 3D video / Get your HMD ready 2128646650167975985 的串）不作为新条目、不改已发出条目。conversation 检索（感谢视频 / Blender / 3D lifestyle 根帖）无自回复，仅有回复他人。
- **official 100→100（+6/−6 cap）：** MetaVR_Official Georgia vs. Texas 8K VR 2129003242264891708 / getVITURE GTA 6 quote 2128985840114454989 / VRChat Alpine Winter Shop 2128958312104558936 / getVITURE Game Informer VITURE Pro 2 2128927869695086951 / MetaVR_Official H3VR 2 2128921158506659981 / VRChat Hatsune Miku PLAYBACK LIVE 2128913600177746295。丢掉最旧 6 条：MetaVRDevs 2123899966762668519 At Unite Tokyo… / BeatSaber 2123847813150691377 "Signal Jammer" / MetaVRDevs 2123846165892583875 More November updates / pimaxofficial 2123716020217225505 한국 전시회 1일 차 / VRChat 2123549256321781884 Nov 19 Dev Update / BeatSaber 2123521746145866088 Billie Eilish, front row.
- **media-kol 100→100（+3/−3 cap）：** SadlyItsBradley 感谢最新视频 2129001813923836007 / Blender Spatial Preview 2128918561523687730 / 3D lifestyle YouTube 2128890211514122580。丢掉最旧 3 条：Dilmerv 2123319106656989445 Meta VR Start submissions / SadlyItsBradley 2123281801817051516 gaussian splat alignment debugger / Dilmerv 2123277400771567792 @targostories Emmy。
- top guid 抽查均在（official 现为 MetaVR_Official Georgia vs. Texas 8K VR 2129003242264891708 / getVITURE GTA 6 quote 2128985840114454989 / VRChat Alpine Winter Shop 2128958312104558936 / getVITURE Game Informer 2128927869695086951）；media-kol 现为 SadlyItsBradley 感谢视频 2129001813923836007 / Blender Spatial Preview 2128918561523687730 / 3D lifestyle 2128890211514122580 / 已有 3D video HMD 2128646650167975985）。
- 上一有变更档：2026-12-04 16:00 BJT official +1（pimaxofficial Pimax Explained #01 PPD）。00:00 BJT 与 20:00 BJT 2026-12-04 两轮无变更、未 commit。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-05 **12:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
