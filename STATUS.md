# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-01 16:14 PST（例行 08:00 BJT 2026-12-02）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Wed, 02 Dec 2026 00:14:42 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Wed, 02 Dec 2026 00:14:42 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-02 08:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：MetaVRDevs、htcvive、VRChat、BeatSaber、MetaVR_Official、Play_for_dream、Dilmerv、nathie、SadlyItsBradley。与上一轮 most_recent 相同、未重拉：XREAL_Global（仍为转发 2127671709876772926 @takku_4331 XREAL AURA charging dock 3DP）、BigscreenVR（仍为自回复 2127493170095370391 store link）、RokidGlobal（仍为转发 2127674118858522899 @teslaownersSV Rokid AI Glasses Style Holiday Sale）、ARealityEvent（仍为转发 2125851316467462419 @realityhackmit Hacker Scholarships）。equal-watermark 跳过：getVITURE、magicleap、PICOXR_Dev、pimaxofficial、PICOXR。无 most_recent 低于 watermark，未做删帖核对。
- MetaVRDevs most_recent 即 8 连帖末条 2127832866537210312 Our new guide, "Instrumenting In-App Purchases: Measure Your Funnel, From Offer to Delivery"。已拉时间线（since_id 2127466488475099519，exclude replies+retweets 后 result_count 8），8 条同属 conversation 2127832063617511895（1/8 根帖 2127832063617511895 Where are players leaving your in-app purchase (IAP) flow? / VR app IAP 漏斗指南），合成 1 条入库。conversation 检索：仅此 8 条，无额外自回复。
- htcvive most_recent 即原帖 2127885366485037174 You know that one pair of glasses you actually reach for?（open-ear / ZEISS UV400 / $349.99 down from $499）。已拉时间线（since_id 2127453891704836417，exclude replies+retweets 后 result_count 1），入库 1。conversation 检索：该新根线程无 htcvive 自回复。
- VRChat most_recent 为自回复 2127825109557584300 Content Guidelines / Posters / Music Venue Logos / Videos 表单；根帖 2127825107712344359 Have a shoutout you'd like to make in our New Year's 2027 world?（NYE2027 提交截止 this Friday 12pm PT）。已拉时间线（since_id 2126737891057402193，exclude replies+retweets 后 result_count 2），合成 1 条入库。conversation 检索：仅根帖+该自回复。
- BeatSaber most_recent 即原帖 2127866912587600199 Who else is still thinking about the Dancing with the Stars finale?（"Numb" by Linkin Park）。已拉时间线（since_id 2126378527427613042，exclude replies+retweets 后 result_count 1），入库 1。conversation 检索：该新根线程无 BeatSaber 自回复。
- MetaVR_Official most_recent 2127822890347159668 为回复 @QuestWithMatt Sadly, there was no banana for scale.（位于本轮新根线程，不入库）。已拉时间线（since_id 2126376646148010372，exclude replies+retweets 后 result_count 1）：新原帖 2127815751189090418 Catch up with Quest this holiday season.，入库 1。conversation 检索：除上述对他人回复外，无 MetaVR_Official 自回复。
- Play_for_dream most_recent 即原帖 2127825058198425869 🎮 3 VR games worth checking out!（PAYDAY: Aces High / FlatOut 4: Total Insanity VR / Gunman Contracts – Stand Alone）。已拉时间线（since_id 2126013122859221062，exclude replies+retweets 后 result_count 1），入库 1。conversation 检索：该新根线程无 Play_for_dream 自回复。
- Dilmerv most_recent 2127854169428251049 为回复 @AMRADIOVERSE @finkd @alexandr_wang，不入库。已拉时间线（since_id 2127780714884301187，exclude replies+retweets 后 result_count 3）：新原帖 2127801876708032735 I’ve been noticing a lot more people jumping into XR!，入库 1（conversation 检索仅有对 @divgarg 的回复，无自回复）；另外两条为 Muse Charm 下单 2127824947976540564 + 自回复 2127828583662121260（Muse 为与 VR 不同 org 的生产力硬件，非 XR，不入库）。
- nathie most_recent 2127885778046820356 为回复 @SamCole，不入库。已拉时间线（since_id 2127438180995760215，exclude replies+retweets 后 result_count 0），无新原创可入库。
- SadlyItsBradley most_recent 2127864476598735017 为转发 @godotengine Godot 4.8 Vision Pro，不入库。已拉时间线（since_id 2127307693186482534，exclude replies+retweets 后 result_count 1）：2127849314802143454 I thought I got away with traveling internationally without getting sick（生活/生病，非 XR），不入库。
- **official 100→100（+6/−6 cap）：** htcvive You know that one pair of glasses you actually reach for? 2127885366485037174（open-ear / ZEISS UV400 / $349.99 from $499）；BeatSaber Who else is still thinking about the Dancing with the Stars finale? 2127866912587600199（"Numb" by Linkin Park）；MetaVRDevs Where are players leaving your in-app purchase (IAP) flow? 2127832063617511895（已合成 8 连帖 / Instrumenting IAP 指南）；VRChat Have a shoutout you'd like to make in our New Year's 2027 world? 2127825107712344359（已合成 Content Guidelines / 提交表单）；Play_for_dream 🎮 3 VR games worth checking out! 2127825058198425869（PAYDAY / FlatOut 4 VR / Gunman Contracts）；MetaVR_Official Catch up with Quest this holiday season! 2127815751189090418。丢掉最旧 6 条：getVITURE 2123136157890253100 "VITURE Beast raised the bar for premium immersion… / BeatSaber 2123099089004900650 🚨 We're live in the lobbies! / RokidGlobal 2123068728716013871 Black Friday starts tomorrow. / magicleap 2123040022811304411 Different AR eyewear styles don't always need different waveguide designs. / BigscreenVR 2122994472913150331 You can play GTA VI in VR (technically), / getVITURE 2122956121896022457 Proud to back the first Z-Axis Award by @MeshyAI 🏆。
- **media-kol 100→100（+1/−1 cap）：** Dilmerv I’ve been noticing a lot more people jumping into XR! 2127801876708032735。丢掉最旧 1 条：Dilmerv 2122937962174575027 Some of the Meta VR Start Developer Competition submissions I've seen are wild! 🕶️。
- top guid 抽查均在（official 现为 htcvive glasses $349.99 2127885366485037174 / BeatSaber Dancing with the Stars / Numb 2127866912587600199 / MetaVRDevs Instrumenting IAP 2127832063617511895（已合成 8 连帖） / VRChat NYE2027 shoutout 2127825107712344359（已合成表单） / Play_for_dream 3 VR games 2127825058198425869 / MetaVR_Official Quest holiday 2127815751189090418 / getVITURE 5 TGA nominations / Phantom Beast 2127794876611698818 / magicleap Texas HQ waveguides 2127750814337040542 / PICOXR_Dev freeze-time app / PICO Space Program 2127698546845798783 / XREAL_Global Dan Gorelick AURA instrument 2127614426672967999 / pimaxofficial OpenMR 2127585821687726174 / BigscreenVR Only 12 Hours Left 2127492763239534805（已合成 store link））；media-kol 现为 Dilmerv jumping into XR 2127801876708032735 / Dilmerv retired Learn XR courses 2127780714884301187 / nathie sick piece of tech 2127438180995760215 / Dilmerv Arcade Hoops 2127436911484850477（已合成 Try it completely for free））。
- 上一有变更档：2026-12-02 00:00 BJT official +2（getVITURE Phantom Beast TGA / magicleap Texas HQ waveguides）；media-kol +1（Dilmerv retired Learn XR courses）。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-02 **12:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
