# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-11-30 20:07 PST（例行 12:00 BJT 2026-12-01）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Tue, 01 Dec 2026 04:06:24 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Tue, 01 Dec 2026 00:05:37 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-01 12:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：XREAL_Global、pimaxofficial、Dilmerv、SadlyItsBradley。与上一轮 most_recent 相同、未重拉：MetaVR_Official（仍为回复 2127439374685966662 @VRCatalans We love the way you think.）、BigscreenVR（仍为自回复 2127493170095370391 store link）、ARealityEvent（仍为转发 2125851316467462419 @realityhackmit Hacker Scholarships）。equal-watermark 跳过：MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、RokidGlobal、getVITURE、Play_for_dream、magicleap、VRChat、BeatSaber、nathie。无 most_recent 低于 watermark，未做删帖核对。
- XREAL_Global most_recent 即原帖 2127614426672967999 What if the world around you became part of your instrument?（Dan Gorelick / XREAL AURA 混合现实乐器，手部追踪与环境声）。已拉时间线（since_id 2127447781585396049，exclude replies+retweets 后 result_count 1），入库 1。conversation 检索：该新根线程无 XREAL_Global 自回复。
- pimaxofficial most_recent 即原帖 2127585821687726174 Meet OpenMR — A Community for VR Enthusiasts（https://youtu.be/IZSmbD4RpJk）。已拉时间线（since_id 2126330328172388610，exclude replies+retweets 后 result_count 1），入库 1。conversation 检索：该新根线程无 pimaxofficial 自回复。
- Dilmerv most_recent 2127564346306031908 为转发自己此前的 XR 深度/真实世界表面内容 tip，不入库。已拉时间线（since_id 2127436911484850477，exclude replies+retweets 后 result_count 1），为已合成进 Arcade Hoops 的自回复 2127437312518938938 Try it completely for free，不单独入库。无新原创可入库。
- SadlyItsBradley most_recent 2127611865782210662 为转发 @arcturusvision Arcturus Vision Camera update，不入库。已拉时间线（since_id 2127307693186482534，exclude replies+retweets 后 result_count 0），无新原创可入库。
- **official 100→100（+2/−2 cap）：** XREAL_Global What if the world around you became part of your instrument? 2127614426672967999（Dan Gorelick / XREAL AURA）；pimaxofficial Meet OpenMR — A Community for VR Enthusiasts 2127585821687726174。丢掉最旧 2 条：getVITURE 2122736019242164279 The blade is drawn. ⚔️；PICOXR 2122721567541010603 Start the recording, make your move, save the moment. ✨。
- **media-kol 100 不变（+0）：** 无新入库、无删帖、无作者编辑。
- top guid 抽查均在（official 现为 XREAL_Global Dan Gorelick AURA instrument 2127614426672967999 / pimaxofficial OpenMR 2127585821687726174 / BigscreenVR Only 12 Hours Left 2127492763239534805（已合成 store link） / getVITURE WIRED The Beast 2127473989991743725 / getVITURE FINAL HOURS 2127467305105781015 / MetaVRDevs hand interactions 2127466488475099519 / getVITURE IGN Beast 2127459201392005628 / htcvive VIVE Eagle 2127453891704836417 / XREAL_Global LAST CALL 2127447781585396049 / PICOXR Left your controllers / PICO 4 Ultra see-through 2127432642865901810 / RokidGlobal Last chance Cyber Monday 2127432471214281200 / PICOXR PICO Space Program 引用帖 2127385741693276382 / RokidGlobal Open Day Seoul 2127383643945312616 / PICOXR_Dev Never opened Unity / PICO Space Program 2127286304065159334 / BigscreenVR 36 Hours left 2127110783364657656 / PICOXR November's picks 2127070212134457498 / PICOXR Winx Club DLC 2126768180123115571（已合成 DLC 说明） / XREAL_Global Concepts AURA 2126738783626207473 / VRChat Virtual Market 2026 Winter 2126737891057402193 / BigscreenVR 2026 VR list 2126732947802001758（已合成 blog / BF sale） / XREAL_Global Gabor AURA 2126647301577843149 / BigscreenVR BF sale 2126409459471950110 / BeatSaber OST 9 streaming 2126378527427613042 / MetaVR_Official Lone Star Showdown 2126376646148010372；media-kol 仍为 nathie testing tech 2127438180995760215 / Dilmerv Arcade Hoops 2127436911484850477（已合成 Try it for free） / Dilmerv Meta Spatial Anchors 2127402547166015652 / Dilmerv EnvironmentRaycastManager 2127377137178980521 / SadlyItsBradley Prague keepsake 2127307693186482534 / Dilmerv Meta XR Simulator OpenXR runtime 2127281565927391514 / Dilmerv Meta VR Start project gallery 2127245801235869939（已合成 The project gallery is now open） / Dilmerv ship something small 2127224879527153665 / Dilmerv XR agent setup tip 2127175806531039653 / nathie tabletop fishing 2127159474695917691（已合成 Learn more here） / Dilmerv Muse Code MR tabletop 2127130682337964348 / Dilmerv Meta VR Start inspired 2127103884690604115 / Dilmerv Unity CLI vs Meta VR CLI 2127077682756178057 / Dilmerv XR core mechanic tip 2126964514859983357 / Dilmerv studio XR video 2126874706036863321 / Dilmerv learning XR dev 2126866258842792118 / Dilmerv YouTube VR/XR tools recap 2126855057291259964 / Dilmerv year recap 2126809630252700079 / Dilmerv Unity XR wrist menu 2126807535671812464 / Dilmerv Codex / Muse / Claude XR dev tips 2126790823824027648 / Dilmerv Meta VR getting started 2126753307255328854（已合成 2 条自回复） / Dilmerv Screenshot Saturday 2126730423275344135）。
- 上一有变更档：2026-12-01 08:00 BJT official +7（BigscreenVR 12 Hours Left / getVITURE WIRED Beast / getVITURE FINAL HOURS / MetaVRDevs hand interactions / getVITURE IGN Beast / htcvive VIVE Eagle / XREAL_Global LAST CALL）；media-kol +2（nathie testing tech / Dilmerv Arcade Hoops）。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-01 **16:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
