# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-10 08:10 PST（例行 00:00 BJT 2026-12-11）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Thu, 10 Dec 2026 16:10:00 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Thu, 10 Dec 2026 04:10:40 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-11 00:00 BJT

- 预检 18 账号；最新 id 高于上一轮（20:00 BJT 2026-12-10）watermark 且本轮已拉时间线：RokidGlobal、getVITURE、VRChat、BeatSaber、nathie、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、pimaxofficial、Play_for_dream、magicleap、ARealityEvent、Dilmerv。无 most_recent 低于 watermark，未做删帖核对。
- RokidGlobal most_recent 2130866009859088858 → 2131041252187525520。since_id 后原创 1 条：2131041252187525520（2026-12-10T15:00:02.000Z）“Gift the future. 🎁”，Rokid glasses 节日季最高 60% 折扣至 12 月 23 日，XR 眼镜促销，初筛留下。edit_history 仅自身，无作者编辑。t.co 换成 global.rokid.com 真实地址，附图换成 /photo/1。
- getVITURE most_recent 2130420603056492926 → 2131054697461039227。该最新 id 是回复 @TheChrissyHQ（仅动图），不收。since_id 后共 5 条：原创 1 条 2131026151262900290（2026-12-10T14:00:01.000Z）“Upgrade your Kiroshis, choom!”，VITURE Luma Cyber Ultra × Cyberpunk: Edgerunners 2 Collector's Edition 开售、$599，XR/AR 眼镜产品，初筛留下；其自回复 2131028471098864023（收藏套装内容）合成进该条。其余 3 条均为回复别人（2131054697461039227 回复 @TheChrissyHQ、2131054475586474046 回复 @CapsLockKeyon、2131053906067128736 回复 @CobeagaJavier），不收。edit_history 仅自身。链接 t.co 换成 cyberpunk.viture.com，视频换成 /video/1，自回复附图换成 /photo/1。
- VRChat most_recent 2130709647862423571 → 2131035189400723708。since_id 后原创 1 条：2131035189400723708（2026-12-10T14:35:56.000Z）“Get your free Santa Hat Accessory in VRChat!”，VRChat 免费圣诞帽配饰至 12 月 30 日，VRChat 应用内容，初筛留下。edit_history 仅自身。视频 t.co 换成 /video/1。
- BeatSaber most_recent 2130993009495875908 → 2131025727214526651。since_id 后原创 1 条：2131025727214526651（2026-12-10T13:58:20.000Z）“The music video for Duality features dozens of Slipknot fans destroying the house around them.”，借 Slipknot MV 提醒玩 Rock Mixtape 2: Heavy Hitters 时注意周围环境，Beat Saber 曲包内容，初筛留下。edit_history 仅自身。视频 t.co 换成 /video/1。
- nathie most_recent 2130812799790247973 → 2131039465074499798。该最新 id 是回复 @izadi_shahram “Lets go!”，回复别人不收；since_id 后无其他帖。
- SadlyItsBradley most_recent 2130904128800862438 → 2131024710997770579。该最新 id 是回复 @GlitchyMagic_ “It’s getting close”（在头显 SLAM × LiDAR 帖会话内），回复别人不收；since_id 后无其他帖。
- **official 100→100（+4/−4 cap）：** RokidGlobal 节日季 Rokid glasses 折扣 2131041252187525520；VRChat 免费圣诞帽配饰 2131035189400723708；getVITURE Luma Cyber Ultra × Cyberpunk Edgerunners 2 收藏版 2131026151262900290（合成自回复 2131028471098864023）；BeatSaber Duality MV / Rock Mixtape 2 2131025727214526651。丢掉最旧 4 条：getVITURE 2125286785030947309 “Vice City, but private. 🌴”；XREAL_Global 2125182442470531128 “For Nikk, "what if?" is a reason to start building.”；XREAL_Global 2125130454999146957 “New York got hands-on with XREAL AURA. 🗽”；VRChat 2125008814835446137 “Bigscreen has a Black Friday sale!”。
- **media-kol 100 不变**，lastBuildDate 仍为 Thu, 10 Dec 2026 04:10:40 GMT。
- top guid 抽查：official 现为 RokidGlobal 2131041252187525520 / VRChat 2131035189400723708 / getVITURE 2131026151262900290；media-kol 现为 SadlyItsBradley 2130872843898667290 / Dilmerv 2130780236879163584 / SadlyItsBradley 2130756065830596821。
- 上一有变更档：2026-12-10 20:00 BJT official +2（c5fc23d）。

## 上一轮有记录：2026-12-10 20:00 BJT

