# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-03 20:14 PST（例行 12:00 BJT 2026-12-04）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Fri, 04 Dec 2026 04:14:08 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Fri, 04 Dec 2026 04:14:08 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-04 12:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：MetaVRDevs、getVITURE、VRChat、nathie、SadlyItsBradley。与上一轮（00:00 BJT）most_recent 相同、未重拉：MetaVR_Official（仍为回复 2127822890347159668 @QuestWithMatt no banana for scale）、BigscreenVR（仍为自回复 2127493170095370391 store link）、RokidGlobal（仍为自回复 2128314713671131138，根帖已入库 AI glasses moment 2128142145504661910）、XREAL_Global（仍为转发 @ChewbacaTeam 2128432642219819400，00:00 BJT 已拉 since_id 后 result_count 0）、Dilmerv（仍为转发自己的 Muse Charm 已签收帖 2128494793680646232，00:00 BJT 已筛不入库）。equal-watermark 跳过：PICOXR、PICOXR_Dev、htcvive、pimaxofficial、Play_for_dream、magicleap、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。08:00 BJT 本档预检因 Auto-review 审批卡过期未拉时间线，本轮 watermark 自 00:00 BJT 有变更档 93770e5 算起，覆盖其后间隔。
- MetaVRDevs most_recent 2128606762936979515 为原帖 WebGPU / WebXR（Meta Quest Browser 154.1）。已拉时间线（since_id 2127832063617511895，exclude replies+retweets 后 result_count 8）：新根帖 1 条，其余为已入库 IAP 串帖自回复（根帖 2127832063617511895 已发出，不改）。conversation 检索（from:MetaVRDevs）仅该新根帖，无自回复。入库 1。
- getVITURE most_recent 2128589455963345218 为原帖 Black Friday / VITURE Pro 2 and Beast Best Seller @BestBuy。已拉时间线（since_id 2127794876611698818，exclude replies+retweets 后 result_count 2）：该新根帖 + 对旧抽奖根帖 2122721454538047499 的自回复获奖名单 2128565388543922238（属回复 / 已发出条目不改，不入库）。conversation 检索（from:getVITURE）仅该新根帖，无自回复串帖。入库 1。
- VRChat most_recent 2128628672857010598 为自回复 World thumbnail Snowfall Cabin；根帖 2128628669438365929 为 Dec 3 Dev Update（Soba Closed Beta / SDK 语音 / NYE2027）。已拉时间线（since_id 2128192087913046154，exclude replies+retweets 后 result_count 3）：新串帖 + 已入库 NYE2027 自回复 2128192178124181604（不改）。conversation 检索（from:VRChat）为根帖 + 1 条自回复，合成为一条。入库 1。
- nathie most_recent 2128564309198299380 为对 @RalphJodiceJr 的回复（根线程为已入库 Tony Stark AR glasses 2128489299050115345）。已拉时间线（since_id 2128489299050115345，exclude replies+retweets 后 result_count 0），无入库。
- SadlyItsBradley most_recent 2128673181166878799 为对 @snow4us 的回复。已拉时间线（since_id 2128035768438595885，exclude replies+retweets 后 result_count 2）：新原帖 3D 视频 / Get your HMD ready 2128646650167975985；另一条为 00:00 BJT 已筛掉的无文字视频引用 2128473875608686892。conversation 检索：另有两条回复他人（@snow4us / @itsgogoxr），不合成。入库 1。
- **official 100→100（+3/−3 cap）：** VRChat Dec 3 Dev Update 2128628669438365929 / MetaVRDevs WebGPU and WebXR 2128606762936979515 / getVITURE Black Friday Best Buy 2128589455963345218。丢掉最旧 3 条：getVITURE 2123491002904186940 TWO FLAGSHIPS. LOWEST PRICES EVER. 🔥 / BeatSaber 2123478439088844912 "Nostalgia is a Curse" by Starslinger / Play_for_dream 2123476410920513943 Select. Move. Confirm. 👆。
- **media-kol 100→100（+1/−1 cap）：** SadlyItsBradley Hi I’m Brad and I finished editing a new video 2128646650167975985。丢掉最旧 1 条：Dilmerv 2123234841676100005 I have so much respect for developers building traditional games and apps。
- top guid 抽查均在（official 现为 VRChat Dec 3 Dev Update 2128628669438365929 / MetaVRDevs WebGPU WebXR 2128606762936979515 / getVITURE Black Friday Best Buy 2128589455963345218 / PICOXR VR headset poll 2128473387072950396）；media-kol 现为 SadlyItsBradley 3D video HMD 2128646650167975985 / nathie Tony Stark AR glasses 2128489299050115345 / nathie Pico Space Pro 2128236094554550486 / ARealityEvent PICO Space competition 2128142169747980300）。
- 上一有变更档：2026-12-04 00:00 BJT official +1（PICOXR VR headset poll）+ media-kol +1（nathie Tony Stark AR glasses）。本轮 watermark 自该档算起，覆盖其后间隔（含未完成的 08:00 BJT）。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-04 **16:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
