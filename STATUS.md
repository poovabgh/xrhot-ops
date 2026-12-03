# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-02 16:07 PST（例行 08:00 BJT 2026-12-03）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Thu, 03 Dec 2026 00:07:30 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Thu, 03 Dec 2026 00:07:30 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-03 08:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：getVITURE、VRChat、nathie、Dilmerv、SadlyItsBradley。与上一轮 most_recent 相同、未重拉：MetaVR_Official（仍为回复 2127822890347159668 @QuestWithMatt no banana for scale）、MetaVRDevs（仍为 IAP 8 连帖末条 2127832866537210312，根帖已入库 2127832063617511895）、BigscreenVR（仍为自回复 2127493170095370391 store link）。equal-watermark 跳过：PICOXR、htcvive、XREAL_Global、RokidGlobal、pimaxofficial、Play_for_dream、PICOXR_Dev、magicleap、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- VRChat most_recent 2128192178124181604 为自回复（表单链接），根帖为原帖 2128192087913046154 We're extending the NYE2027 content deadline!（配图；Posters/Videos/Music Venue logos 延至 Dec 11 12pm PT，Booths 至 Dec 9 12pm PT）。已拉时间线（since_id 2127825107712344359，exclude replies+retweets 后 result_count 3，含已入库根帖的旧自回复 2127825109557584300，不改已发出条目）。conversation 检索：该新根线程仅 1 条 VRChat 自回复，已与根帖合成一条入库。
- nathie most_recent 2128264224686108768 为对 @LinusEkenstam @yourchinaguy 的回复 Fire merch。已拉时间线（since_id 2128078479799337053，exclude replies+retweets 后 result_count 1）：原帖 2128236094554550486 So are you buying the new Pico Space Pro?（配图），入库 1。conversation 检索：该新根线程无 nathie 自回复。
- getVITURE most_recent 2128185594769539170 为对 @koopersCorner 的回复 Finding the right fit is important…；已拉时间线（since_id 2127794876611698818，exclude replies+retweets 后 result_count 0），不入库。
- SadlyItsBradley most_recent 2128200871939084559 为对 @Natan90850688 的回复 Pico isn’t 700 grams；已拉时间线（since_id 2128035768438595885，exclude replies+retweets 后 result_count 0），不入库。
- Dilmerv most_recent 2128265336894148729 为对 @BenPielstick 的回复 Those are great questions! I am going to create a video…。已拉时间线（since_id 2127801876708032735，exclude replies+retweets 后 result_count 3）：新原帖 2128186378030866436 Muse Charm 已签收（配图）+ 此前已筛掉的 Muse Charm 下单 2127824947976540564 及其自回复 2127828583662121260。沿用 2026-12-02 08:00 BJT 初筛（Muse Charm 非 XR，与 VR 不同部门），均不入库。
- **official 100→100（+1/−1 cap）：** VRChat We're extending the NYE2027 content deadline! 2128192087913046154（合成自回复表单链接）。丢掉最旧 1 条：RokidGlobal 2123431107765186977 Black Friday is live 🖤 Our whole lineup is on sale, with up to 60% off and our lowest prices of the year.。
- **media-kol 100→100（+1/−1 cap）：** nathie So are you buying the new Pico Space Pro? 2128236094554550486。丢掉最旧 1 条：Dilmerv 2123186161002934390 This is so cool!（引用 ValemVR TouchSurface）。
- top guid 抽查均在（official 现为 VRChat NYE2027 deadline 2128192087913046154 / RokidGlobal AI glasses moment 2128142145504661910 / PICOXR Stay tuned 2128051599956197533 / XREAL_Global Dan Gorelick AURA outside 2127976647475314724）；media-kol 现为 nathie Pico Space Pro 2128236094554550486 / ARealityEvent PICO Space competition 2128142169747980300 / nathie Space Pro comfortable 2128078479799337053 / SadlyItsBradley Space Pro choices 2128035768438595885）。
- 上一有变更档：2026-12-03 00:00 BJT official +1（RokidGlobal AI glasses moment）；media-kol +1（ARealityEvent PICO Space competition）。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-03 **12:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
