# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-08 04:02 PST（例行 20:00 BJT 2026-12-08）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Tue, 08 Dec 2026 12:02:43 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Tue, 08 Dec 2026 00:17:23 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-08 20:00 BJT

- 预检 18 账号；最新 id 高于上一轮（16:00 BJT 2026-12-08）watermark 且本轮已拉时间线：RokidGlobal。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、BeatSaber、ARealityEvent、nathie、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- RokidGlobal most_recent 2128314713671131138 → 2130239908870869490。该最新帖是根帖 2130239408196690158 的自回复（What's one test we're missing?）。conversation 2130239408196690158 内 Rokid 自有帖共 9 条：根帖原创 2130239408196690158（2026-12-08T09:53:47.000Z）“Last week we asked what would make you reach for AI glasses every morning.” + 8 条自回复（2130239566481395836、2130239740159131826、2130239766511993241、2130239804910813493、2130239821666984388、2130239839320916469、2130239866713907459、2130239908870869490）。内容为 Rokid Glasses / AI 眼镜能做什么与后续测试，XR 初筛留下，按「自己的串帖合成一条」合成入库 1 条（guid=根帖 2130239408196690158）。各条 edit_history 仅自身，无作者编辑。
- **official 100→100（+1/−1 cap）：** RokidGlobal AI glasses thread 2130239408196690158。丢掉最旧 1 条：BeatSaber 2124546961587966204 🍍 "One of Us" by @pineappleCITI…
- **media-kol 100 不变**，lastBuildDate 仍为 Tue, 08 Dec 2026 00:17:23 GMT。
- top guid 抽查：official 现为 RokidGlobal 2130239408196690158 / BeatSaber 2129994410825830764 / getVITURE 2129984288741372388；media-kol 现为 nathie 2130052508165001515 / Dilmerv 2129974989264941176 / SadlyItsBradley 2129431248510861680。
- 上一有变更档：2026-12-08 08:00 BJT official +2、media-kol +2（efbfd50）。12:00 与 16:00 BJT 2026-12-08 无变更、未 commit。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-09 **00:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
