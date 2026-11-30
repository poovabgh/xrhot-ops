# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-11-30 00:11 PST（例行 16:00 BJT 2026-11-30）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Mon, 30 Nov 2026 08:11:10 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Mon, 30 Nov 2026 08:11:10 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-11-30 16:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：Dilmerv、PICOXR_Dev、SadlyItsBradley。与上一轮 most_recent 相同、未重拉：ARealityEvent（仍为转发 2125851316467462419 @realityhackmit Hacker Scholarships）、MetaVRDevs（仍为转发 2125694388110242184 @8bitbob_dev mixed reality Koi pond / Meta VR Start）、RokidGlobal（仍为自回复 Event details 2126342918910980525，已合成进 Glasses Hackathon 2126342685212717557）、nathie（仍为自回复 Learn more here 2127160076519502237，已合成进 tabletop fishing 2127159474695917691）。equal-watermark 跳过：BeatSaber、BigscreenVR、getVITURE、htcvive、magicleap、MetaVR_Official、PICOXR、pimaxofficial、Play_for_dream、VRChat、XREAL_Global。无 most_recent 低于 watermark，未做删帖核对。
- Dilmerv most_recent 2127295404480086189 为回复 @williamprado（gallery 线程 2127245801235869939，Sounds like a great use case for those glasses），不入库。已拉时间线（since_id 2127245801235869939，exclude replies+retweets 后 result_count 2），入库 1：2127281565927391514 将 Meta XR Operator / Meta XR Simulator 设为 OpenXR runtime（Meta VR CLI 1.7+，metavr xrsim runtime activate / status）。另一条 2127246030777602206 为已合成进 gallery 的自回复 The project gallery is now open，不单独入库。conversation 检索：CLI 线程无 Dilmerv 自回复。
- PICOXR_Dev most_recent 即原帖 2127286304065159334。已拉时间线（since_id 2125542244900032734，exclude replies+retweets 后 result_count 1），入库 1：Never opened Unity? Build for PICO anyway（PICO Space Program / PICO CLI + emulator / $50K / Free AI credits / Top 20 fly to San Jose / apply by Feb 1，https://pico-space-program.devpost.com/?utm_source=pico&utm_medium=social&utm_campaign=picospaceprogram26&utm_content=x）。conversation 检索：线程无 PICOXR_Dev 自回复。
- SadlyItsBradley most_recent 即原帖 2127307693186482534 Bringing home a little keepsake from Prague。已拉时间线（since_id 2126712082175610978，exclude replies+retweets 后 result_count 1），入库 1。视频为 MR/空间计算界面：对布拉格公园雕像做高斯溅射扫描（界面可见 Isolating your statue / Finding the statue / Box · drag a face to crop / Removed 3,878 splats · 70,206 left / New · Edit · Export）。conversation 检索：线程无自回复。
- **official 100→100（+1/−1 cap）：** PICOXR_Dev Never opened Unity / PICO Space Program 2127286304065159334。丢掉最旧 1 条：BeatSaber 2122339291300757722 🎮 Play With Us is back!。
- **media-kol 100→100（+2/−2 cap）：** SadlyItsBradley Prague keepsake 2127307693186482534（MR 高斯溅射扫描雕像）；Dilmerv Meta XR Simulator OpenXR runtime 2127281565927391514。丢掉最旧 2 条：SadlyItsBradley 2122769069229346868 A true abomination of nature has just arrived at my door；ARealityEvent 2122721508086976575 In 2020, Ori Inbar “traveled back from 2030” on the AWE stage to predict SPAI: spatial computing + AI, intertwined. 🎥。
- top guid 抽查均在（official 现为 PICOXR_Dev Never opened Unity / PICO Space Program 2127286304065159334 / BigscreenVR 36 Hours left 2127110783364657656 / PICOXR November's picks 2127070212134457498 / PICOXR Winx Club DLC 2126768180123115571（已合成 DLC 说明） / XREAL_Global Concepts AURA 2126738783626207473 / VRChat Virtual Market 2026 Winter 2126737891057402193 / BigscreenVR 2026 VR list 2126732947802001758（已合成 blog / BF sale） / XREAL_Global Gabor AURA 2126647301577843149 / BigscreenVR BF sale 2126409459471950110 / BeatSaber OST 9 streaming 2126378527427613042 / MetaVR_Official Lone Star Showdown 2126376646148010372 / getVITURE Beast Pro 2 Best Buy 2126367271157199084 / XREAL_Global BF deals 2126360766894809462 / PICOXR atom/physics 2126345463531966687 / RokidGlobal Glasses Hackathon 2126342685212717557（已合成 Event details） / pimaxofficial Support Center / YouTube 2126330328172388610；media-kol 现为 SadlyItsBradley Prague keepsake 2127307693186482534 / Dilmerv Meta XR Simulator OpenXR runtime 2127281565927391514 / Dilmerv Meta VR Start project gallery 2127245801235869939（已合成 The project gallery is now open） / Dilmerv ship something small 2127224879527153665 / Dilmerv XR agent setup tip 2127175806531039653 / nathie tabletop fishing 2127159474695917691（已合成 Learn more here） / Dilmerv Muse Code MR tabletop 2127130682337964348 / Dilmerv Meta VR Start inspired 2127103884690604115 / Dilmerv Unity CLI vs Meta VR CLI 2127077682756178057 / Dilmerv XR core mechanic tip 2126964514859983357 / Dilmerv studio XR video 2126874706036863321 / Dilmerv learning XR dev 2126866258842792118 / Dilmerv YouTube VR/XR tools recap 2126855057291259964 / Dilmerv year recap 2126809630252700079 / Dilmerv Unity XR wrist menu 2126807535671812464 / Dilmerv Codex / Muse / Claude XR dev tips 2126790823824027648 / Dilmerv Meta VR getting started 2126753307255328854（已合成 2 条自回复） / Dilmerv Screenshot Saturday 2126730423275344135）。
- 上一有变更档：2026-11-30 12:00 BJT official +0；media-kol +2（Dilmerv Meta VR Start project gallery / Dilmerv ship something small）。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-11-30 **20:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