- 预检 18 账号；最新 id 高于上一轮（16:00 BJT 2026-12-10）watermark 且本轮已核查：XREAL_Global、pimaxofficial、BeatSaber。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、RokidGlobal、getVITURE、Play_for_dream、magicleap、VRChat、ARealityEvent、nathie、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。16:00 BJT 2026-12-10 档无内容变化，未 commit。
- pimaxofficial most_recent 2129855808498282976 → 2130978642239115310。since_id 后原创 1 条：2130978642239115310（2026-12-10T10:51:14.000Z）“Face tracking is here for Pimax Dream Air, Dream Air SE, and the Crystal series.”，Paper_Tracker 为 Pimax 头显推出面部追踪套件，XR 设备/追踪内容，初筛留下。会话内无自回复。edit_history 仅自身，无作者编辑。博客 t.co 换成 store.pimax.com 真实地址，附图换成 /photo/1。
- XREAL_Global most_recent 2130552866255614232 → 2130947187932869076。账号时间线 since_id 后 result_count 0（自 2026-12-10T00:00:00Z 起亦为 0），搜索 from:XREAL_Global 也未返回该帖；按 id 取到原创 2130947187932869076（2026-12-10T08:46:15.000Z）“Powered by Android XR, XREAL AURA combines millions of your favorite apps from Google Play, over 100 experiences made for XR, and real-time help from Gemini in one portable experience.”，公开可嵌入，卡片落地链带 utm_medium=cpc 与 TwitterAds。正文讲 Android XR 与 XREAL AURA，XR 内容；规则为拿不准留下、不因宣传/广告丢掉，故收录。edit_history 仅自身。标题按 120 字截断。
- BeatSaber most_recent 2130727352149663862 → 2130993009495875908。该最新 id 是回复 @BeatToDeath1 “Happy happy 🥰”，回复别人不收；since_id 后无其他帖。
- **official 100→100（+2/−2 cap）：** pimaxofficial Paper_Tracker 面部追踪 2130978642239115310；XREAL_Global Android XR / XREAL AURA 2130947187932869076。丢掉最旧 2 条：MetaVR_Official 2124977157596381527 “Simple design. Big impression.”；MetaVRDevs 2124954802350407798 “Follow @Dilmerv through a Unity build for Meta VR Glasses. 🕶️🛠️”。
- **media-kol 100 不变**，lastBuildDate 仍为 Thu, 10 Dec 2026 04:10:40 GMT。
- top guid 抽查：official 现为 pimaxofficial 2130978642239115310 / XREAL_Global 2130947187932869076 / MetaVRDevs 2130739696011776405；media-kol 现为 SadlyItsBradley 2130872843898667290 / Dilmerv 2130780236879163584 / SadlyItsBradley 2130756065830596821。
- 上一有变更档：2026-12-10 12:00 BJT media-kol +1（4384af3）。其后 16:00 BJT 2026-12-10 无内容变化，未 commit。

## 更早有记录：2026-12-10 12:00 BJT

- 预检 18 账号；最新 id 高于上一轮（08:00 BJT 2026-12-10）watermark 且本轮已拉时间线：RokidGlobal、Dilmerv、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、BeatSaber、ARealityEvent、nathie。无 most_recent 低于 watermark，未做删帖核对。
- RokidGlobal most_recent 2130679109135327409 → 2130866009859088858。since_id 后（含回复/转发）2 条均为回复别人（2130866009859088858 回复 @DutchMartin、2130860994507501858 回复 @HamakosSupay），exclude replies+retweets 后 result_count 0，不收。
- Dilmerv most_recent 2130784227511980221 → 2130854687524143249。该最新 id 是回复 @rpnickson。since_id 后（含回复/转发）6 条均为回复或转发（含转发自己的 2130423335813357715、转发 @ValemVR），exclude replies+retweets 后 result_count 0，不收。
- SadlyItsBradley most_recent 2130793719355843057 → 2130872843898667290。since_id 后原创 1 条：2130872843898667290（2026-12-10T03:50:50.000Z）“Working on a very strange project that connects my headset’s SLAM space to my robot vacuum/mop’ LiDAR mapping and live state..”，把自己头显的 SLAM 空间与扫地机器人 LiDAR 建图和实时状态连起来的项目，涉及头显空间定位，XR 初筛留下。edit_history 仅自身，无作者编辑。视频 t.co 换成 /video/1。标题按 120 字截断。
- **official 100 不变**，lastBuildDate 仍为 Thu, 10 Dec 2026 00:11:17 GMT。
- **media-kol 100→100（+1/−1 cap）：** SadlyItsBradley 头显 SLAM × 扫地机器人 LiDAR 项目 2130872843898667290。丢掉最旧 1 条：Dilmerv 2124340557078032645 “One thing I keep thinking about with Meta VR Glasses is how much the form factor could change the experiences we build.”
- top guid 抽查：official 现为 MetaVRDevs 2130739696011776405 / BeatSaber 2130717674934046900 / BigscreenVR 2130709559811383711；media-kol 现为 SadlyItsBradley 2130872843898667290 / Dilmerv 2130780236879163584 / SadlyItsBradley 2130756065830596821。
- 上一有变更档：2026-12-10 08:00 BJT official +3、media-kol +5（70edb54）。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-11 **08:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
