# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-11-28 20:05 PST（例行 12:00 BJT 2026-11-29）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Sun, 29 Nov 2026 00:09:32 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Sun, 29 Nov 2026 04:05:07 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-11-29 12:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：Dilmerv。与上一轮 most_recent 相同、未重拉：PICOXR（仍为已合成自回复 2126772538638471653 Winx Club DLC 说明）、BigscreenVR（仍为已合成自回复 2126733280171205100 blog + Black Friday）、RokidGlobal（仍为自回复 Event details 2126342918910980525，已合成进 Glasses Hackathon 2126342685212717557）、MetaVRDevs（仍为转发 2125694388110242184 @8bitbob_dev mixed reality Koi pond / Meta VR Start）、ARealityEvent（仍为转发 2125851316467462419 @realityhackmit Hacker Scholarships）、nathie（仍为纯转发自身旧帖 2126461472289259772 VR gaming has officially peaked）、SadlyItsBradley（仍为对 @OneMoreBenjamin 的回复 2126726439479194090，未收）。equal-watermark 跳过：XREAL_Global、VRChat、BeatSaber、MetaVR_Official、getVITURE、pimaxofficial、Play_for_dream、PICOXR_Dev、htcvive、magicleap。无 most_recent 低于 watermark，未做删帖核对。
- Dilmerv most_recent 2126888923871723740 为无 XR 提及的泛励志帖（10+ years of building in public / ship the project），已拉时间线（since_id 2126809630252700079，exclude replies+retweets 后 result_count 4），入库 3：2126874706036863321 准备拍摄新的 XR 视频（工作室布景）；2126866258842792118 If you're learning XR dev…；2126855057291259964 将录制 Meta for Developers YouTube 频道今年 VR/XR dev tools 回顾并谈 Meta VR Glasses（长帖全文）。丢掉 1 条：2126888923871723740 无 XR 提及的 building in public 泛励志。另有对他人回复未收（@edsonsims / @gnikhil335 / @NastroScourge / @notmetloub / @Aranir_Swift / @c0nde）。无自回复需合成。
- **official 100 不变（+0）。**
- **media-kol 100→100（+3/−3 cap）：** Dilmerv Well, I got the studio ready to shoot a new XR video tomorrow. 2126874706036863321；Dilmerv If you're learning XR dev and it feels hard right now, that's a good sign. 2126866258842792118；Dilmerv YouTube recap of VR/XR dev tools / Meta VR Glasses 2126855057291259964（长帖全文）。丢掉最旧 3 条：Dilmerv 2121854138447167780 To everyone spending countless hours figuring out new interactions, optimizing performance, and building experiences for / Dilmerv 2121763034540474856 To everyone building for the next generation of VR/MR devices, keep going! / nathie 2121672773257035943 Here's a screenshot of my YouTube channel from 10 years ago.。
- top guid 抽查均在（official 不变，现为 PICOXR Winx Club DLC 2126768180123115571（已合成 DLC 说明） / XREAL_Global Concepts AURA 2126738783626207473 / VRChat Virtual Market 2026 Winter 2126737891057402193 / BigscreenVR 2026 VR list 2126732947802001758（已合成 blog / BF sale） / XREAL_Global Gabor AURA 2126647301577843149 / BigscreenVR BF sale 2126409459471950110 / BeatSaber OST 9 streaming 2126378527427613042 / MetaVR_Official Lone Star Showdown 2126376646148010372 / getVITURE Beast Pro 2 Best Buy 2126367271157199084 / XREAL_Global BF deals 2126360766894809462 / PICOXR atom/physics 2126345463531966687 / RokidGlobal Glasses Hackathon 2126342685212717557（已合成 Event details） / pimaxofficial Support Center / YouTube 2126330328172388610 / XREAL_Global Aimi Sekiguchi AURA 2126285156772143410 / BigscreenVR Beyond 2 BF sale 2126093369474748569 / Play_for_dream Thanksgiving 2126013122859221062 / XREAL_Global Thanksgiving 2125998268635115626 / BeatSaber Flameblade 2125978970055135606 / RokidGlobal Thanksgiving 2125972066050757017 / VRChat VRCat V2 2125953646907322831 / XREAL_Global Blender AURA 2125924529704771679 / XREAL_Global Zach Lieberman AURA 短帖 2125849255621636496 / XREAL_Global AURA apoQlar surgery Cain 2125800881421697049 / BigscreenVR Halo Mount 2125772610130829398 / VRChat Holiday Gifting / Hype Train 2125711956757655999（已合成 YouTube） / MetaVR_Official Courtside Spring 2027 2125674090594029966；media-kol 现为 Dilmerv studio XR video 2126874706036863321 / Dilmerv learning XR dev 2126866258842792118 / Dilmerv YouTube VR/XR tools recap 2126855057291259964 / Dilmerv year recap 2126809630252700079 / Dilmerv Unity XR wrist menu 2126807535671812464 / Dilmerv Codex / Muse / Claude XR dev tips 2126790823824027648 / Dilmerv Meta VR getting started 2126753307255328854（已合成 2 条自回复） / Dilmerv Screenshot Saturday 2126730423275344135 / SadlyItsBradley VR gloves 2126712082175610978 / Dilmerv metavr init 2126707835245408261（已合成 GitHub repo） / Dilmerv mixed reality koi pond quote 2126662568848625776（引用 @8bitbob_dev） / Dilmerv Unity XRI / XR Hands 2126610831609667988（已合成 5 条自回复） / Dilmerv XR simulators 2126568039466328208 / Dilmerv glasses-class 100g 2126550410022298038 / Dilmerv Sphenomenon 2126451174521942146（已合成 @GregMadison details） / Dilmerv Hand Skate gestures 2126428408917742041 / Dilmerv next years in XR 2126383274041749975 / Dilmerv Meta VR Glasses puzzle quote 2126376893016662093 / Dilmerv XR agents examples 2126353069193490892 / Dilmerv developing inside VR 2126300464446624068 / Dilmerv Meta VR Glasses workflows 2126247190381162935 / Dilmerv Meta VR Start submissions 2126165750318571737 / Dilmerv Unite Tokyo glasses reactions 2126150066008129565 / Dilmerv Meta VR CLI checks 2126126411886805144 / nathie GTA 6 in Vice City VR 2126104578647290142（已合成 Source））。
- 上一有变更档：2026-11-29 08:00 BJT official +4（PICOXR Winx Club DLC / XREAL_Global Concepts AURA / VRChat Virtual Market Winter / BigscreenVR 2026 VR list）；media-kol +6（Dilmerv year recap / wrist menu / Codex tips / Meta VR getting started / Screenshot Saturday / SadlyItsBradley VR gloves）。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-11-29 **16:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
