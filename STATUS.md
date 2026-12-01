# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-01 04:11 PST（例行 20:00 BJT 2026-12-01）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Tue, 01 Dec 2026 12:11:33 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Tue, 01 Dec 2026 00:05:37 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-01 20:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：PICOXR_Dev、SadlyItsBradley。与上一轮 most_recent 相同、未重拉：MetaVR_Official（仍为回复 2127439374685966662 @VRCatalans We love the way you think.）、BigscreenVR（仍为自回复 2127493170095370391 store link）、XREAL_Global（仍为转发 2127671709876772926 @takku_4331 XREAL AURA charging dock 3DP）、RokidGlobal（仍为转发 2127674118858522899 @teslaownersSV Rokid AI Glasses Style Holiday Sale）、ARealityEvent（仍为转发 2125851316467462419 @realityhackmit Hacker Scholarships）、Dilmerv（仍为转发自己此前的 XR 深度/真实世界表面 tip 2127564346306031908）。equal-watermark 跳过：MetaVRDevs、PICOXR、htcvive、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、BeatSaber、nathie。无 most_recent 低于 watermark，未做删帖核对。
- PICOXR_Dev most_recent 即原帖 2127698546845798783 ⏳ An app that freezes time, built end to end by Claude Code + Opus 5.5.（Lucas Martinic / Unity + PICO CLI / PICO Space Program，$50K 与 AI credits、Top 20 赴 San Jose）。已拉时间线（since_id 2127286304065159334，exclude replies+retweets 后 result_count 1），入库 1。conversation 检索：该新根线程无 PICOXR_Dev 自回复。
- SadlyItsBradley most_recent 2127687156508549186 为回复 @Dylovell Yes. I have some major updates coming to it though. So please bare with me（位于已入库 Prague keepsake 2127307693186482534 线程内），不入库。已拉时间线（since_id 2127307693186482534，exclude replies+retweets 后 result_count 0），无新原创可入库。
- **official 100→100（+1/−1 cap）：** PICOXR_Dev ⏳ An app that freezes time, built end to end by Claude Code + Opus 5.5. 2127698546845798783（Claude Code + Opus 5.5 / Unity + PICO CLI / PICO Space Program）。丢掉最旧 1 条：Play_for_dream 2122751626754617775 True 8K Micro-OLED visuals.。
- **media-kol 100 不变（+0）：** 无新入库、无删帖、无作者编辑。
- top guid 抽查均在（official 现为 PICOXR_Dev freeze-time app / PICO Space Program 2127698546845798783 / XREAL_Global Dan Gorelick AURA instrument 2127614426672967999 / pimaxofficial OpenMR 2127585821687726174 / BigscreenVR Only 12 Hours Left 2127492763239534805（已合成 store link） / getVITURE WIRED The Beast 2127473989991743725 / getVITURE FINAL HOURS 2127467305105781015 / MetaVRDevs hand interactions 2127466488475099519 / getVITURE IGN Beast 2127459201392005628 / htcvive VIVE Eagle 2127453891704836417 / XREAL_Global LAST CALL 2127447781585396049 / PICOXR Left your controllers / PICO 4 Ultra see-through 2127432642865901810 / RokidGlobal Last chance Cyber Monday 2127432471214281200 / PICOXR PICO Space Program 引用帖 2127385741693276382 / RokidGlobal Open Day Seoul 2127383643945312616 / PICOXR_Dev Never opened Unity / PICO Space Program 2127286304065159334 / BigscreenVR 36 Hours left 2127110783364657656 / PICOXR November's picks 2127070212134457498 / PICOXR Winx Club DLC 2126768180123115571（已合成 DLC 说明） / XREAL_Global Concepts AURA 2126738783626207473 / VRChat Virtual Market 2026 Winter 2126737891057402193 / BigscreenVR 2026 VR list 2126732947802001758（已合成 blog / BF sale） / XREAL_Global Gabor AURA 2126647301577843149 / BigscreenVR BF sale 2126409459471950110 / BeatSaber OST 9 streaming 2126378527427613042 / MetaVR_Official Lone Star Showdown 2126376646148010372；media-kol 仍为 nathie testing tech 2127438180995760215 / Dilmerv Arcade Hoops 2127436911484850477（已合成 Try it for free） / Dilmerv Meta Spatial Anchors 2127402547166015652 / Dilmerv EnvironmentRaycastManager 2127377137178980521 / SadlyItsBradley Prague keepsake 2127307693186482534 / Dilmerv Meta XR Simulator OpenXR runtime 2127281565927391514 / Dilmerv Meta VR Start project gallery 2127245801235869939（已合成 The project gallery is now open） / Dilmerv ship something small 2127224879527153665 / Dilmerv XR agent setup tip 2127175806531039653 / nathie tabletop fishing 2127159474695917691（已合成 Learn more here） / Dilmerv Muse Code MR tabletop 2127130682337964348 / Dilmerv Meta VR Start inspired 2127103884690604115 / Dilmerv Unity CLI vs Meta VR CLI 2127077682756178057 / Dilmerv XR core mechanic tip 2126964514859983357 / Dilmerv studio XR video 2126874706036863321 / Dilmerv learning XR dev 2126866258842792118 / Dilmerv YouTube VR/XR tools recap 2126855057291259964 / Dilmerv year recap 2126809630252700079 / Dilmerv Unity XR wrist menu 2126807535671812464 / Dilmerv Codex / Muse / Claude XR dev tips 2126790823824027648 / Dilmerv Meta VR getting started 2126753307255328854（已合成 2 条自回复） / Dilmerv Screenshot Saturday 2126730423275344135）。
- 上一有变更档：2026-12-01 12:00 BJT official +2（XREAL_Global Dan Gorelick AURA instrument / pimaxofficial OpenMR）；media-kol +0。16:00 BJT 一轮预检拉了 XREAL_Global / RokidGlobal，均为转发、无入库，未 commit。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-02 **00:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
