# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-11 08:08 PST（例行 00:00 BJT 2026-12-12）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Fri, 11 Dec 2026 12:05:48 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Fri, 11 Dec 2026 16:08:21 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```
## 本轮：2026-12-12 00:00 BJT

- 预检 18 账号；最新 id 高于上一轮（20:00 BJT 2026-12-11）watermark 且本轮已拉时间线：BeatSaber、nathie、Dilmerv。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、ARealityEvent、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- BeatSaber most_recent 2131345717931184204 → 2131416619960152330。since_id 后共 3 条：回复 @codethewulf 2 条（2131416619960152330、2131392107977802070），转发 @codethewulf 2131144228864753841 1 条（2131392135811215836），无原创，入库 0。
- nathie most_recent 2131197938693026055 → 2131403686400360789。since_id 后原创 1 条：2131403686400360789（2026-12-11T15:00:13.000Z）“I might have taken my love for Bioshock a little too far.”，视频为 Bioshock 实体雕像/收藏展示，非 XR，丢弃。入库 0。
- Dilmerv most_recent 2131257742518284636 → 2131419274761670951。since_id 后共 4 条。原创 1 条：2131419274761670951（2026-12-11T16:02:09.000Z）“📣 It’s almost time! 🏆🚀”，Meta VR Start Developer Competition 2026 获奖公布直播预告，Meta VR Glasses / Quest 开发者竞赛，初筛留下。会话内无自回复。edit_history 仅自身，无作者编辑。t.co 换成 https://www.youtube.com/live/1fAgPmChcwY。其余为转发 2 条（2131417508838342968 转发 @tevfikufuk、2131399007041892781 转发自己的 2131215398972649980）和回复 @iamabdull_h 1 条（2131398818424098904），不收。
- **official 100 不变**，lastBuildDate 仍为 Fri, 11 Dec 2026 12:05:48 GMT。
- **media-kol 100→100（+1/−1 cap）：** Dilmerv Meta VR Start Developer Competition 2026 获奖公布直播预告 2131419274761670951。丢掉最旧 1 条：Dilmerv 2124883095727767763 “I’m working on two exciting things this week!”。lastBuildDate 更新为 Fri, 11 Dec 2026 16:08:21 GMT。
- top guid 抽查：official 现为 pimaxofficial 2131301231654023438 / MetaVRDevs 2131155638806028411 / MetaVR_Official 2131080290139529641；media-kol 现为 Dilmerv 2131419274761670951 / Dilmerv 2131215398972649980 / SadlyItsBradley 2131170549414105256。
- 上一有变更档：2026-12-11 20:00 BJT official +1（44249e0）。

## 上一轮有记录：2026-12-11 20:00 BJT

- 预检 18 账号；最新 id 高于上一轮（16:00 BJT 2026-12-11）watermark 且本轮已拉时间线：pimaxofficial、BeatSaber。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、getVITURE、Play_for_dream、magicleap、VRChat、ARealityEvent、nathie、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- pimaxofficial most_recent 2130978642239115310 → 2131301231654023438。since_id 后原创 1 条：2131301231654023438（2026-12-11T08:13:05.000Z）“Field of view has two numbers.”，Pimax Explained #02 讲 Crystal Super Ultrawide 光学引擎 140° 视场与 50 PPD，XR 头显技术，初筛留下。会话内回复 2 条均来自他人（@sturae229、@NoynSuNilz），无自回复。edit_history 仅自身，无作者编辑。附图 t.co 换成 /photo/1。
- BeatSaber most_recent 2131025727214526651 → 2131345717931184204。该最新 id 是转发 @OneNarwall 的 Nu metal 曲包帖，纯转发不收；exclude=replies,retweets 后 result_count 0，入库 0。
- **official 100→100（+1/−1 cap）：** pimaxofficial Pimax Explained #02 视场角 2131301231654023438。丢掉最旧 1 条：XREAL_Global 2125487936162676954 “A better view shouldn’t mean taking your eyes off the patient.”。lastBuildDate 更新为 Fri, 11 Dec 2026 12:05:48 GMT。
- **media-kol 100 不变**，lastBuildDate 仍为 Fri, 11 Dec 2026 04:02:26 GMT。
- top guid 抽查：official 现为 pimaxofficial 2131301231654023438 / MetaVRDevs 2131155638806028411 / MetaVR_Official 2131080290139529641；media-kol 现为 Dilmerv 2131215398972649980 / SadlyItsBradley 2131170549414105256 / nathie 2131095107474510323。
- 上一有变更档：2026-12-11 12:00 BJT media-kol +1（a68e05f）。16:00 BJT 2026-12-11 无变化，未提交。

## 更早有记录：2026-12-11 12:00 BJT

- 预检 18 账号；最新 id 高于上一轮（08:00 BJT 2026-12-11）watermark 且本轮已拉时间线：getVITURE、nathie、Dilmerv。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、pimaxofficial、Play_for_dream、magicleap、VRChat、BeatSaber、ARealityEvent、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- getVITURE most_recent 2131122214758207567 → 2131213595497447525。该最新 id 是转发 @thegameawards 的 Best Action Game / Phantom Blade Zero，纯转发不收；since_id 后无其他帖，入库 0。
- nathie most_recent 2131136258814459935 → 2131197938693026055。since_id 后共 3 条。原创 1 条：2131197938693026055（2026-12-11T01:22:38.000Z）“Would you kindly get hyped? I have been waiting for a new Bioshock game for so long.”，Bioshock 新作，非 XR，丢弃。其余 2 条为回复 @bioshock（2131197417655832714、2131196256739291545），不收。入库 0。
- Dilmerv most_recent 2131114506059395194 → 2131215398972649980。since_id 后原创 1 条：2131215398972649980（2026-12-11T02:32:01.000Z）“A quick reminder that we’re announcing the winners of the Meta VR Start Developer Competition tomorrow! 🚀”，引用自己的 2130423335813357715（Meta VR Start Developer Competition 2026，12 月 11 日公布获奖者），Meta VR 开发者竞赛/XR 业务活动，初筛留下，被引文字按 `引用 @Dilmerv：` 附在正文后。该帖 edit_history 为 2131208877006077967 → 2131209771068145893 → 2131215398972649980，前两个版本不在 feed 中，按当前版本收录。会话内无自回复。
- **official 100 不变**，lastBuildDate 仍为 Fri, 11 Dec 2026 00:06:00 GMT。
- **media-kol 100→100（+1/−1 cap）：** Dilmerv Meta VR Start Developer Competition 明日公布获奖者 2131215398972649980。丢掉最旧 1 条：Dilmerv 2124878993841103007 “Happy Monday everyone! ☕️”。lastBuildDate 更新为 Fri, 11 Dec 2026 04:02:26 GMT。
- top guid 抽查：official 现为 MetaVRDevs 2131155638806028411 / MetaVR_Official 2131080290139529641 / VRChat 2131071784569213380；media-kol 现为 Dilmerv 2131215398972649980 / SadlyItsBradley 2131170549414105256 / nathie 2131095107474510323。
- 上一有变更档：2026-12-11 08:00 BJT official +3、media-kol +4（826cfe6）。

## 再早有记录：2026-12-11 08:00 BJT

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

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-12 **08:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
