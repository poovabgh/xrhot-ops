# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-03 08:08 PST（例行 00:00 BJT 2026-12-04）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Thu, 03 Dec 2026 16:08:39 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Thu, 03 Dec 2026 16:08:39 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-04 00:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：PICOXR、XREAL_Global、nathie、Dilmerv、SadlyItsBradley。与上一轮 most_recent 相同、未重拉：MetaVR_Official（仍为回复 2127822890347159668 @QuestWithMatt no banana for scale）、MetaVRDevs（仍为 IAP 8 连帖末条 2127832866537210312，根帖已入库 2127832063617511895）、BigscreenVR（仍为自回复 2127493170095370391 store link）、getVITURE（仍为回复 2128185594769539170 @koopersCorner）、VRChat（仍为自回复表单 2128192178124181604，根帖已入库）、RokidGlobal（仍为自回复 2128314713671131138，根帖已入库 AI glasses moment 2128142145504661910）。equal-watermark 跳过：htcvive、pimaxofficial、Play_for_dream、PICOXR_Dev、magicleap、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- PICOXR most_recent 2128473387072950396 为原帖投票「What would you prefer to have on a VR headset:」（选项 Lightweight, comfy fit / Crystal-clear image / Seamless PCVR connection / Everything；按既有投票帖惯例正文只录问题原文，不写入选项与票数）。已拉时间线（since_id 2128051599956197533，exclude replies+retweets 后 result_count 1）。conversation 检索：该新根线程无 PICOXR 自回复。入库 1。
- XREAL_Global most_recent 2128432642219819400 为转发 @ChewbacaTeam The Xreal Aura road test...。已拉时间线（since_id 2127976647475314724，exclude replies+retweets 后 result_count 0），无入库。
- nathie most_recent 2128520722192437566 为对 @hamptonism 的回复 Very!（根帖为本轮入库的 Tony Stark AR glasses 2128489299050115345）。已拉时间线（since_id 2128236094554550486，exclude replies+retweets 后 result_count 1）。conversation 检索：仅该条回复他人，无自回复串帖，不合成。入库 1。
- Dilmerv most_recent 2128494793680646232 为转发自己的 Muse Charm 已签收帖。已拉时间线（since_id 2127801876708032735，exclude replies+retweets 后 result_count 3）：仍为 Muse Charm 已签收 2128186378030866436 + 此前已筛掉的 Muse Charm 下单 2127824947976540564 及其自回复 2127828583662121260。沿用 2026-12-02 08:00 BJT 初筛（Muse Charm 非 XR，与 VR 不同部门），均不入库。
- SadlyItsBradley most_recent 2128515957769277442 为对 @Augmenos @AppStore @MuseasApp 的回复 Yours is the one I hope would win!。已拉时间线（since_id 2128035768438595885，exclude replies+retweets 后 result_count 1）：2128473875608686892 仅两条 t.co（自身视频 + 引用自己的国际旅行生病帖 2127849314802143454），无原创文字，属生活向，不入库。
- **official 100→100（+1/−1 cap）：** PICOXR What would you prefer to have on a VR headset: 2128473387072950396。丢掉最旧 1 条：getVITURE 2123468616641216588 13 YEARS. IT'S HERE. 🌴🔥。
- **media-kol 100→100（+1/−1 cap）：** nathie I just got to try the real Tony Stark AR glasses and it felt like science fiction becoming a reality. 2128489299050115345。丢掉最旧 1 条：Dilmerv 2123208850996109429 Honestly, I’m blown away by the number and quality of submissions... Meta VR Start Dev Competition。
- top guid 抽查均在（official 现为 PICOXR VR headset poll 2128473387072950396 / PICOXR_Dev Three.js / Space Pro 2128391487230779867 / VRChat NYE2027 deadline 2128192087913046154 / RokidGlobal AI glasses moment 2128142145504661910）；media-kol 现为 nathie Tony Stark AR glasses 2128489299050115345 / nathie Pico Space Pro 2128236094554550486 / ARealityEvent PICO Space competition 2128142169747980300 / nathie Space Pro comfortable 2128078479799337053。
- 上一有变更档：2026-12-03 16:00 BJT official +1（PICOXR_Dev Three.js / Space Pro）；media-kol 不变。本轮 watermark 自该档算起，覆盖其后间隔。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-04 **08:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
