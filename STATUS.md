# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-01 08:14 PST（例行 00:00 BJT 2026-12-02）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Tue, 01 Dec 2026 16:14:47 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Tue, 01 Dec 2026 16:14:47 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-02 00:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：MetaVRDevs、getVITURE、magicleap、nathie、Dilmerv。与上一轮 most_recent 相同、未重拉：MetaVR_Official（仍为回复 2127439374685966662 @VRCatalans We love the way you think.）、BigscreenVR（仍为自回复 2127493170095370391 store link）、XREAL_Global（仍为转发 2127671709876772926 @takku_4331 XREAL AURA charging dock 3DP）、RokidGlobal（仍为转发 2127674118858522899 @teslaownersSV Rokid AI Glasses Style Holiday Sale）、ARealityEvent（仍为转发 2125851316467462419 @realityhackmit Hacker Scholarships）、SadlyItsBradley（仍为回复 2127687156508549186 @Dylovell，位于已入库 Prague keepsake 2127307693186482534 线程，上次拉时间线 result_count 0）。equal-watermark 跳过：PICOXR、PICOXR_Dev、htcvive、pimaxofficial、Play_for_dream、VRChat、BeatSaber。无 most_recent 低于 watermark，未做删帖核对。
- MetaVRDevs most_recent 2127786105261129885 为回复 @SylvanShen @armandsumo Looking forward to trying this out, congrats on your submission!，不入库。已拉时间线（since_id 2127466488475099519，exclude replies+retweets 后 result_count 0），无新原创可入库。
- getVITURE most_recent 即原帖 2127794876611698818 ⚔️ 5 TGA nominations deserve more than a small screen.（VITURE × @pbzero_official Phantom Beast 174" / @mygamesir G7 Pro 8K PC Phantom Blade Zero Edition / http://viture.com/phantombeast）。已拉时间线（since_id 2127473989991743725，exclude replies+retweets 后 result_count 1），入库 1。conversation 检索：该新根线程无 getVITURE 自回复。
- magicleap most_recent 即原帖 2127750814337040542 Big news: Texas HQ + advanced waveguide manufacturing facility（Pflugerville / 167,000 sq. ft. / 年产能 8–10M waveguides / AI display glasses；全文含新闻稿 https://www.magicleap.com/newsroom/magic-leap-moves-headquarters-to-texas）。已拉时间线（since_id 2124905061793030381，exclude replies+retweets 后 result_count 1），入库 1。conversation 检索：该新根线程无 magicleap 自回复。
- nathie most_recent 2127770083934208226 为回复 @GAMERTAGVR GTA 6，不入库。已拉时间线（since_id 2127438180995760215，exclude replies+retweets 后 result_count 0），无新原创可入库。
- Dilmerv most_recent 2127790940752605326 为回复 @martydudeVR Great move!，不入库。已拉时间线（since_id 2127436911484850477，exclude replies+retweets 后 result_count 2）：新原帖 2127780714884301187 📣 Hey all, I’ve officially retired all courses at Learn XR.（agentic migration / http://LearnXR.io / 将继续与开发者社区分享 XR），入库 1；另一条 2127437312518938938 为已合成进 Arcade Hoops 的自回复 Try it completely for free，不单独入库。conversation 检索：新根线程无 Dilmerv 自回复。
- **official 100→100（+2/−2 cap）：** getVITURE ⚔️ 5 TGA nominations deserve more than a small screen. 2127794876611698818（VITURE × Phantom Beast 174" / GameSir G7 Pro）；magicleap Big news Texas HQ / waveguide facility 2127750814337040542（Pflugerville / 8–10M waveguides / AI display glasses）。丢掉最旧 2 条：MetaVR_Official 2122828030414668144 IT'S HERE! 💥 OST 9 just landed in @BeatSaber. / MetaVRDevs 2122806546870739142 Meta VR Glasses arrive spring 2027.。
- **media-kol 100→100（+1/−1 cap）：** Dilmerv 📣 Hey all, I’ve officially retired all courses at Learn XR. 2127780714884301187（LearnXR.io / agentic migration）。丢掉最旧 1 条：Dilmerv 2122930855438057722 Looking forward to testing Puzzleform!。
- top guid 抽查均在（official 现为 getVITURE 5 TGA nominations / Phantom Beast 2127794876611698818 / magicleap Texas HQ waveguides 2127750814337040542 / PICOXR_Dev freeze-time app / PICO Space Program 2127698546845798783 / XREAL_Global Dan Gorelick AURA instrument 2127614426672967999 / pimaxofficial OpenMR 2127585821687726174 / BigscreenVR Only 12 Hours Left 2127492763239534805（已合成 store link） / getVITURE WIRED The Beast 2127473989991743725 / getVITURE FINAL HOURS 2127467305105781015 / MetaVRDevs hand interactions 2127466488475099519 / getVITURE IGN Beast 2127459201392005628 / htcvive VIVE Eagle 2127453891704836417 / XREAL_Global LAST CALL 2127447781585396049 / PICOXR Left your controllers / PICO 4 Ultra see-through 2127432642865901810 / RokidGlobal Last chance Cyber Monday 2127432471214281200 / PICOXR PICO Space Program 引用帖 2127385741693276382 / RokidGlobal Open Day Seoul 2127383643945312616 / PICOXR_Dev Never opened Unity / PICO Space Program 2127286304065159334 / BigscreenVR 36 Hours left 2127110783364657656 / PICOXR November's picks 2127070212134457498 / PICOXR Winx Club DLC 2126768180123115571（已合成 DLC 说明） / XREAL_Global Concepts AURA 2126738783626207473 / VRChat Virtual Market 2026 Winter 2126737891057402193 / BigscreenVR 2026 VR list 2126732947802001758（已合成 blog / BF sale） / XREAL_Global Gabor AURA 2126647301577843149 / BigscreenVR BF sale 2126409459471950110 / BeatSaber OST 9 streaming 2126378527427613042 / MetaVR_Official Lone Star Showdown 2126376646148010372；media-kol 现为 Dilmerv retired Learn XR courses 2127780714884301187 / nathie testing tech 2127438180995760215 / Dilmerv Arcade Hoops 2127436911484850477（已合成 Try it for free） / Dilmerv Meta Spatial Anchors 2127402547166015652 / Dilmerv EnvironmentRaycastManager 2127377137178980521 / SadlyItsBradley Prague keepsake 2127307693186482534 / Dilmerv Meta XR Simulator OpenXR runtime 2127281565927391514 / Dilmerv Meta VR Start project gallery 2127245801235869939（已合成 The project gallery is now open） / Dilmerv ship something small 2127224879527153665 / Dilmerv XR agent setup tip 2127175806531039653 / nathie tabletop fishing 2127159474695917691（已合成 Learn more here） / Dilmerv Muse Code MR tabletop 2127130682337964348 / Dilmerv Meta VR Start inspired 2127103884690604115 / Dilmerv Unity CLI vs Meta VR CLI 2127077682756178057 / Dilmerv XR core mechanic tip 2126964514859983357 / Dilmerv studio XR video 2126874706036863321 / Dilmerv learning XR dev 2126866258842792118 / Dilmerv YouTube VR/XR tools recap 2126855057291259964 / Dilmerv year recap 2126809630252700079 / Dilmerv Unity XR wrist menu 2126807535671812464 / Dilmerv Codex / Muse / Claude XR dev tips 2126790823824027648 / Dilmerv Meta VR getting started 2126753307255328854（已合成 2 条自回复） / Dilmerv Screenshot Saturday 2126730423275344135）。
- 上一有变更档：2026-12-01 20:00 BJT official +1（PICOXR_Dev freeze-time app / PICO Space Program）；media-kol +0。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-02 **08:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
