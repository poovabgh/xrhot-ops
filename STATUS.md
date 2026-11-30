# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-11-29 20:05 PST（例行 12:00 BJT 2026-11-30）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Mon, 30 Nov 2026 00:06:41 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Mon, 30 Nov 2026 04:05:02 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-11-30 12:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：Dilmerv、SadlyItsBradley。与上一轮 most_recent 相同、未重拉：ARealityEvent（仍为转发 2125851316467462419 @realityhackmit Hacker Scholarships）、MetaVRDevs（仍为转发 2125694388110242184 @8bitbob_dev mixed reality Koi pond / Meta VR Start）、RokidGlobal（仍为自回复 Event details 2126342918910980525，已合成进 Glasses Hackathon 2126342685212717557）、nathie（仍为自回复 Learn more here 2127160076519502237，已合成进 tabletop fishing 2127159474695917691）。equal-watermark 跳过：BeatSaber、BigscreenVR、getVITURE、htcvive、magicleap、MetaVR_Official、PICOXR、PICOXR_Dev、pimaxofficial、Play_for_dream、VRChat、XREAL_Global。无 most_recent 低于 watermark，未做删帖核对。
- Dilmerv most_recent 2127250548722471366 为转发自己的已收录原帖 2126874706036863321（studio ready / XR video）。已拉时间线（since_id 2127175806531039653，exclude replies+retweets 后 result_count 3），入库 2：2127245801235869939 Meta VR Start project gallery（2,105 projects / 7,246 registered devs，已合成自回复 2127246030777602206 The project gallery is now open / https://start-developer-competition-26.devpost.com/project-gallery）；2127224879527153665 ship something small（one scene / one interaction）。另一条为该自回复，不单独入库。conversation 检索：gallery 线程仅这一条自回复；ship something small 线程无 Dilmerv 自回复。
- SadlyItsBradley most_recent 2127238789735305488 为转发 @CircuitLord（Titanfall 2 VR running fully standalone on the Steam Frame）。已拉时间线（since_id 2126712082175610978，exclude replies+retweets 后 result_count 0），无入库。
- **official 100 不变（+0）。**
- **media-kol 100→100（+2/−2 cap）：** Dilmerv Meta VR Start project gallery 2127245801235869939（已合成 The project gallery is now open）；Dilmerv ship something small 2127224879527153665。丢掉最旧 2 条：nathie 2122699884767957370 Gentle Monster just dropped a short film starring Joaquin Phoenix to show off its new smart glasses.；SadlyItsBradley 2122497980120850807 Working on something really crazy。
- top guid 抽查均在（official 现为 BigscreenVR 36 Hours left 2127110783364657656 / PICOXR November's picks 2127070212134457498 / PICOXR Winx Club DLC 2126768180123115571（已合成 DLC 说明） / XREAL_Global Concepts AURA 2126738783626207473 / VRChat Virtual Market 2026 Winter 2126737891057402193 / BigscreenVR 2026 VR list 2126732947802001758（已合成 blog / BF sale） / XREAL_Global Gabor AURA 2126647301577843149 / BigscreenVR BF sale 2126409459471950110 / BeatSaber OST 9 streaming 2126378527427613042 / MetaVR_Official Lone Star Showdown 2126376646148010372 / getVITURE Beast Pro 2 Best Buy 2126367271157199084 / XREAL_Global BF deals 2126360766894809462 / PICOXR atom/physics 2126345463531966687 / RokidGlobal Glasses Hackathon 2126342685212717557（已合成 Event details） / pimaxofficial Support Center / YouTube 2126330328172388610；media-kol 现为 Dilmerv Meta VR Start project gallery 2127245801235869939（已合成 The project gallery is now open） / Dilmerv ship something small 2127224879527153665 / Dilmerv XR agent setup tip 2127175806531039653 / nathie tabletop fishing 2127159474695917691（已合成 Learn more here） / Dilmerv Muse Code MR tabletop 2127130682337964348 / Dilmerv Meta VR Start inspired 2127103884690604115 / Dilmerv Unity CLI vs Meta VR CLI 2127077682756178057 / Dilmerv XR core mechanic tip 2126964514859983357 / Dilmerv studio XR video 2126874706036863321 / Dilmerv learning XR dev 2126866258842792118 / Dilmerv YouTube VR/XR tools recap 2126855057291259964 / Dilmerv year recap 2126809630252700079 / Dilmerv Unity XR wrist menu 2126807535671812464 / Dilmerv Codex / Muse / Claude XR dev tips 2126790823824027648 / Dilmerv Meta VR getting started 2126753307255328854（已合成 2 条自回复） / Dilmerv Screenshot Saturday 2126730423275344135 / SadlyItsBradley VR gloves 2126712082175610978）。
- 上一有变更档：2026-11-30 08:00 BJT official +1（BigscreenVR 36 Hours left BF sale）；media-kol +5（Dilmerv / nathie）。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-11-30 **16:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
