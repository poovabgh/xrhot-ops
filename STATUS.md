# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-08 20:04 PST（例行 12:00 BJT 2026-12-09）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Wed, 09 Dec 2026 04:03:54 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Wed, 09 Dec 2026 00:09:16 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-09 12:00 BJT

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

下一例行节点（北京时间）：2026-12-09 **16:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
