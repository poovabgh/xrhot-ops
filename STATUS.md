# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-11-30 16:06 PST（例行 08:00 BJT 2026-12-01）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Tue, 01 Dec 2026 00:05:37 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Tue, 01 Dec 2026 00:05:37 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-01 08:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：MetaVR_Official、MetaVRDevs、htcvive、BigscreenVR、XREAL_Global、getVITURE、nathie、Dilmerv、SadlyItsBradley。与上一轮 most_recent 相同、未重拉：ARealityEvent（仍为转发 2125851316467462419 @realityhackmit Hacker Scholarships）。equal-watermark 跳过：PICOXR、PICOXR_Dev、RokidGlobal、pimaxofficial、Play_for_dream、magicleap、VRChat、BeatSaber。无 most_recent 低于 watermark，未做删帖核对。
- MetaVR_Official most_recent 2127439374685966662 为回复 @VRCatalans（We love the way you think.），不入库。已拉时间线（since_id 2126376646148010372，exclude replies+retweets 后 result_count 0），无新原创可入库。
- MetaVRDevs most_recent 即原帖 2127466488475099519 Don't leave your players guessing why a move won't work.（mixed reality 手部交互设计指南，https://developers.meta.com/vr/blog/designing-hand-interactions-for-mixed-reality-games/?utm_source=social-x&utm_medium=MVRD&utm_campaign=organic&utm_content=RoomtoPlay）。已拉时间线（since_id 2124954802350407798，exclude replies+retweets 后 result_count 1），入库 1。conversation 检索：该新根线程无 MetaVRDevs 自回复。
- htcvive most_recent 即原帖 2127453891704836417 Cyber Monday. VIVE Eagle is $349.99, down from $499.（ZEISS UV400 / 12 MP / 3K video / 48.5 g，Save $149）。已拉时间线（since_id 2124921856587124781，exclude replies+retweets 后 result_count 1），入库 1。conversation 检索：该新根线程无 htcvive 自回复。
- BigscreenVR most_recent 2127493170095370391 为对 2127492763239534805 的自回复（here's the link to the store / https://bigscreenvr.com/），已合成进根帖，不单独入库。已拉时间线（since_id 2127110783364657656，exclude replies+retweets 后 result_count 2），入库 1：Only 12 Hours Left in our Cyber Monday Sale!（Beyond 2/2e 送 Audio Strap 或 Custom-Fit Cushion 码 BF2026；配件 25% off；Beyond 2e VRChat Edition $50 off；Sale ends TONIGHT）。conversation 检索：该新根线程仅上述一条自回复。
- XREAL_Global most_recent 即原帖 2127447781585396049 LAST CALL!（One Pro $499 / 1S $379 / xbx $249 / 1 Pro+ $569 first price drop；Deals end Nov 30）。已拉时间线（since_id 2126738783626207473，exclude replies+retweets 后 result_count 1），入库 1。conversation 检索：该新根线程无 XREAL_Global 自回复。
- getVITURE most_recent 即原帖 2127473989991743725 Big thanks to Simon Hill / @WIRED CyberMonday accessory deals（The Beast / 174-inch virtual screen，https://www.wired.com/story/best-cyber-monday-deals-11-30-2026/）。已拉时间线（since_id 2126367271157199084，exclude replies+retweets 后 result_count 3），入库 3：上述 WIRED 帖；2127467305105781015 ⏰ FINAL HOURS. Cyber Monday ends at midnight.（The Beast $489 / 低至 45% off，https://www.viture.com/black-friday 、https://viture.us/AmazonDeals）；2127459201392005628 IGN 评测引用帖（flagship VITURE Beast，“Great” rating，https://www.ign.com/articles/big-savings-on-vitures-xr-glasses-for-black-friday）。conversation 检索：三条新根线程均无 getVITURE 自回复。
- nathie most_recent 即原帖 2127438180995760215 Been testing a pretty sick piece of tech lately. Hoping to share a video with you all this week!（未点名具体设备，按拿不准留下）。已拉时间线（since_id 2127159474695917691，exclude replies+retweets 后 result_count 2），入库 1：上述新帖；另一条 2127160076519502237 为已合成进 tabletop fishing 的自回复 Learn more here，不单独入库。conversation 检索：新根线程无 nathie 自回复。
- Dilmerv most_recent 2127524057021399198 为转发自己此前的 XR agent setup tip，不入库。已拉时间线（since_id 2127402547166015652，exclude replies+retweets 后 result_count 2），入库 1：2127436911484850477 Arcade Hoops 是用 agentic workflows 做的 VR/MR hands-first 游戏（已合成自回复 2127437312518938938 🏀 Try it completely for free / https://www.meta.com/experiences/arcade-hoops/27787222314211289）。conversation 检索：另有回复 @Djw_learn / @prds9888 / @aksenHQ，属回复别人，不入库。
- SadlyItsBradley most_recent 2127487135062069741 为回复 @Tetragramat（旅行/公园/somnium connect），不入库。已拉时间线（since_id 2127307693186482534，exclude replies+retweets 后 result_count 0），无新原创可入库。
- **official 100→100（+7/−7 cap）：** BigscreenVR Only 12 Hours Left in our Cyber Monday Sale! 2127492763239534805（已合成 store link）；getVITURE Big thanks to Simon Hill / @WIRED The Beast 2127473989991743725；getVITURE ⏰ FINAL HOURS. 2127467305105781015；MetaVRDevs Don't leave your players guessing why a move won't work. 2127466488475099519；getVITURE IGN VITURE Beast 引用帖 2127459201392005628；htcvive Cyber Monday / VIVE Eagle $349.99 2127453891704836417；XREAL_Global LAST CALL! Black Friday deals 2127447781585396049。丢掉最旧 7 条：getVITURE 2122721454538047499 Every great fight needs the right gear.；XREAL_Global 2122691780453793834 Get More Out of XREAL AURA with These Power User Tips 👓；BeatSaber 2122688191996260724 REMINDER: Play With Us TOMORROW! 🎮；pimaxofficial 2122677383610442099 Progress Update November 17th: IAAPA Expo 2026, CES 2027, Black Friday Deal, and more.；XREAL_Global 2122661911804129485 The future you saw first is now on its way. ✨；RokidGlobal 2122526110198223031 Official Statement: Rokid Glasses 2 Mainland China Version and Global Version；MetaVRDevs 2122415013310943450 Can a new player learn your hand controls without you explaining them?。
- **media-kol 100→100（+2/−2 cap）：** nathie Been testing a pretty sick piece of tech lately. 2127438180995760215；Dilmerv Arcade Hoops VR/MR hands-first 2127436911484850477（已合成 Try it for free）。丢掉最旧 2 条：SadlyItsBradley 2122912338483257751 We heckin’ love stereo view CV in this house；Dilmerv 2122910259853594833 A couple of my coworkers at Meta, and honestly, some very inspiring friends!。
- top guid 抽查均在（official 现为 BigscreenVR Only 12 Hours Left 2127492763239534805（已合成 store link） / getVITURE WIRED The Beast 2127473989991743725 / getVITURE FINAL HOURS 2127467305105781015 / MetaVRDevs hand interactions 2127466488475099519 / getVITURE IGN Beast 2127459201392005628 / htcvive VIVE Eagle 2127453891704836417 / XREAL_Global LAST CALL 2127447781585396049 / PICOXR Left your controllers / PICO 4 Ultra see-through 2127432642865901810 / RokidGlobal Last chance Cyber Monday 2127432471214281200 / PICOXR PICO Space Program 引用帖 2127385741693276382 / RokidGlobal Open Day Seoul 2127383643945312616 / PICOXR_Dev Never opened Unity / PICO Space Program 2127286304065159334 / BigscreenVR 36 Hours left 2127110783364657656 / PICOXR November's picks 2127070212134457498 / PICOXR Winx Club DLC 2126768180123115571（已合成 DLC 说明） / XREAL_Global Concepts AURA 2126738783626207473 / VRChat Virtual Market 2026 Winter 2126737891057402193 / BigscreenVR 2026 VR list 2126732947802001758（已合成 blog / BF sale） / XREAL_Global Gabor AURA 2126647301577843149 / BigscreenVR BF sale 2126409459471950110 / BeatSaber OST 9 streaming 2126378527427613042 / MetaVR_Official Lone Star Showdown 2126376646148010372；media-kol 现为 nathie testing tech 2127438180995760215 / Dilmerv Arcade Hoops 2127436911484850477（已合成 Try it for free） / Dilmerv Meta Spatial Anchors 2127402547166015652 / Dilmerv EnvironmentRaycastManager 2127377137178980521 / SadlyItsBradley Prague keepsake 2127307693186482534 / Dilmerv Meta XR Simulator OpenXR runtime 2127281565927391514 / Dilmerv Meta VR Start project gallery 2127245801235869939（已合成 The project gallery is now open） / Dilmerv ship something small 2127224879527153665 / Dilmerv XR agent setup tip 2127175806531039653 / nathie tabletop fishing 2127159474695917691（已合成 Learn more here） / Dilmerv Muse Code MR tabletop 2127130682337964348 / Dilmerv Meta VR Start inspired 2127103884690604115 / Dilmerv Unity CLI vs Meta VR CLI 2127077682756178057 / Dilmerv XR core mechanic tip 2126964514859983357 / Dilmerv studio XR video 2126874706036863321 / Dilmerv learning XR dev 2126866258842792118 / Dilmerv YouTube VR/XR tools recap 2126855057291259964 / Dilmerv year recap 2126809630252700079 / Dilmerv Unity XR wrist menu 2126807535671812464 / Dilmerv Codex / Muse / Claude XR dev tips 2126790823824027648 / Dilmerv Meta VR getting started 2126753307255328854（已合成 2 条自回复） / Dilmerv Screenshot Saturday 2126730423275344135）。
- 上一有变更档：2026-12-01 00:00 BJT official +4（PICOXR PICO 4 Ultra see-through / RokidGlobal Cyber Monday / PICOXR Space Program quote / RokidGlobal Open Day Seoul）；media-kol +2（Dilmerv Spatial Anchors / Dilmerv EnvironmentRaycast）。2026-11-30 20:00 BJT 预检后无新入库、无删帖、无作者编辑，未 commit。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-01 **12:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
