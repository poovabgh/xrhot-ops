# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-09 08:04 PST（例行 00:00 BJT 2026-12-10）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Wed, 09 Dec 2026 16:03:36 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Wed, 09 Dec 2026 16:03:36 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-10 00:00 BJT

- 预检 18 账号；最新 id 高于上一轮（20:00 BJT 2026-12-09）watermark 且本轮已拉时间线：RokidGlobal、BeatSaber、nathie。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、ARealityEvent、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- RokidGlobal most_recent 2130239908870869490 → 2130679109135327409。since_id 后原创 1 条：2130679109135327409（2026-12-09T15:01:00.000Z）“Rokid Color is coming soon to Kickstarter. 🌈”，全彩显示 AI 眼镜即将上 Kickstarter，XR 初筛留下。edit_history 仅自身，无作者编辑。t.co 换成商店页真实地址，附图换成 /photo/1。
- BeatSaber most_recent 2129994410825830764 → 2130669267326730715。该最新 id 是转发 @MetaQuestJapan 的 Rock Mixtape 2，纯转发不收。since_id 后原创 1 条：2130664968945074384（2026-12-09T14:04:49.000Z）“Are you ready to ⚡ROCK⚡ - Part Two?!”，Beat Saber Rock Mixtape 2: Heavy Hitters 已上线，XR 游戏内容，初筛留下。edit_history 仅自身。正文 “Buy now” 的 t.co 换成 https://linktr.ee/beatsaber，并附视频 /video/1。
- nathie most_recent 2130384775060058593 → 2130678987395616848。since_id 后共 3 条：2 条是回复别人（2130659091622003198、2130656206771646857），不收；原创 1 条 2130678987395616848（2026-12-09T15:00:31.000Z）“Pretty surreal to hear from employees at Meta Lab stores that they use my smart glasses videos…”，讲 Meta Lab 门店用其智能眼镜视频培训员工并推荐给顾客，涉及 smart glasses，拿不准偏留。edit_history 仅自身。
- **official 100→100（+2/−2 cap）：** RokidGlobal Rokid Color Kickstarter 2130679109135327409；BeatSaber Rock Mixtape 2 已上线 2130664968945074384。丢掉最旧 2 条：MetaVRDevs 2124919669169754306 “What changes in VR development when eyes and hands become the primary input? 👀”；magicleap 2124905061793030381 “A waveguide may meet specifications, but a supplier’s expertise, process, and reliability are also crucial to producing”。
- **media-kol 100→100（+1/−1 cap）：** nathie Meta Lab smart glasses 2130678987395616848。丢掉最旧 1 条：nathie 2123945466383753670 “You agree?”。
- top guid 抽查：official 现为 RokidGlobal 2130679109135327409 / BeatSaber 2130664968945074384 / PICOXR_Dev 2130500321889972729；media-kol 现为 nathie 2130678987395616848 / Dilmerv 2130423335813357715 / Dilmerv 2130365827392385098。
- 上一有变更档：2026-12-09 12:00 BJT official +1（d3125a6）。其后 16:00、20:00 BJT 2026-12-09 无内容变化，未 commit。

## 上一轮有记录：2026-12-09 12:00 BJT

- 预检 18 账号；最新 id 高于上一轮（08:00 BJT 2026-12-09）watermark 且本轮已拉时间线：PICOXR_Dev。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、BeatSaber、ARealityEvent、nathie、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- PICOXR_Dev most_recent 2129463837795717125 → 2130500321889972729。since_id 2129463837795717125 后（含回复/转发）result_count 1，即该最新帖本身：原创引用帖（2026-12-09T03:10:34.000Z）“One developer freezes time. Another brings the past into the present. ⏳”，引用 @xbh_artist 在 PICO Space Pro 上做的时间重叠视频，XR 初筛留下。edit_history 仅自身，无作者编辑。按引用帖格式：t.co 换成被引帖地址，正文末附「引用 @xbh_artist：」+ 被引全文（被引视频链接换成 /video/1）。
- **official 100→100（+1/−1 cap）：** PICOXR_Dev 引用 xbh_artist PICO Space Pro 2130500321889972729。丢掉最旧 1 条：RokidGlobal 2124880667506823225 “Welcome to Rokid City 🌴 6 everyday missions, all easier with Rokid glasses.”
- **media-kol 100 不变**，lastBuildDate 仍为 Wed, 09 Dec 2026 00:09:16 GMT。
- top guid 抽查：official 现为 PICOXR_Dev 2130500321889972729 / magicleap 2130392130216395098 / Play_for_dream 2130361776189407380；media-kol 现为 Dilmerv 2130423335813357715 / Dilmerv 2130365827392385098 / nathie 2130052508165001515。
- 上一有变更档：2026-12-09 08:00 BJT official +2、media-kol +2（543ab38）。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-10 **08:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
