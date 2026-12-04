# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-04 00:07 PST（例行 16:00 BJT 2026-12-04）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Fri, 04 Dec 2026 08:07:00 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Fri, 04 Dec 2026 04:14:08 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-04 16:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：pimaxofficial、SadlyItsBradley。与上一轮（12:00 BJT）most_recent 相同、未重拉：MetaVR_Official（仍为回复 2127822890347159668 @QuestWithMatt）、BigscreenVR（仍为自回复 2127493170095370391 store link）、RokidGlobal（仍为自回复 2128314713671131138，根帖已入库 AI glasses moment 2128142145504661910）、XREAL_Global（仍为转发 @ChewbacaTeam 2128432642219819400）、Dilmerv（仍为转发自己的 Muse Charm 已签收帖 2128494793680646232）、VRChat（仍为自回复 2128628672857010598，根帖已入库 Dec 3 Dev Update 2128628669438365929）、nathie（仍为对 @RalphJodiceJr 的回复 2128564309198299380）。equal-watermark 跳过：MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、getVITURE、Play_for_dream、magicleap、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- pimaxofficial most_recent 2128739694238216201 为原帖 Pimax Explained #01（PPD / Crystal Super 57 PPD optical engine）。已拉时间线（since_id 2127585821687726174，exclude replies+retweets 后 result_count 1）。conversation 检索（from:pimaxofficial conversation_id:2128739694238216201）仅该根帖，无自回复。入库 1。
- SadlyItsBradley most_recent 2128709589701190105 为对 @BreadVr 的回复（根线程为已入库 3D video / Get your HMD ready 2128646650167975985）。已拉时间线（since_id 2128646650167975985，exclude replies+retweets 后 result_count 0）。from:SadlyItsBradley since_id 检索另有两条此前已记录的回复他人（@snow4us 2128673181166878799 / @itsgogoxr 2128648204770243031），不合成、不入库。
- **official 100→100（+1/−1 cap）：** pimaxofficial Pimax Explained #01 / PPD 2128739694238216201。丢掉最旧 1 条：getVITURE 2123506093741481991 To every player who waited for it: it's HERE! 🌴。
- **media-kol 100 不变（+0）。** lastBuildDate 仍为 Fri, 04 Dec 2026 04:14:08 GMT。
- top guid 抽查均在（official 现为 pimaxofficial Pimax Explained #01 2128739694238216201 / VRChat Dec 3 Dev Update 2128628669438365929 / MetaVRDevs WebGPU WebXR 2128606762936979515 / getVITURE Black Friday Best Buy 2128589455963345218）；media-kol 现为 SadlyItsBradley 3D video HMD 2128646650167975985 / nathie Tony Stark AR glasses 2128489299050115345 / nathie Pico Space Pro 2128236094554550486 / ARealityEvent PICO Space competition 2128142169747980300）。
- 上一有变更档：2026-12-04 12:00 BJT official +3（VRChat Dec 3 Dev Update / MetaVRDevs WebGPU WebXR / getVITURE Black Friday Best Buy）+ media-kol +1（SadlyItsBradley 3D video HMD）。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-04 **20:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
