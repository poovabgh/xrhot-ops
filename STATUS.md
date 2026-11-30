# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-11-30 08:14 PST（例行 00:00 BJT 2026-12-01）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Mon, 30 Nov 2026 16:14:20 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Mon, 30 Nov 2026 16:14:20 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-01 00:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：PICOXR、RokidGlobal、Dilmerv、SadlyItsBradley。与上一轮 most_recent 相同、未重拉：ARealityEvent（仍为转发 2125851316467462419 @realityhackmit Hacker Scholarships）、MetaVRDevs（仍为转发 2125694388110242184 @8bitbob_dev mixed reality Koi pond / Meta VR Start）、nathie（仍为自回复 Learn more here 2127160076519502237，已合成进 tabletop fishing 2127159474695917691）。equal-watermark 跳过：BeatSaber、BigscreenVR、getVITURE、htcvive、magicleap、MetaVR_Official、PICOXR_Dev、pimaxofficial、Play_for_dream、VRChat、XREAL_Global。无 most_recent 低于 watermark，未做删帖核对。
- PICOXR most_recent 即原帖 2127432642865901810 Left your controllers on the table?（PICO 4 Ultra virtual see-through）。已拉时间线（since_id 2127070212134457498，exclude replies+retweets 后 result_count 2），入库 2：上述 see-through 帖；以及 2127385741693276382 Don't miss the opportunity to be part of the PICO Space Program!（引用已入库的 PICOXR_Dev 2127286304065159334）。conversation 检索：两条新根线程均无 PICOXR 自回复。
- RokidGlobal most_recent 即原帖 2127432471214281200 Last chance / Cyber Monday（Flash Sale 至 Dec 1, 11:59 PM PST，https://global.rokid.com/pages/rokid-bfcm-2026?utm_source=x&utm_medium=social&utm_campaign=bf2026）。已拉时间线（since_id 2126342685212717557，exclude replies+retweets 后 result_count 3），入库 2：上述 Cyber Monday 帖，以及 2127383643945312616 Rokid Open Day Seoul 2026 is a wrap。另一条 2126342918910980525 为已合成进 Glasses Hackathon 的自回复 Event details，不单独入库。conversation 检索：两条新根线程均无 RokidGlobal 自回复。
- Dilmerv most_recent 2127421481189810571 为回复 @AndyFidel_（😉👏），不入库。已拉时间线（since_id 2127281565927391514，exclude replies+retweets 后 result_count 3），入库 2：2127402547166015652 Meta Spatial Anchors / SaveAnchorAsync 持久化定位；2127377137178980521 EnvironmentRaycastManager 用 live depth 在真实表面放置内容（无需 Scene Model scan）。丢弃 2127334410001211744 iPhone Duo 帖（Muse + Codex / CapCut；XR 只作为背景「editing XR dev videos」），与 20:00 BJT 轮判定一致，不入库。conversation 检索：两条新根线程均无 Dilmerv 自回复。
- SadlyItsBradley most_recent 2127385634482606319 为转发 @SquingleGame Squingle Arcade / Apple Vision Pro，不入库。已拉时间线（since_id 2127307693186482534，exclude replies+retweets 后 result_count 0），无新原创可入库。
- **official 100→100（+4/−4 cap）：** PICOXR Left your controllers on the table? / PICO 4 Ultra virtual see-through 2127432642865901810；RokidGlobal Last chance / Cyber Monday 2127432471214281200；PICOXR Don't miss the opportunity / PICO Space Program 引用帖 2127385741693276382；RokidGlobal Rokid Open Day Seoul 2026 is a wrap 2127383643945312616。丢掉最旧 4 条：MetaVRDevs 2122390890492944416 You still have time to finish your Meta VR Start Developer Competition entry. 🏆；VRChat 2122386338687095004 A special bundle packed with items inspired by the Guilty Kiss Musical Performance!；XREAL_Global 2122360095136768057 New York got hands-on with XREAL AURA. 🗽；RokidGlobal 2122343943870296403 The book has been busy. 📖👓。
- **media-kol 100→100（+2/−2 cap）：** Dilmerv Meta Spatial Anchors / SaveAnchorAsync 2127402547166015652；Dilmerv EnvironmentRaycastManager / live depth 2127377137178980521。丢掉最旧 2 条：Dilmerv 2122880029013004659 I interviewed a couple of people yesterday at Unity Unite Tokyo 🇯🇵 after they tried Meta VR Glasses for the first time, ；nathie 2122800548990910562 These are the nominees for VR Game of the Year.。
- top guid 抽查均在（official 现为 PICOXR Left your controllers / PICO 4 Ultra see-through 2127432642865901810 / RokidGlobal Last chance Cyber Monday 2127432471214281200 / PICOXR PICO Space Program 引用帖 2127385741693276382 / RokidGlobal Open Day Seoul 2127383643945312616 / PICOXR_Dev Never opened Unity / PICO Space Program 2127286304065159334 / BigscreenVR 36 Hours left 2127110783364657656 / PICOXR November's picks 2127070212134457498 / PICOXR Winx Club DLC 2126768180123115571（已合成 DLC 说明） / XREAL_Global Concepts AURA 2126738783626207473 / VRChat Virtual Market 2026 Winter 2126737891057402193 / BigscreenVR 2026 VR list 2126732947802001758（已合成 blog / BF sale） / XREAL_Global Gabor AURA 2126647301577843149 / BigscreenVR BF sale 2126409459471950110 / BeatSaber OST 9 streaming 2126378527427613042 / MetaVR_Official Lone Star Showdown 2126376646148010372 / getVITURE Beast Pro 2 Best Buy 2126367271157199084 / XREAL_Global BF deals 2126360766894809462 / PICOXR atom/physics 2126345463531966687 / RokidGlobal Glasses Hackathon 2126342685212717557（已合成 Event details） / pimaxofficial Support Center / YouTube 2126330328172388610；media-kol 现为 Dilmerv Meta Spatial Anchors 2127402547166015652 / Dilmerv EnvironmentRaycastManager 2127377137178980521 / SadlyItsBradley Prague keepsake 2127307693186482534 / Dilmerv Meta XR Simulator OpenXR runtime 2127281565927391514 / Dilmerv Meta VR Start project gallery 2127245801235869939（已合成 The project gallery is now open） / Dilmerv ship something small 2127224879527153665 / Dilmerv XR agent setup tip 2127175806531039653 / nathie tabletop fishing 2127159474695917691（已合成 Learn more here） / Dilmerv Muse Code MR tabletop 2127130682337964348 / Dilmerv Meta VR Start inspired 2127103884690604115 / Dilmerv Unity CLI vs Meta VR CLI 2127077682756178057 / Dilmerv XR core mechanic tip 2126964514859983357 / Dilmerv studio XR video 2126874706036863321 / Dilmerv learning XR dev 2126866258842792118 / Dilmerv YouTube VR/XR tools recap 2126855057291259964 / Dilmerv year recap 2126809630252700079 / Dilmerv Unity XR wrist menu 2126807535671812464 / Dilmerv Codex / Muse / Claude XR dev tips 2126790823824027648 / Dilmerv Meta VR getting started 2126753307255328854（已合成 2 条自回复） / Dilmerv Screenshot Saturday 2126730423275344135）。
- 上一有变更档：2026-11-30 16:00 BJT official +1（PICOXR_Dev PICO Space Program）；media-kol +2（SadlyItsBradley Prague statue splat / Dilmerv Meta XR Simulator runtime）。2026-11-30 20:00 BJT 预检后无新入库、无删帖、无作者编辑，未 commit。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-01 **08:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
