# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-02 04:09 PST（例行 20:00 BJT 2026-12-02）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Wed, 02 Dec 2026 12:09:32 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Wed, 02 Dec 2026 12:09:32 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-02 20:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：PICOXR、nathie、SadlyItsBradley。与上一轮 most_recent 相同、未重拉：MetaVR_Official（仍为回复 2127822890347159668 @QuestWithMatt no banana for scale）、MetaVRDevs（仍为 IAP 8 连帖末条 2127832866537210312，根帖已入库 2127832063617511895）、BigscreenVR（仍为自回复 2127493170095370391 store link）、RokidGlobal（仍为转发 2127674118858522899 @teslaownersSV Rokid AI Glasses Style Holiday Sale）、VRChat（仍为自回复 2127825109557584300 NYE2027 forms）、ARealityEvent（仍为转发 2125851316467462419 @realityhackmit Hacker Scholarships）、Dilmerv（仍为回复 2127919476104712401 @darrelldiaz @finkd @alexandr_wang Congrats!）。equal-watermark 跳过：htcvive、XREAL_Global、getVITURE、pimaxofficial、Play_for_dream、PICOXR_Dev、magicleap、BeatSaber。无 most_recent 低于 watermark，未做删帖核对。
- PICOXR most_recent 即原帖 2128051599956197533 Stay tuned — make space for what's coming（视频预告）。已拉时间线（since_id 2127432642865901810，exclude replies+retweets 后 result_count 1），入库 1。conversation 检索：该新根线程无 PICOXR 自回复。
- nathie most_recent 即原帖 2128078479799337053 So the PICO Space Pro is very comfortable and a pleasure for the eyeballs. The only thing it’s missing is a killer UI like visionOS。已拉时间线（since_id 2127438180995760215，exclude replies+retweets 后 result_count 1），入库 1。conversation 检索：该新根线程无 nathie 自回复。
- SadlyItsBradley most_recent 2128041291191562319 为对 @itsgogoxr 的回复 AAAAAAAAAA（conversation 为已入库根帖 2128035768438595885 Pico Space Pro choices）。已拉时间线（since_id 2128035768438595885，exclude replies+retweets 后 result_count 0），无入库。
- **official 100→100（+1/−1 cap）：** PICOXR Stay tuned — make space for what's coming 2128051599956197533。丢掉最旧 1 条：XREAL_Global 2123260780376428872 Powered by Android XR, XREAL AURA combines millions of your favorite apps from Google Play, over 100 experiences made fo。
- **media-kol 100→100（+1/−1 cap）：** nathie So the PICO Space Pro is very comfortable and a pleasure for the eyeballs. 2128078479799337053。丢掉最旧 1 条：Dilmerv 2123149605218975806 Unfortunately, I got sick halfway through my Japan trip 🇯🇵, but honestly, I had such an amazing time!。
- top guid 抽查均在（official 现为 PICOXR Stay tuned 2128051599956197533 / XREAL_Global Dan Gorelick AURA outside 2127976647475314724 / htcvive glasses $349.99 2127885366485037174 / BeatSaber Dancing with the Stars / Numb 2127866912587600199）；media-kol 现为 nathie Space Pro comfortable 2128078479799337053 / SadlyItsBradley Space Pro choices 2128035768438595885 / SadlyItsBradley targeted image 2128022417604042970 / SadlyItsBradley 9000 nits 2128019416843510184）。
- 上一有变更档：2026-12-02 16:00 BJT official +1（XREAL_Global Dan Gorelick AURA outside）；media-kol +3（SadlyItsBradley Pico Space Pro choices / targeted image / 9000 nits）。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-03 **00:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
