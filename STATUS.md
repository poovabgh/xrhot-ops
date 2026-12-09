# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-08 16:10 PST（例行 08:00 BJT 2026-12-09）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Wed, 09 Dec 2026 00:09:16 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Wed, 09 Dec 2026 00:09:16 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-09 08:00 BJT

- 预检 18 账号；最新 id 高于上一轮（00:00 BJT 2026-12-09）watermark 且本轮已拉时间线：MetaVRDevs、getVITURE、Play_for_dream、magicleap、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、pimaxofficial、VRChat、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- MetaVRDevs most_recent 2128606762936979515 → 2130433632309551117，最新帖是转发 Dilmerv 2130423335813357715；since_id 后 exclude replies+retweets result_count 0；不入库。
- getVITURE most_recent 2130315755178566124 → 2130420603056492926，最新帖是回复 @Cyber_Phoenix01；exclude replies+retweets result_count 0；不入库。
- nathie most_recent 2130052508165001515 → 2130384775060058593，最新帖是回复 @Camouflaj；exclude replies+retweets result_count 0；不入库。
- SadlyItsBradley most_recent 2130314229949288520 → 2130439108170600868，最新帖是转发 @NoahVerrier 油画；exclude replies+retweets 得到原创 2130384807259713626（2026-12-08T19:31:33.000Z）“Steam is THIS QUICK to start moving to post-quantum cryptography..”，内容为 Steam 后量子密码，非 XR；初筛丢弃。
- Play_for_dream most_recent 2127825058198425869 → 2130361776189407380，原创（2026-12-08T18:00:02.000Z）VRChat 友谊/社区，XR 初筛留下。edit_history 仅自身。
- magicleap most_recent 2127750814337040542 → 2130392130216395098，原创（2026-12-08T20:00:39.000Z）CES / AR glasses，XR 初筛留下。edit_history 仅自身。
- Dilmerv most_recent 2130010786403889248 → 2130431219598803249。exclude replies+retweets 得到：原创根帖 2130423335813357715（2026-12-08T22:04:39.000Z）Meta VR Start Developer Competition 2026 + 自回复 2130423339609125064（Tune in December 11），以及原创 2130365827392385098（2026-12-08T18:16:08.000Z）Meta VR Glasses Spring 2027。最新 2130431219598803249 是回复 @SOwashington26，不并入串帖。根帖+自回复按「自己的串帖合成一条」合成入库 1 条（guid=根帖 2130423335813357715）；另一条原创单独入库。各条 edit_history 仅自身，无作者编辑。
- **official 100→100（+2/−2 cap）：** magicleap CES AR glasses 2130392130216395098；Play_for_dream VRChat 2130361776189407380。丢掉最旧 2 条：pimaxofficial 2124782743481356412 “Meet the Pimax team (and our headsets) at booth #20954, Las Vegas, Jan 6–9.”；BigscreenVR 2124642491962159137 “Tomorrow.”
- **media-kol 100→100（+2/−2 cap）：** Dilmerv Meta VR Start thread 2130423335813357715；Dilmerv Meta VR Glasses Spring 2027 2130365827392385098。丢掉最旧 2 条：SadlyItsBradley 2123871085892620743 “Letting your toddler interact with your little CV enabled Christmas tree lights is cute 🥹”；nathie 2123860708870021372 “This VR app turns vacuuming into a video game.”
- top guid 抽查：official 现为 magicleap 2130392130216395098 / Play_for_dream 2130361776189407380 / RokidGlobal 2130239408196690158；media-kol 现为 Dilmerv 2130423335813357715 / Dilmerv 2130365827392385098 / nathie 2130052508165001515。
- 上一有变更档：2026-12-08 20:00 BJT official +1（965500c）。00:00 BJT 2026-12-09 无变更、未 commit。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-09 **12:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
