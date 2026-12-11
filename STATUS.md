# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-10 16:07 PST（例行 08:00 BJT 2026-12-11）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Fri, 11 Dec 2026 00:06:00 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Fri, 11 Dec 2026 00:06:00 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```
## 本轮：2026-12-11 08:00 BJT

- 预检 18 账号；最新 id 高于上一轮（00:00 BJT 2026-12-11）watermark 且本轮已拉时间线：MetaVR_Official、getVITURE、MetaVRDevs、VRChat、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：PICOXR、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、pimaxofficial、Play_for_dream、PICOXR_Dev、magicleap、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- MetaVR_Official most_recent 2129003242264891708 → 2131080290139529641。since_id 后原创 1 条：2131080290139529641（2026-12-10T17:35:09.000Z）“AMC+ is now on Meta Quest!”，AMC+ 登陆 Meta Quest，Meta Quest 应用内容，初筛留下。会话内无自回复。edit_history 仅自身，无作者编辑。bit.ly 换成 meta.com 真实地址，附图换成 /photo/1。
- getVITURE most_recent 2131054697461039227 → 2131122214758207567。since_id 后共 10 条：9 条为回复别人（在 Cyberpunk Edgerunners 2 收藏版会话内），1 条为转发 @edgerunners 2131076560283185252，无原创，入库 0。
- MetaVRDevs most_recent 2130739696011776405 → 2131155638806028411。since_id 后原创 1 条：2131155638806028411（2026-12-10T22:34:33.000Z）“One Android game. Three spatial windows. 👾”，用 Meta VR Layout SDK 与 Meta Spatial Simulator 把 Android 游戏带到 Meta VR，XR 开发工具内容，初筛留下。会话内无自回复。edit_history 仅自身。bit.ly 换成 developers.meta.com 真实地址，视频换成 /video/1。
- VRChat most_recent 2131035189400723708 → 2131071784569213380。since_id 后原创 1 条：2131071784569213380（2026-12-10T17:01:21.000Z）“bbno$ LIVE IN VRCHAT”，bbno$ 新年夜 VRChat 免费直播，VRChat 应用内容，初筛留下。会话内无自回复。edit_history 仅自身。vrch.at 短链换成 discovervr.chat/nye/ 真实地址，视频换成 /video/1。
- nathie most_recent 2131039465074499798 → 2131136258814459935。since_id 后共 9 条。原创 3 条：2131136258814459935（2026-12-10T21:17:33.000Z）“What a great day to be a Bioshock fan”，Bioshock 实体雕像与收藏，非 XR，丢弃；2131095107474510323（2026-12-10T18:34:02.000Z）“I recently decided to fire up my HoloLens again.”，HoloLens 与 Snap SPECS AR 眼镜对比，初筛留下，其自回复 2131095779565592808（完整视频链接）合成进该条；2131068862753800522（2026-12-10T16:49:44.000Z）“Meta and now Google have both joined the smart glasses race.”，智能眼镜赛道，初筛留下。其余 5 条均为回复别人（2131095974785475002 回复 @Sk0lVR 给的也是同一视频链接，属回复别人，不合成），不收。edit_history 仅自身。视频换成 /video/1，自回复 youtu.be 换成 youtube.com/watch 真实地址。
- Dilmerv most_recent 2130882858525032544 → 2131114506059395194。该最新 id 是转发自己的 2130731501419479232（入职 Meta 两周年，已入库），纯转发不收；since_id 后无其他帖。
- SadlyItsBradley most_recent 2131024710997770579 → 2131174758461079988。该最新 id 是回复 @VitaminDeath。since_id 后共 6 条。原创 2 条：2131170549414105256（2026-12-10T23:33:48.000Z）“VR friends from all over the world are decorating my Christmas tree this year!”，VR 世界里装饰现实圣诞树并采集 3D Gaussian Splat，VR 内容，初筛留下；2131084552219095302（2026-12-10T17:52:05.000Z）“my “functional” Christmas tree topper 🤔”，视频缩略图是树上带三维坐标轴的方块装置，正文未提 XR，拿不准留下。两条 edit_history 仅自身。视频换成 /video/1。其余为回复别人 3 条、转发 @gabefollower 1 条，不收。
- **official 100→100（+3/−3 cap）：** MetaVRDevs 一个 Android 游戏三个空间窗口 2131155638806028411；MetaVR_Official AMC+ 登陆 Meta Quest 2131080290139529641；VRChat bbno$ 新年夜直播 2131071784569213380。丢掉最旧 3 条：BigscreenVR 2125418341259264484 “pssst. hey come here. I gotta tell you something.”；VRChat 2125336217155965150 “Release 2026.4.2 is now LIVE on all platforms!”；getVITURE 2125306175105433963 “No TV in your hideout? No problem.”。
- **media-kol 100→100（+4/−4 cap）：** SadlyItsBradley VR 好友装饰圣诞树 2131170549414105256；nathie HoloLens 与 Snap SPECS 对比 2131095107474510323（合成自回复 2131095779565592808）；SadlyItsBradley “functional” 圣诞树顶饰 2131084552219095302；nathie 智能眼镜赛道 2131068862753800522。丢掉最旧 4 条：Dilmerv 2124759765721227728 “Well, one pair of hands and so far 30 ways to interact! 🤯🛹”；Dilmerv 2124727300780601750 “I’m so excited about the possibilities for entertainment on Meta VR Glasses, especially with Mixed Reality! 🕶️🚀”；Dilmerv 2124578623839518752 “There’s nothing like having an idea and being able to bring it to life right away!”；SadlyItsBradley 2124576503702946227 “Capture a quick spatial video of IRL gardens with your headset”。
- top guid 抽查：official 现为 MetaVRDevs 2131155638806028411 / MetaVR_Official 2131080290139529641 / VRChat 2131071784569213380；media-kol 现为 SadlyItsBradley 2131170549414105256 / nathie 2131095107474510323 / SadlyItsBradley 2131084552219095302。
- 上一有变更档：2026-12-11 00:00 BJT official +4（fc5b501）。

