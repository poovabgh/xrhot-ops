# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-11-29 04:12 PST（例行 20:00 BJT 2026-11-29）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Sun, 29 Nov 2026 00:09:32 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Sun, 29 Nov 2026 12:12:08 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-11-29 20:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：Dilmerv。与上一轮 most_recent 相同、未重拉：PICOXR（仍为已合成自回复 2126772538638471653 Winx Club DLC 说明）、BigscreenVR（仍为已合成自回复 2126733280171205100 blog + Black Friday）、RokidGlobal（仍为自回复 Event details 2126342918910980525，已合成进 Glasses Hackathon 2126342685212717557）、MetaVRDevs（仍为转发 2125694388110242184 @8bitbob_dev mixed reality Koi pond / Meta VR Start）、ARealityEvent（仍为转发 2125851316467462419 @realityhackmit Hacker Scholarships）、nathie（仍为纯转发自身旧帖 2126461472289259772 VR gaming has officially peaked）、SadlyItsBradley（仍为对 @OneMoreBenjamin 的回复 2126726439479194090，未收）。equal-watermark 跳过：BeatSaber、getVITURE、htcvive、magicleap、MetaVR_Official、PICOXR_Dev、pimaxofficial、Play_for_dream、VRChat、XREAL_Global。无 most_recent 低于 watermark，未做删帖核对。
- Dilmerv most_recent 2126972582897525218 为对 @dorukanbuilds 的回复（I have done it both ways / fun part beyond any aesthetics），未收。已拉时间线（since_id 2126874706036863321，exclude replies+retweets 后 result_count 3），入库 1：2126964514859983357 Game dev tip for XR devs（长帖全文，抓取/投掷/捏合等核心机制）。丢掉 2 条（12:00 / 16:00 已丢、仍无 XR 提及）：2126904022774747272 首个原型泛建议；2126888923871723740 building in public 泛励志。无自回复需合成。
- **official 100 不变（+0）。**
- **media-kol 100→100（+1/−1 cap）：** Dilmerv Game dev tip for XR devs 👇 2126964514859983357（长帖全文）。丢掉最旧 1 条：Dilmerv 2121857936418889905 I don’t know if I ever shared these photos, but this was the day I rehearsed for my live demo at Meta Connect.。
- top guid 抽查均在（official 不变，现为 PICOXR Winx Club DLC 2126768180123115571（已合成 DLC 说明） / XREAL_Global Concepts AURA 2126738783626207473 / VRChat Virtual Market 2026 Winter 2126737891057402193 / BigscreenVR 2026 VR list 2126732947802001758（已合成 blog / BF sale） / XREAL_Global Gabor AURA 2126647301577843149 / BigscreenVR BF sale 2126409459471950110 / BeatSaber OST 9 streaming 2126378527427613042 / MetaVR_Official Lone Star Showdown 2126376646148010372 / getVITURE Beast Pro 2 Best Buy 2126367271157199084 / XREAL_Global BF deals 2126360766894809462 / PICOXR atom/physics 2126345463531966687 / RokidGlobal Glasses Hackathon 2126342685212717557（已合成 Event details） / pimaxofficial Support Center / YouTube 2126330328172388610 / XREAL_Global Aimi Sekiguchi AURA 2126285156772143410 / BigscreenVR Beyond 2 BF sale 2126093369474748569 / Play_for_dream Thanksgiving 2126013122859221062 / XREAL_Global Thanksgiving 2125998268635115626 / BeatSaber Flameblade 2125978970055135606 / RokidGlobal Thanksgiving 2125972066050757017 / VRChat VRCat V2 2125953646907322831 / XREAL_Global Blender AURA 2125924529704771679 / XREAL_Global Zach Lieberman AURA 短帖 2125849255621636496 / XREAL_Global AURA apoQlar surgery Cain 2125800881421697049 / BigscreenVR Halo Mount 2125772610130829398 / VRChat Holiday Gifting / Hype Train 2125711956757655999（已合成 YouTube） / MetaVR_Official Courtside Spring 2027 2125674090594029966；media-kol 现为 Dilmerv XR core mechanic tip 2126964514859983357 / Dilmerv studio XR video 2126874706036863321 / Dilmerv learning XR dev 2126866258842792118 / Dilmerv YouTube VR/XR tools recap 2126855057291259964 / Dilmerv year recap 2126809630252700079 / Dilmerv Unity XR wrist menu 2126807535671812464 / Dilmerv Codex / Muse / Claude XR dev tips 2126790823824027648 / Dilmerv Meta VR getting started 2126753307255328854（已合成 2 条自回复） / Dilmerv Screenshot Saturday 2126730423275344135 / SadlyItsBradley VR gloves 2126712082175610978 / Dilmerv metavr init 2126707835245408261（已合成 GitHub repo） / Dilmerv mixed reality koi pond quote 2126662568848625776（引用 @8bitbob_dev） / Dilmerv Unity XRI / XR Hands 2126610831609667988（已合成 5 条自回复） / Dilmerv XR simulators 2126568039466328208 / Dilmerv glasses-class 100g 2126550410022298038 / Dilmerv Sphenomenon 2126451174521942146（已合成 @GregMadison details） / Dilmerv Hand Skate gestures 2126428408917742041 / Dilmerv next years in XR 2126383274041749975 / Dilmerv Meta VR Glasses puzzle quote 2126376893016662093 / Dilmerv XR agents examples 2126353069193490892 / Dilmerv developing inside VR 2126300464446624068 / Dilmerv Meta VR Glasses workflows 2126247190381162935 / Dilmerv Meta VR Start submissions 2126165750318571737 / Dilmerv Unite Tokyo glasses reactions 2126150066008129565 / Dilmerv Meta VR CLI checks 2126126411886805144 / nathie GTA 6 in Vice City VR 2126104578647290142（已合成 Source））。
- 上一有变更档：2026-11-29 12:00 BJT official +0；media-kol +3（Dilmerv studio XR video / Dilmerv learning XR dev / Dilmerv YouTube VR/XR tools recap）。16:00 BJT 档无入库、无 commit。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-11-30 **00:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
