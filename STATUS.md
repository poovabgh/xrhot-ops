# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-03 00:05 PST（例行 16:00 BJT 2026-12-03）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Thu, 03 Dec 2026 08:06:52 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Thu, 03 Dec 2026 00:07:30 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-03 16:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：PICOXR_Dev、Dilmerv。与上一轮 most_recent 相同、未重拉：MetaVR_Official（仍为回复 2127822890347159668 @QuestWithMatt no banana for scale）、MetaVRDevs（仍为 IAP 8 连帖末条 2127832866537210312，根帖已入库 2127832063617511895）、BigscreenVR（仍为自回复 2127493170095370391 store link）、getVITURE（仍为回复 2128185594769539170 @koopersCorner）、VRChat（仍为自回复表单 2128192178124181604，根帖已入库）、nathie（仍为回复 2128264224686108768 @LinusEkenstam @yourchinaguy Fire merch）、SadlyItsBradley（仍为回复 2128200871939084559 @Natan90850688 Pico isn’t 700 grams）、RokidGlobal（仍为自回复 2128314713671131138，根帖已入库 AI glasses moment 2128142145504661910；该自回复已于 12:00 BJT 筛过，不改已发出条目）。equal-watermark 跳过：PICOXR、htcvive、XREAL_Global、pimaxofficial、Play_for_dream、magicleap、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- PICOXR_Dev most_recent 2128391487230779867 为原帖（引用 @ring_hyacinth：Three.js 网页到 PICO Space Pro 上的 MR/VR 游戏，PICO CLI）。已拉时间线（since_id 2127698546845798783，exclude replies+retweets 后 result_count 1）。conversation 检索：该新根线程无 PICOXR_Dev 自回复。入库 1。
- Dilmerv most_recent 2128345664350458286 为对 @TiDCreates @MetaVR_Official 的回复 Very very cool!。已拉时间线（since_id 2127801876708032735，exclude replies+retweets 后 result_count 3）：Muse Charm 已签收 2128186378030866436 + 此前已筛掉的 Muse Charm 下单 2127824947976540564 及其自回复 2127828583662121260。沿用 2026-12-02 08:00 BJT 初筛（Muse Charm 非 XR，与 VR 不同部门），均不入库。
- **official 100→100（+1/−1 cap）：** PICOXR_Dev From a Three.js web page to an immersive MR/VR game on PICO Space Pro! 2128391487230779867（引用 @ring_hyacinth）。丢掉最旧 1 条：PICOXR 2123446342504587578 If you can copy a pose, you already get the idea 🕺。
- **media-kol 100 不变（+0）。**
- top guid 抽查均在（official 现为 PICOXR_Dev Three.js / Space Pro 2128391487230779867 / VRChat NYE2027 deadline 2128192087913046154 / RokidGlobal AI glasses moment 2128142145504661910 / PICOXR Stay tuned 2128051599956197533）；media-kol 仍为 nathie Pico Space Pro 2128236094554550486 / ARealityEvent PICO Space competition 2128142169747980300 / nathie Space Pro comfortable 2128078479799337053 / SadlyItsBradley Space Pro choices 2128035768438595885。
- 上一有变更档：2026-12-03 08:00 BJT official +1（VRChat NYE2027 deadline）；media-kol +1（nathie Pico Space Pro）。12:00 BJT 无变更、未提交。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-03 **20:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
