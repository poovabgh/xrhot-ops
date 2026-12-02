# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-02 00:06 PST（例行 16:00 BJT 2026-12-02）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Wed, 02 Dec 2026 08:06:18 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Wed, 02 Dec 2026 08:06:18 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-02 16:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：XREAL_Global、SadlyItsBradley。与上一轮 most_recent 相同、未重拉：MetaVR_Official（仍为回复 2127822890347159668 @QuestWithMatt no banana for scale）、MetaVRDevs（仍为 IAP 8 连帖末条 2127832866537210312，根帖已入库 2127832063617511895）、BigscreenVR（仍为自回复 2127493170095370391 store link）、RokidGlobal（仍为转发 2127674118858522899 @teslaownersSV Rokid AI Glasses Style Holiday Sale）、VRChat（仍为自回复 2127825109557584300 NYE2027 forms）、ARealityEvent（仍为转发 2125851316467462419 @realityhackmit Hacker Scholarships）、nathie（仍为回复 2127885778046820356 @SamCole）、Dilmerv（仍为回复 2127919476104712401 @darrelldiaz @finkd @alexandr_wang Congrats!；12:00 BJT 已拉 since_id 2127801876708032735，result_count 2，Muse Charm 非 XR 已筛过）。equal-watermark 跳过：PICOXR、htcvive、getVITURE、pimaxofficial、Play_for_dream、PICOXR_Dev、magicleap、BeatSaber。无 most_recent 低于 watermark，未做删帖核对。
- XREAL_Global most_recent 即原帖 2127976647475314724 Great ideas don't always happen in the studio.（Dan Gorelick / XREAL AURA / mixed reality / hand tracking，续 12-01 同系列）。已拉时间线（since_id 2127614426672967999，exclude replies+retweets 后 result_count 1），入库 1。conversation 检索：该新根线程无 XREAL_Global 自回复。
- SadlyItsBradley most_recent 即原帖 2128035768438595885 Pico made all the right choices for Space Pro and the platform surrounding it。已拉时间线（since_id 2127307693186482534，exclude replies+retweets 后 result_count 4）：新原帖 3 条入库（见下）；另 1 条 2127849314802143454 I thought I got away with traveling internationally without getting sick（生活/生病，08:00 BJT 已筛为非 XR，仍不入库）。conversation 检索：三条新根均无 SadlyItsBradley 自回复；9000 nits 线程另有对 @DK15779516 的回复 2128028234973594074，不入库。
- **official 100→100（+1/−1 cap）：** XREAL_Global Great ideas don't always happen in the studio. 2127976647475314724（Dan Gorelick / XREAL AURA 户外创作）。丢掉最旧 1 条：MetaVRDevs 2123187217376174242 What happens after winning an Emmy?。
- **media-kol 100→100（+3/−3 cap）：** SadlyItsBradley Pico made all the right choices for Space Pro and the platform surrounding it 2128035768438595885；SadlyItsBradley I feel personally targeted by this image 2128022417604042970（PICO Space Pro 发布会：头显可往下挂成耳机）；SadlyItsBradley Pico Space Pro’s Micro-OLED displays deliver 9,000 nits from their displays 2128019416843510184（对比 Apple Vision Pro）。丢掉最旧 3 条：ARealityEvent 2123114149723124208 🎬 That was AWE USA 2026. / Dilmerv 2123073735666385171 Take a look at this work of art by Robi 🤯 this is incredible! / SadlyItsBradley 2122983246816325717 Step one is complete。
- top guid 抽查均在（official 现为 XREAL_Global Dan Gorelick AURA outside 2127976647475314724 / htcvive glasses $349.99 2127885366485037174 / BeatSaber Dancing with the Stars / Numb 2127866912587600199 / MetaVRDevs Instrumenting IAP 2127832063617511895（已合成 8 连帖））；media-kol 现为 SadlyItsBradley Space Pro choices 2128035768438595885 / SadlyItsBradley targeted image 2128022417604042970 / SadlyItsBradley 9000 nits 2128019416843510184 / Dilmerv jumping into XR 2127801876708032735）。
- 上一有变更档：2026-12-02 08:00 BJT official +6（htcvive glasses $349.99 / BeatSaber Numb / MetaVRDevs IAP guide / VRChat NYE2027 / Play_for_dream 3 VR games / MetaVR_Official Quest holiday）；media-kol +1（Dilmerv jumping into XR）。12:00 BJT 无新入库、未 commit。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-02 **20:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