## 上一轮有记录：2026-12-11 00:00 BJT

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

## 更早有记录：2026-12-10 20:00 BJT

- 预检 18 账号；最新 id 高于上一轮（16:00 BJT 2026-12-10）watermark 且本轮已核查：XREAL_Global、pimaxofficial、BeatSaber。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、RokidGlobal、getVITURE、Play_for_dream、magicleap、VRChat、ARealityEvent、nathie、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。16:00 BJT 2026-12-10 档无内容变化，未 commit。
- pimaxofficial most_recent 2129855808498282976 → 2130978642239115310。since_id 后原创 1 条：2130978642239115310（2026-12-10T10:51:14.000Z）“Face tracking is here for Pimax Dream Air, Dream Air SE, and the Crystal series.”，Paper_Tracker 为 Pimax 头显推出面部追踪套件，XR 设备/追踪内容，初筛留下。会话内无自回复。edit_history 仅自身，无作者编辑。博客 t.co 换成 store.pimax.com 真实地址，附图换成 /photo/1。
- XREAL_Global most_recent 2130552866255614232 → 2130947187932869076。账号时间线 since_id 后 result_count 0（自 2026-12-10T00:00:00Z 起亦为 0），搜索 from:XREAL_Global 也未返回该帖；按 id 取到原创 2130947187932869076（2026-12-10T08:46:15.000Z）“Powered by Android XR, XREAL AURA combines millions of your favorite apps from Google Play, over 100 experiences made for XR, and real-time help from Gemini in one portable experience.”，公开可嵌入，卡片落地链带 utm_medium=cpc 与 TwitterAds。正文讲 Android XR 与 XREAL AURA，XR 内容；规则为拿不准留下、不因宣传/广告丢掉，故收录。edit_history 仅自身。标题按 120 字截断。
- BeatSaber most_recent 2130727352149663862 → 2130993009495875908。该最新 id 是回复 @BeatToDeath1 “Happy happy 🥰”，回复别人不收；since_id 后无其他帖。
- **official 100→100（+2/−2 cap）：** pimaxofficial Paper_Tracker 面部追踪 2130978642239115310；XREAL_Global Android XR / XREAL AURA 2130947187932869076。丢掉最旧 2 条：MetaVR_Official 2124977157596381527 “Simple design. Big impression.”；MetaVRDevs 2124954802350407798 “Follow @Dilmerv through a Unity build for Meta VR Glasses. 🕶️🛠️”。
- **media-kol 100 不变**，lastBuildDate 仍为 Thu, 10 Dec 2026 04:10:40 GMT。
- top guid 抽查：official 现为 pimaxofficial 2130978642239115310 / XREAL_Global 2130947187932869076 / MetaVRDevs 2130739696011776405；media-kol 现为 SadlyItsBradley 2130872843898667290 / Dilmerv 2130780236879163584 / SadlyItsBradley 2130756065830596821。
- 上一有变更档：2026-12-10 12:00 BJT media-kol +1（4384af3）。其后 16:00 BJT 2026-12-10 无内容变化，未 commit。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-11 **12:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
