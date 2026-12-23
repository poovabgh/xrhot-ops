# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-23 08:04 PST（例行 00:00 BJT 2026-12-24）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Wed, 23 Dec 2026 16:04:25 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Wed, 23 Dec 2026 16:04:25 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-24 00:00 BJT

- 预检 18 账号。对比基准是上一轮（20:00 BJT 2026-12-23）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：RokidGlobal、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、PICOXR、htcvive、BigscreenVR、XREAL_Global、getVITURE、pimaxofficial、Play_for_dream、PICOXR_Dev、MetaVRDevs、magicleap、VRChat、BeatSaber、ARealityEvent、nathie、Dilmerv。无 most_recent 低于 watermark。另对两路 feed 全部 200 个 guid 做了存在性核对：200/200 仍在；多版本 edit_history 的 6 条 guid 均为最新版本，无作者编辑、无删帖。
- RokidGlobal most_recent 2133577963526652027 → 2135752306830332374。since_id 后 1 条：原创 2135752306830332374（2026-12-23T15:00:04.000Z）“Last day. ⏳ Up to 60% off Rokid glasses ends tonight at 11:59 PM PST.”，Rokid 眼镜促销，XR 设备，初筛留下；链接 t.co 换成 https://global.rokid.com/pages/rokid-merry-christmas-2026 ，图片 t.co 换成 /photo/1。会话内 from:RokidGlobal 仅根帖，无自回复。edit_history 仅自身。
- SadlyItsBradley most_recent 2135598175528374389 → 2135764616193941967。since_id 后 5 条。原创 1 条 2135756197894541431（2026-12-23T15:15:32.000Z）“enhance your 3D prints with pure magic”，视频为头显透视视角下手势交互、悬浮窗口与 3D 打印小屋，桌上有头显，XR/MR 内容，初筛留下；视频 t.co 换成 /video/1。该帖作者编辑过一次（edit_history 2135755836853264772 → 2135756197894541431），入库用当前版本 id。会话内作者回复 2135764616193941967 是回复 @waytobrook，不合成。其余为回复他人，不收。
- **official 100→100（+1/−1 cap）：** RokidGlobal 眼镜最后一天促销 2135752306830332374。丢掉最旧 1 条：BeatSaber 2129994410825830764 “Neighbors, we apologize in advance. 🤘”。official lastBuildDate 更新为 Wed, 23 Dec 2026 16:04:25 GMT。
- **media-kol 100→100（+1/−1 cap）：** SadlyItsBradley 3D prints / MR 手势 2135756197894541431。丢掉最旧 1 条：Dilmerv 2126428408917742041 “One thing I’ve been paying a lot of attention to while developing Hand Skate…”。media-kol lastBuildDate 更新为 Wed, 23 Dec 2026 16:04:25 GMT。
- top guid 抽查：official 现为 RokidGlobal 2135752306830332374 / BigscreenVR 2135619274274480442 / BigscreenVR 2135518325778292982；media-kol 现为 SadlyItsBradley 2135756197894541431 / SadlyItsBradley 2135594423992086560 / Dilmerv 2135581264128405991。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-23 16:00 BJT official +1、media-kol +1（579ea73）。

## 本轮：2026-12-23 16:00 BJT

- 预检 18 账号。对比基准是上一轮（12:00 BJT 2026-12-23，已提交 5366693）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：BigscreenVR、MetaVRDevs、Dilmerv、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、PICOXR、htcvive、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、PICOXR_Dev、magicleap、VRChat、BeatSaber、ARealityEvent、nathie。无 most_recent 低于 watermark。另对两路 feed 全部 200 个 guid 做了存在性核对：200/200 仍在；多版本 edit_history 的 6 条 guid 均为最新版本，无作者编辑、无删帖。
- BigscreenVR most_recent 2135518325778292982 → 2135619274274480442。since_id 后 2 条：原创引用 1 条 2135619274274480442（2026-12-23T06:11:27.000Z）“ICYMI: We have an amazing holiday sale!”，引用自家 Beyond 2e 假日促销 2135049633089069283（$150 off，SANTA150），XR 设备促销，初筛留下；引用链接 t.co 换成被引帖地址，正文末附「引用 @BigscreenVR：」+ 被引全文。另一条为纯转发 2135619201301881136（RT 自家 2135049633089069283），不收。edit_history 仅自身。
- MetaVRDevs most_recent 2133640053327114266 → 2135591177512693882。since_id 后 2 条：回复 @Dilmerv @SpectranceApp 1 条（2135591177512693882）和纯转发 1 条（2135590836985585796 RT @Dilmerv），不收，入库 0。
- Dilmerv most_recent 2135581264128405991 → 2135604756924297537。since_id 后 2 条均为回复他人（2135604756924297537 @simonleon_xr、2135596387232538802 @SpectranceApp），不收，入库 0。
- SadlyItsBradley most_recent 2135585652511006951 → 2135598175528374389。since_id 后 4 条。原创 1 条 2135594423992086560（2026-12-23T04:32:42.000Z）“Can your christmas tree do this?”，视频为 visionOS 风格界面中用手势控制圣诞树灯光，作者在会话回复中说明树是其实拍的 gaussian splat，XR 内容，初筛留下；视频 t.co 换成 /video/1。会话内作者回复均是回复他人，不合成。edit_history 仅自身。其余 3 条为回复他人（2135598175528374389、2135597813497028757、2135594938163151194），不收。
- **official 100→100（+1/−1 cap）：** BigscreenVR 假日促销引用 2135619274274480442。丢掉最旧 1 条：getVITURE 2129984288741372388 “12.10.25: Drop 01. 10,000 units. Gone.”。official lastBuildDate 更新为 Wed, 23 Dec 2026 08:08:15 GMT。
- **media-kol 100→100（+1/−1 cap）：** SadlyItsBradley 圣诞树 gaussian splat / visionOS 手势 2135594423992086560。丢掉最旧 1 条：Dilmerv 2126383274041749975 “The next few years in XR are going to come in faster than a lot of people think.”。media-kol lastBuildDate 更新为 Wed, 23 Dec 2026 08:08:15 GMT。
- top guid 抽查：official 现为 BigscreenVR 2135619274274480442 / BigscreenVR 2135518325778292982 / MetaVR_Official 2135489861134037194；media-kol 现为 SadlyItsBradley 2135594423992086560 / Dilmerv 2135581264128405991 / SadlyItsBradley 2135546808600535067。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-23 12:00 BJT media-kol +2（5366693）。

## 本轮：2026-12-23 12:00 BJT

- 预检 18 账号。对比基准是上一轮（08:00 BJT 2026-12-23，已提交 14bb3ea）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：htcvive、Play_for_dream、VRChat、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、BigscreenVR、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、magicleap、BeatSaber、ARealityEvent。无 most_recent 低于 watermark。另对两路 feed 全部 200 个 guid 做了存在性核对：200/200 仍在；多版本 edit_history 的 6 条 guid 均为最新版本，无作者编辑、无删帖。
- htcvive most_recent 2127885366485037174 → 2135545035244347464。原创 1 条 2135545035244347464（2026-12-23T01:16:27.000Z）“Pizza runs, recipe hunts, office booth chats. We love seeing how you're using VIVEE.”，VIVEE 是 HTC 的蛋形 AI 随身互动配件（非 XR 设备），属普通 AI 陪伴硬件，丢弃。入库 0。
- Play_for_dream most_recent 2135435212972593154 → 2135582228910653584。since_id 后 7 条均为回复他人（@Mr_BossGuy、@Scobleizer、@TechnoidFR、@EDIMOSIP、@RavenVrGunstock、@vrgamerdude、@mmmryo），不收，入库 0。
- VRChat most_recent 2135466949484097840 → 2135534888346407296。since_id 后 4 条：纯转发 2 条（RT @furality 2135534888346407296、RT @thewildcardclub 2135528117422989734）和回复 @Blueberry_star2 2 条（2135533492637184457、2135530029509382586），不收，入库 0。
- nathie most_recent 2135522418227835019 → 2135554927665807630。since_id 后 2 条均为回复他人（2135554927665807630 @AndrewEhrenrei1、2135535597926207560 @DisTwitrPodcast），不收，入库 0。
- Dilmerv most_recent 2135424031486808360 → 2135581264128405991。原创 1 条 2135581264128405991（2026-12-23T03:40:25.000Z）“Guys, this is why I love hand tracking in MR!”，Quest 3 上手追踪 MR 粒子雕塑 Spectrance，Meta VR Start Developer Competition 获奖作品，XR 应用内容，初筛留下；取 note_tweet 全文，视频 t.co 换成 /video/1。会话内仅根帖，无自回复。edit_history 仅自身。
- SadlyItsBradley most_recent 2135520336342884660 → 2135585652511006951。since_id 后 5 条。原创 1 条 2135546808600535067（2026-12-23T01:23:30.000Z）“I want to remind any Vision Pro owners out there that wasn’t able to get a good wireless PCVR experience to try my friend’s streamer”，推荐 Vision Pro 无线 PCVR 串流工具 StrandXR，XR 应用内容，初筛留下；t.co 换成 https://strandxr.com/ 。会话内作者回复均是回复他人，不合成。edit_history 仅自身。其余为回复他人 3 条（2135585652511006951、2135565101310853253、2135552088797254128）和转发 1 条（2135543300761215382 RT @rickydataa），不收。
- **official 100 不变**，lastBuildDate 仍为 Wed, 23 Dec 2026 00:07:20 GMT。
- **media-kol 100→100（+2/−2 cap）：** Dilmerv Quest 3 手追踪 MR 粒子雕塑 Spectrance 2135581264128405991；SadlyItsBradley Vision Pro 无线 PCVR 串流 StrandXR 2135546808600535067。丢掉最旧 2 条：Dilmerv 2126376893016662093 “Love seeing more devs build for Meta VR Glasses! 🕶️”；Dilmerv 2126353069193490892 “One thing that makes XR agents a lot better: examples.”。media-kol lastBuildDate 更新为 Wed, 23 Dec 2026 04:04:42 GMT。
- top guid 抽查：official 现为 BigscreenVR 2135518325778292982 / MetaVR_Official 2135489861134037194 / Play_for_dream 2135435212972593154；media-kol 现为 Dilmerv 2135581264128405991 / SadlyItsBradley 2135546808600535067 / nathie 2135522418227835019。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-23 08:00 BJT official +3、media-kol +3（14bb3ea）。

## 本轮：2026-12-23 08:00 BJT

- 预检 18 账号。对比基准是上一轮（00:00 BJT 2026-12-23，已提交 c3a9327）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：MetaVR_Official、BigscreenVR、getVITURE、Play_for_dream、VRChat、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：PICOXR、htcvive、XREAL_Global、RokidGlobal、pimaxofficial、PICOXR_Dev、MetaVRDevs、magicleap、BeatSaber、ARealityEvent。无 most_recent 低于 watermark。另对两路 feed 全部 200 个 guid 做了存在性核对：200/200 仍在；多版本 edit_history 的 6 条 guid 均为最新版本，无作者编辑、无删帖。
- MetaVR_Official most_recent 2134038146933526880 → 2135489861134037194。since_id 后 2 条：原创 1 条 2135489861134037194（2026-12-22T21:37:13.000Z）“From shonen to shojo, from mecha to isekai, watch all the anime you want on Crunchyroll, now on Meta Quest!”，Crunchyroll 登陆 Meta Quest，XR 应用内容，初筛留下；视频 t.co 换成 /video/1。另一条为转发 2135469260675711046（RT @vrgamesshowcase VRGS Winter 2026），不收。会话内 from:MetaVR_Official 仅根帖，无自回复。edit_history 仅自身。
- BigscreenVR most_recent 2135194385847574908 → 2135518325778292982。原创 1 条 2135518325778292982（2026-12-22T23:30:19.000Z）“The Edge”，VRChat 世界 The Edge（WorldsBeyond · 004），XR 应用内容，初筛留下；世界链接 t.co 换成 https://vrchat.com/home/world/wrld_d13027bc-fc2b-4422-a6f1-8fa232222446 ，4 张图换成 /photo/1–/photo/4。会话内仅根帖，无自回复。edit_history 仅自身。
- getVITURE most_recent 2135213415312535752 → 2135488956213125152。新帖 1 条为回复他人 2135488956213125152 @XXIV_Concept “Looking forward to your review! 😎”，不收，入库 0。
- Play_for_dream most_recent 2132898490498036185 → 2135435212972593154。原创 1 条 2135435212972593154（2026-12-22T18:00:03.000Z）“🚀 PLAY FOR DREAM is heading to CES 2027!”，PLAY FOR DREAM 4 下一代 PCVR 头显将在 CES 2027 首次公开亮相，XR 设备与展会，初筛留下；取 note_tweet 全文，附图 t.co 换成 /photo/1。会话内仅根帖，无自回复。edit_history 仅自身。
- VRChat most_recent 2134809489006051421 → 2135466949484097840。新帖 1 条为纯转发 2135466949484097840（RT @SANRIO_Vfes），不收，入库 0。
- nathie most_recent 2135370157182890244 → 2135522418227835019。原创 1 条 2135522418227835019（2026-12-22T23:46:35.000Z）“This is still by far the best VR Christmas commercial out there.”，VR 圣诞广告，XR 应用内容，初筛留下；视频 t.co 换成 /video/1。会话内仅根帖，无自回复。edit_history 仅自身。
- Dilmerv most_recent 2135190157238378694 → 2135424031486808360。新帖 1 条为纯转发 2135424031486808360（RT 自己的 2134732616544948508），不收，入库 0。
- SadlyItsBradley most_recent 2135200828449251696 → 2135520336342884660。since_id 后 7 条。原创 2 条，均留下：2135452287459893451（2026-12-22T19:07:54.000Z）“Oh my god. I have finally unlocked the killer app for XR”，XR killer app，初筛留下，视频 t.co 换成 /video/1；2135430618251248049（2026-12-22T17:41:48.000Z）“I bet that tech influencers will actually make a lot of comments about how Meta VR Glasses make the wearer look like someone who can’t see”，Meta VR Glasses 外观讨论，XR 眼镜，初筛留下。其余为回复他人 4 条（2135520336342884660、2135469940391973145、2135440950751289851、2135432620993552833）和转发 1 条（2135520304499667220），不收。两条会话内作者回复均是回复他人，不合成。两条 edit_history 仅自身。
- **official 100→100（+3/−3 cap）：** BigscreenVR The Edge 2135518325778292982；MetaVR_Official Crunchyroll on Meta Quest 2135489861134037194；Play_for_dream CES 2027 / PLAY FOR DREAM 4 2135435212972593154。丢掉最旧 3 条：pimaxofficial 2129855808498282976 “VR Forever Festival is live on Steam.”；PICOXR_Dev 2129463837795717125 “Mind-blowing project 🤯”；VRChat 2129021840655839497 “Vket 2026 Winter is LIVE NOW in VRChat!”。
- **media-kol 100→100（+3/−3 cap）：** nathie best VR Christmas commercial 2135522418227835019；SadlyItsBradley killer app for XR 2135452287459893451；SadlyItsBradley Meta VR Glasses 外观 2135430618251248049。丢掉最旧 3 条：Dilmerv 2126300464446624068 “Here’s a question I’ve been thinking about while developing for Meta VR Glasses! 🕶️”；Dilmerv 2126247190381162935 “One thing I’ve really enjoyed while experimenting with Meta VR Glasses is how comfortable it feels to spend more time wo”；Dilmerv 2126165750318571737 “So many incredible submissions to the Meta VR Start Developer Competition! 🤯”。
- 两路 lastBuildDate 更新为 Wed, 23 Dec 2026 00:07:20 GMT。已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-23 00:00 BJT official +2、media-kol +1 及 nathie thread-append（c3a9327）。

## 本轮：2026-12-23 00:00 BJT

- 预检 18 账号。对比基准是上一轮（20:00 BJT 2026-12-22，无变化未提交）的 most_recent watermark；该轮与 16:00 BJT 的 watermark 相同。最新 id 高于该 watermark 且本轮已拉取：XREAL_Global、BeatSaber、ARealityEvent、nathie。equal-watermark 跳过：MetaVR_Official、PICOXR、htcvive、BigscreenVR、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、PICOXR_Dev、MetaVRDevs、magicleap、VRChat、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark。另对两路 feed 全部 200 个 guid 做了存在性核对：200/200 仍在；多版本 edit_history 的 6 条 guid 均为最新版本，与上一轮相同，无作者编辑、无删帖。
- XREAL_Global most_recent 2135193609565557141 → 2135374820875395254。原创 1 条 2135374820875395254（2026-12-22T14:00:05.000Z）“See What’s Next. See It Clearly.”，XREAL 将参加 CES 2027（Las Vegas，1 月 6–9 日，展位 #20160），AR 眼镜品牌展会，XR 设备与展会，初筛留下；视频 t.co 换成 /video/1。会话内 from:XREAL_Global 仅根帖，无自回复。edit_history 仅自身。
- BeatSaber most_recent 2135066110873481618 → 2135364741333651714。原创 1 条 2135364741333651714（2026-12-22T13:20:02.000Z）“Spread a little holiday cheer with your friends and family! Beat Saber is currently 25% off and makes a perfect gift. 🎁”，Beat Saber 25% 折扣，XR 游戏折扣，初筛留下；图片 t.co 换成 /photo/1。会话内 from:BeatSaber 仅根帖，无自回复。edit_history 仅自身。
- ARealityEvent most_recent 2133928698151879157 → 2135374985971814755。原创 1 条 2135374985971814755（2026-12-22T14:00:44.000Z）“🎬 Relive UnitedXR Europe 2026, or catch up on what you missed!”，UnitedXR Europe 2026 回顾及 2027 年 12 月 7–9 日预告，XR 展会，初筛留下；报名链接 t.co 换成 https://na2.hubs.ly/H09Mrll0 ，视频 t.co 换成 /video/1。会话内 from:ARealityEvent 仅根帖，无自回复。edit_history 仅自身。
- nathie most_recent 2135177574422565329 → 2135370157182890244。since_id 后 3 条：回复他人 2 条（2135370157182890244 @AutismCapital “This would look so sick inside VR on Vision Pro”、2135354356908064781 @brcullum “So cool! Does it have VR support?”），不收。exclude replies,retweets 后 result_count 1：自回复 2135358280071545150（2026-12-22T12:54:21.000Z）“Video by: @VirtuixOmni”，回复自己已入库的根帖 2135177233883099319（GTA 6 VR treadmill 串帖），按自串帖合成规则追加到该条正文末尾（参照 2026-12-22 12:00 BJT SadlyItsBradley thread-append 先例），YouTube t.co 换成 expanded_url https://youtu.be/EA-3a6PyXuI?is=9cuq7AvxboI4OUph ；标题、guid、pubDate、link 不变。会话内 from:nathie 共根帖加 2 条自回复，其中 2135177574422565329 已在入库时合成。edit_history 仅自身。
- **official 100→100（+2/−2 cap）：** XREAL_Global 2135374820875395254、BeatSaber 2135364741333651714。丢掉最旧 2 条：MetaVR_Official 2129003242264891708 “You do not want to miss #1 Georgia vs. #3 Texas in 8K 180° VR on Meta Quest 3 & 3S 🏈 No ESPN sub required!”、getVITURE 2128985840114454989 “You already know.”。lastBuildDate 更新为 Tue, 22 Dec 2026 16:10:46 GMT。
- **media-kol 100→100（+1/−1 cap）：** ARealityEvent 2135374985971814755；另 nathie 2135177233883099319 thread-append 自回复 2135358280071545150（不占条数）。丢掉最旧 1 条：Dilmerv 2126150066008129565 “At Unite Tokyo, I watched people put on Meta VR Glasses for the first time.”。lastBuildDate 更新为 Tue, 22 Dec 2026 16:10:46 GMT。
- 除上述 thread-append 外，已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-22 12:00 BJT official +3、media-kol +1（909be9f）。

## 本轮：2026-12-22 12:00 BJT

- 预检 18 账号。对比基准是上一轮（08:00 BJT 2026-12-22）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：BigscreenVR、XREAL_Global、getVITURE、PICOXR_Dev、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、PICOXR、htcvive、RokidGlobal、pimaxofficial、Play_for_dream、MetaVRDevs、magicleap、VRChat、BeatSaber、ARealityEvent。无 most_recent 低于 watermark。另对两路 feed 全部 200 个 guid 做了存在性核对：200/200 仍在；多版本 edit_history 的 6 条 guid 均为最新版本，属入库前编辑，无作者编辑、无删帖。
- BigscreenVR most_recent 2135155911496962421 → 2135194385847574908。原创（引用自己）1 条 2135194385847574908（2026-12-22T02:03:06.000Z）“Only 5 HOURS left to join our giveaway in collaboration with @VRChat.”，引用自己的 Bigscreen × VRChat 圣诞头显抽奖帖 2130709559811383711，XR 设备活动，初筛留下；正文末附“引用 @BigscreenVR：”及被引全文，抽奖链接 t.co 换成 https://gleam.io/BKi0B/bigscreen-beyond-2e-giveaway ，引用链接 t.co 换成 https://x.com/BigscreenVR/status/2130709559811383711 ，被引帖图片换成 /photo/1。会话内 from:BigscreenVR 仅根帖，无自回复。edit_history 仅自身。
- XREAL_Global most_recent 2133470722563711456 → 2135193609565557141。原创 1 条 2135193609565557141（2026-12-22T02:00:01.000Z）“Different perspectives. Endless possibilities.”，XREAL AURA AR 眼镜宣传视频，XR 设备，留下；视频 t.co 换成 /video/1。会话内无 XREAL_Global 自回复。edit_history 仅自身。
- getVITURE most_recent 2135121520678551782 → 2135213415312535752。该最新 id 是回复 @Rydeen（2135213415312535752 “SpaceWalker is going SPATIAL. 🔥 More to come very soon!”），不收。原创（引用）1 条 2135183676967420131（2026-12-22T01:20:33.000Z）“Some boxes you open. This one jacks you in. ⚡”，引用 @XXIV_Concept 2135120603501986207 “Any Cyberpunk Edgerunners fans in here? 👀”；VITURE 为 XR 眼镜品牌，正文未点明产品，按拿不准留下；引用链接 t.co 换成 https://x.com/XXIV_Concept/status/2135120603501986207 ，正文末附“引用 @XXIV_Concept：”及被引全文，被引帖 2 张图片换成 /photo/1、/photo/2。会话内 from:getVITURE 仅根帖，无自回复。edit_history 仅自身。
- PICOXR_Dev most_recent 2134324107089228231 → 2135222520949481597。新增为转发 PICOXR 已入库帖（RT 2135057924527411645），exclude replies,retweets 后 result_count 0，无原创，入库 0。
- nathie most_recent 2135138369533550905 → 2135177574422565329。原创串帖 1 条：根帖 2135177233883099319（2026-12-22T00:54:56.000Z）“You can now play GTA 6 using a VR treadmill”，VR 跑步机配件与 VR 游戏内容，留下；视频 t.co 换成 /video/1。自回复 2135177574422565329 “Learn more about Virtuix Omni here:” 合成进该条，链接 t.co 换成 https://virtuix.com/omni-one?srsltid=AY6E961CAWjNbngEotBW-uWrmDwk_J11jJhtOUt7BqDzSg_R-0E4Os50 。since_id 后另有已合成的旧自回复 2135138369533550905，不重复处理。edit_history 仅自身。
- Dilmerv most_recent 2135091111282852296 → 2135190157238378694。since_id 后新增均为回复他人（2135190157238378694 @V_Kurbatov、2135181840122314776 @josethevrtech 等），exclude 后 result_count 0，无原创，入库 0。
- SadlyItsBradley most_recent 2135150034895380861 → 2135200828449251696。该最新 id 是回复 @iRainbowsaur，不收。exclude 后 result_count 1：自回复 2135192258286858494（2026-12-22T01:54:38.000Z）“Reeling in the details a bit further / Looks great in low lighting!”，回复自己已入库的根帖 2135108789888032890，按自串帖合成规则追加到该条正文末尾（参照 2026-11-19 RokidGlobal thread-append 先例），视频 t.co 换成 /video/1；标题、guid、pubDate、link 不变。其余新增为回复他人与转发（RT @NesteaTV、RT 自己的 2135192258286858494、RT @GAMERTAGVR），不收。edit_history 仅自身。
- **official 100→100（+3/−3 cap）：** BigscreenVR 2135194385847574908、XREAL_Global 2135193609565557141、getVITURE 2135183676967420131。丢掉最旧 3 条：VRChat 2128958312104558936 “Winter is here – you know what that means!”、getVITURE 2128927869695086951 “"Once you try them, it’s easy to see why (they are) on the rise."”、MetaVR_Official 2128921158506659981 “ICYMI: Don’t worry, it’s ketchup.”。lastBuildDate 更新为 Tue, 22 Dec 2026 04:08:36 GMT。
- **media-kol 100→100（+1/−1 cap）：** nathie 2135177233883099319；另 SadlyItsBradley 2135108789888032890 thread-append 自回复 2135192258286858494（不占条数）。丢掉最旧 1 条：Dilmerv 2126126411886805144 “Guys, three useful Meta VR CLI checks before testing your Quest app! 👇”。lastBuildDate 更新为 Tue, 22 Dec 2026 04:08:36 GMT。
- 除上述 thread-append 外，已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-22 08:00 BJT official +4、media-kol +3（f73482a）。

## 本轮：2026-12-22 08:00 BJT

- 预检 18 账号。对比基准是上一轮（00:00 BJT 2026-12-22，无变化未提交）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：PICOXR、BigscreenVR、getVITURE、BeatSaber、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、htcvive、XREAL_Global、RokidGlobal、pimaxofficial、Play_for_dream、PICOXR_Dev、MetaVRDevs、magicleap、VRChat、ARealityEvent。无 most_recent 低于 watermark。另对两路 feed 全部 200 个 guid 做了存在性核对：200/200 仍在；多版本 edit_history 的 6 条 guid 均为最新版本，属入库前编辑，无作者编辑、无删帖。
- PICOXR most_recent 2133638026811396372 → 2135059595316134107。原创串帖 1 条：根帖 2135057924527411645（2026-12-21T17:00:51.000Z）“The PICO Space Pro announcement is coming to CES on January 6, 2027.”，PICO Space Pro 将于 CES 2027 年 1 月 6 日发布，XR 设备与展会，初筛留下。自回复 2135059595316134107（PICO Discord 邀请）合成进该条。图片 t.co 换成 /photo/1；bit.ly 换成 https://discord.com/invite/mmRXtZpRhj 。会话内其余回复来自他人，不合成。edit_history 仅自身。
- BigscreenVR most_recent 2134793513443483956 → 2135155911496962421。原创 2 条，均留下：2135155911496962421（2026-12-21T23:30:13.000Z）“Complex 7” VRChat 世界介绍（#WorldsBeyond · 003），世界链接 t.co 换成 https://vrchat.com/home/world/wrld_ff414a30-31e3-44bb-9c8e-3d721e895b0b ，4 张图片 t.co 换成 /photo/1–/photo/4；2135049633089069283（2026-12-21T16:27:54.000Z）“Our biggest holiday sale ever 🎄”，Beyond 2e 假日促销，XR 设备价格，链接 t.co 换成 https://store.bigscreenvr.com/blogs/beyond/holiday-sale-150-off-beyond-2e-with-an-audio-strap 。两条会话内无 BigscreenVR 自回复。edit_history 仅自身。
- getVITURE most_recent 2135027534253392180 → 2135121520678551782。since_id 后新增为回复他人（2135121520678551782 @XXIV_Concept、2135121439577735542 @Fightincowboy），exclude replies,retweets 后 result_count 0，无原创，入库 0。
- BeatSaber most_recent 2134692057931305348 → 2135066110873481618。原创 1 条 2135066110873481618（2026-12-21T17:33:23.000Z）“Meet the artist behind the skull. 💀 Javi from our Art team walks you through the Rock Mixtape 2 environment, piece by piece.”，Beat Saber Rock Mixtape 2 开发内容，留下；YouTube t.co 换成 https://www.youtube.com/watch?v=0nh65nP5FHY ，视频 t.co 换成 /video/1。会话内无 BeatSaber 自回复。edit_history 仅自身。
- nathie most_recent 2134805482929877485 → 2135138369533550905。原创串帖 1 条：根帖 2135137840090804514（2026-12-21T22:18:24.000Z）“Here’s the new PICO Space Pro next to the Apple Vision Pro and Meta Quest 3 for scale.”，PICO Space Pro 与 Apple Vision Pro、Meta Quest 3 的尺寸对比，XR 设备，留下。自回复 2135138369533550905 “Source:” 合成进该条，来源 t.co 换成 https://www.reddit.com/r/virtualreality/s/3uBMiU4sWR ；2 张图片换成 /photo/1、/photo/2。edit_history 仅自身。
- Dilmerv most_recent 2134877130639184191 → 2135091111282852296。since_id 后新增为回复他人 2135091111282852296（@FrancescoCiull4）与转发自己已入库帖 2135091029997203470（RT 2134732616544948508），exclude 后 result_count 0，无原创，入库 0。
- SadlyItsBradley most_recent 2134834275841429705 → 2135150034895380861。原创 2 条，均留下：2135108789888032890（2026-12-21T20:22:58.000Z）“None of you are ready for the Future that I envision”；2135048328685539409（2026-12-21T16:22:43.000Z）“Sneak peek of my Christmas video releasing within a couple of days 🐟”。两条正文未直接写 XR，但视频画面为透视/混合现实风格的空间场景（会动的鱼标本、圣诞树旁的收音机与耗材架），回复中也提到 spatial photos / killer app，按拿不准留下。视频 t.co 分别换成 /video/1。会话内 SadlyItsBradley 的回复均为回复他人，不合成。其余新增为回复他人与转发（RT @GAMERTAGVR、RT @PICOXR），不收。edit_history 仅自身。
- **official 100→100（+4/−4 cap）：** BigscreenVR 2135155911496962421、BeatSaber 2135066110873481618、PICOXR 2135057924527411645、BigscreenVR 2135049633089069283。丢掉最旧 4 条：VRChat 2128913600177746295 “Come see Hatsune Miku at PLAYBACK LIVE in VRChat!”、pimaxofficial 2128739694238216201 “Resolution alone doesn't tell you how sharp a headset looks.”、VRChat 2128628669438365929 “It's time for the Dec 3 Dev Update!”、MetaVRDevs 2128606762936979515 “What could GPU-driven physics and animation add to your immersive web experience?”。lastBuildDate 更新为 Tue, 22 Dec 2026 00:10:00 GMT。
- **media-kol 100→100（+3/−3 cap）：** nathie 2135137840090804514、SadlyItsBradley 2135108789888032890、SadlyItsBradley 2135048328685539409。丢掉最旧 3 条：nathie 2126104578647290142 “Someone made it possible to play GTA 6 inside GTA Vice City entirely in VR.”、Dilmerv 2126096239372431852 “If you're starting a Meta VR Glasses prototype in Unity, start with one tiny interaction before you build the whole game”、Dilmerv 2126096153372701104 “Hand Skate for Meta VR Glasses just got its first NPC 🛹”。lastBuildDate 更新为 Tue, 22 Dec 2026 00:10:00 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-21 08:00 BJT official +3、media-kol +1（389d13a）。

## 本轮：2026-12-21 08:00 BJT

- 预检 18 账号。对比基准是上一轮（00:00 BJT 2026-12-21，无变化未提交）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：BigscreenVR、BeatSaber、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、PICOXR、htcvive、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、PICOXR_Dev、MetaVRDevs、magicleap、VRChat、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- BigscreenVR most_recent 2134679952301932717 → 2134793513443483956。原创 2 条，均留下：2134793513443483956（2026-12-20T23:30:10.000Z）“Audio Orbs” VRChat 世界介绍（#WorldsBeyond · 002），世界链接 t.co 换成 https://vrchat.com/home/world/wrld_5edb4d7d-2400-49f8-bae1-a8eb48a258e2 ，4 张图片 t.co 换成 /photo/1–/photo/4；2134687057499054503（2026-12-20T16:27:09.000Z）“Only 40 Hours left to enter!”，引用自己的 Bigscreen × VRChat 圣诞头显抽奖帖 2130709559811383711，正文末附“引用 @BigscreenVR：”及被引全文，引用链接 t.co 换成 https://x.com/BigscreenVR/status/2130709559811383711 ，被引帖内 t.co 换成 https://gleam.io/BKi0B/bigscreen-beyond-2e-giveaway 与 /photo/1。两条会话内无 BigscreenVR 自回复。edit_history 仅自身。
- BeatSaber most_recent 2134363458392965266 → 2134692057931305348。原创 1 条 2134692057931305348（2026-12-20T16:47:01.000Z）“Which Rock Mixtape 2: Heavy Hitters map is this? 🤔”，Beat Saber 官方内容，留下；图片 t.co 换成 /photo/1。会话内无 BeatSaber 自回复。edit_history 仅自身。
- nathie most_recent 2134635517463638084 → 2134796990269505968。since_id 后 2 条均为回复他人（2134796990269505968 @MdeavorVP、2134690281870254591 @KusskussR），exclude 后 result_count 0，无原创，入库 0。
- Dilmerv most_recent 2134654222591557635 → 2134767366080970884。原创 1 条 2134732616544948508（2026-12-20T19:28:11.000Z）“One of the things that excites me most about Meta VR Glasses is seeing a whole new wave of people jump into VR in 2027!”，Meta VR Glasses，留下；视频 t.co 换成 /video/1。会话内 Dilmerv 的回复均为回复他人，不合成。其余为转发（RT 自己的 2134436167403590121 等）与回复他人，不收。edit_history 仅自身。
- SadlyItsBradley most_recent 2134460452365042001 → 2134747411453215108。since_id 后新增为转发 2134747411453215108（RT @GAMERTAGVR），exclude 后 result_count 0，无原创，入库 0。
- **official 100→100（+3/−3 cap）：** BigscreenVR 2134793513443483956、BeatSaber 2134692057931305348、BigscreenVR 2134687057499054503。丢掉最旧 3 条：getVITURE 2128589455963345218 “Black Friday verdict is in. 🏆”、PICOXR 2128473387072950396 “What would you prefer to have on a VR headset:”、PICOXR_Dev 2128391487230779867 “From a Three.js web page to an immersive MR/VR game on PICO Space Pro! 🐇”。lastBuildDate 更新为 Mon, 21 Dec 2026 00:10:54 GMT。
- **media-kol 100→100（+1/−1 cap）：** Dilmerv 2134732616544948508。丢掉最旧 1 条：Dilmerv 2126058519543546367 “Using Codex, Muse, or Claude for Quest dev? Connect it to the Meta VR CLI's MCP server.”。lastBuildDate 更新为 Mon, 21 Dec 2026 00:10:54 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-20 08:00 BJT official +4、media-kol +3（6eb4027）。

## 本轮：2026-12-20 08:00 BJT

- 预检 18 账号。对比基准是上一轮（00:00 BJT 2026-12-20，无变化未提交）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：BigscreenVR、PICOXR_Dev、BeatSaber、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、PICOXR、htcvive、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、MetaVRDevs、magicleap、VRChat、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- BigscreenVR most_recent 2133390246889029916 → 2134431128740344294。原创 3 条，均留下：2134431128740344294 “Storm Drain” VRChat 世界介绍（#WorldsBeyond · 001）；2134419764265255096 单日出货量创公司纪录；2134416756768919959 每日 VRChat 世界系列开篇。
- PICOXR_Dev most_recent 2134177488733655182 → 2134324107089228231。since_id 后 1 条 2134324107089228231 为回复 @1stBaseFounder，exclude 后 result_count 0，无原创，入库 0。
- BeatSaber most_recent 2133998487188451360 → 2134363458392965266。原创 1 条 2134363458392965266 “4 AM. The bar is empty.”，Beat Saber 官方内容，留下。
- nathie most_recent 2134307108749484406 → 2134425685141930436。原创 1 条 2134425685141930436 “I miss the days when PlayStation made VR commercials for the holidays.”，留下。
- Dilmerv most_recent 2134162377503584730 → 2134436167403590121。原创 3 条：2134436167403590121 回顾一年为 VR 开发者引入 agentic workflows，留下；2134426837095002129 引用 @eladgil 谈通用 AI 2027，XR 无关，丢弃；2134409371904102535 Meta VR Glasses 与 Meta VR Start 开发者竞赛，留下。
- SadlyItsBradley most_recent 2134304055262409003 → 2134433243500081408。since_id 后 3 条均为转发/回复（RT 2134433243500081408、回复 2134363866968539357、RT 2134335635599106388），exclude 后 result_count 0，入库 0。
- **official 100→100（+4/−4 cap）：** BigscreenVR 2134431128740344294、BigscreenVR 2134419764265255096、BigscreenVR 2134416756768919959、BeatSaber 2134363458392965266。丢掉最旧 4 条：VRChat 2128192087913046154、RokidGlobal 2128142145504661910、PICOXR 2128051599956197533、XREAL_Global 2127976647475314724。lastBuildDate 更新为 Sun, 20 Dec 2026 00:08:39 GMT。
- **media-kol 100→100（+3/−3 cap）：** Dilmerv 2134436167403590121、nathie 2134425685141930436、Dilmerv 2134409371904102535。丢掉最旧 3 条：Dilmerv 2126013737739911372、nathie 2126000134173475057、Dilmerv 2125953232375570693。lastBuildDate 更新为 Sun, 20 Dec 2026 00:08:39 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-19 16:00 BJT official +2（1cbcef7）。

## 本轮：2026-12-19 16:00 BJT

- 预检 18 账号。对比基准是上一轮（12:00 BJT 2026-12-19，无变化未提交）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：PICOXR_Dev、Dilmerv。equal-watermark 跳过：MetaVR_Official、PICOXR、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、MetaVRDevs、magicleap、VRChat、BeatSaber、ARealityEvent、nathie、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- PICOXR_Dev most_recent 2131616171640430911 → 2134177488733655182。原创 2 条，均为引用帖，均留下：2134177488733655182（2026-12-19T06:42:19.000Z）“Design for the window, not the world.”，引用 @vtech_studio 2133178643631538643 的 PICO Spatial SDK 空间窗口设计，XR 技术与开发工具，初筛留下；被引帖取 note_tweet 全文。2134176721175969835（2026-12-19T06:39:16.000Z）“The Skydive trend just took a spatial turn! 🪂 #Skydive”，引用 @rongxuanmu 2133637933861404699 的 Skydive in XR / PICO Space Pro，XR 应用与技术，初筛留下；被引帖取 note_tweet 全文，视频 t.co 换成 /video/1，被引帖内引用链接换成 https://x.com/rongxuanmu/status/2133268737071726700 。两条引用链接 t.co 分别换成 https://x.com/vtech_studio/status/2133178643631538643 与 https://x.com/rongxuanmu/status/2133637933861404699 ，正文末附“引用 @账号：”及被引全文。两条会话内 from:PICOXR_Dev 均仅根帖。edit_history 仅自身。
- Dilmerv most_recent 2134059692360073484 → 2134162377503584730。since_id 后 1 条 2134162377503584730 为回复 @lucas_martinic，exclude 后 result_count 0，无原创，入库 0。
- **official 100→100（+2/−2 cap）：** PICOXR_Dev 2134177488733655182、PICOXR_Dev 2134176721175969835。丢掉最旧 2 条：htcvive 2127885366485037174 “You know that one pair of glasses you actually reach for?”、BeatSaber 2127866912587600199 “Who else is still thinking about the Dancing with the Stars finale? 🥹😭”。lastBuildDate 更新为 Sat, 19 Dec 2026 08:09:45 GMT。
- **media-kol 100 不变（+0）。** lastBuildDate 保持 Sat, 19 Dec 2026 00:02:15 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-19 08:00 BJT official +6、media-kol +4（fd8c426）。

## 本轮：2026-12-19 08:00 BJT

- 预检 18 账号。对比基准是上一轮（00:00 BJT 2026-12-19）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：MetaVR_Official、getVITURE、VRChat、BeatSaber、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：PICOXR、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、pimaxofficial、Play_for_dream、PICOXR_Dev、MetaVRDevs、magicleap、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- MetaVR_Official most_recent 2133715612840976488 → 2134038146933526880。原创 1 条 2134038146933526880（2026-12-18T21:28:37.000Z）“College Football Playoff games kick off today Watch it live in immersive 180° on Meta Quest!”，College Football Playoff 在 Meta Quest 上以沉浸式 180° 直播，XR 应用与内容，初筛留下。视频 t.co 换成 /video/1。会话内 from:MetaVR_Official 仅根帖，无自回复。edit_history 仅自身。
- getVITURE most_recent 2133934697814356356 → 2134030441434796168。原创 1 条 2134030441434796168（2026-12-18T20:58:00.000Z）“2026 was big. 2027 is bigger.”，VITURE 2026 回顾（融资、美国第一、收藏版、最大屏幕、门店）并预告 Next Big Leap 登陆 CES 2027，XR 公司业务与展会，初筛留下。长帖取 note_tweet 全文；博客 t.co 换成 https://www.viture.com/blog/viture-2026-in-review ，视频 t.co 换成 /video/1。会话内仅根帖。edit_history 仅自身。
- VRChat most_recent 2133669225940074758 → 2134076255624638611。原创 3 条，均留下：2134076255624638611（2026-12-19T00:00:03.000Z）“.@thewildcardclub 's Holiday Clubhouse opens in VRChat on December 22!”；2134030945422336089（2026-12-18T21:00:00.000Z）“LAST CHANCE: Watch Hatsune Miku performances in VRChat for free!”；2133985985130106937（2026-12-18T18:01:21.000Z）“bring a friend to NYE and you’ll both receive Foldy, the Binder Clip Companion!”。均为 VRChat 内活动/世界，XR 应用与内容。长帖取 note_tweet 全文。Holiday Clubhouse 图片 t.co 换成 /photo/1；Hatsune 链接 t.co 换成 https://www.discovervr.chat/miku/playback/ ；NYE 链接换成 https://vrch.at/nye27-x ，图片 t.co 换成 /photo/1。三条会话内 from:VRChat 均仅根帖。edit_history 仅自身。
- BeatSaber most_recent 2133565430535000229 → 2133998487188451360。原创 1 条 2133998487188451360（2026-12-18T18:51:01.000Z）“Mood check: which Heavy Hitters skull are you today?”，Beat Saber Heavy Hitters，XR 游戏内容，初筛留下。图片 t.co 换成 /photo/1。会话内仅根帖。edit_history 仅自身。
- nathie most_recent 2133919919351742782 → 2134063938350485649。原创根帖 2134017438547132679（2026-12-18T20:06:20.000Z）“This is still one of the best looking VR games out there”，VR 游戏，初筛留下；自回复 2134017969436938479 “Check out Kayak Mirage here:” 合成进该条，链接换成 https://kayakvr.com/ ，视频 t.co 换成 /video/1。其余 2 条为回复 @NoContextHumans 与 @drewsibert，不收。edit_history 仅自身。
- Dilmerv most_recent 2133951270868439319 → 2134059692360073484。since_id 后 6 条均为回复他人（Salt Lake City 生活帖会话及 iPhone 屏幕维修会话），无原创，入库 0。
- SadlyItsBradley most_recent 2133734591319957907 → 2134066683761525240。原创留下 3 条：2134037361621340486（2026-12-18T21:25:30.000Z）“Hi, I’m Brad! NEW 3D VIDEO!”，Splattery XR 工具与 Gaussian Splatting，链接换成 https://youtu.be/--isIQ1EJAk ，会话内作者回复均为回复他人，不合成；2133984005640827233（2026-12-18T17:53:29.000Z）引用自己的 2133972895776850386，正文后附引用帖链接与“引用 @SadlyItsBradley：”及被引全文；2133972895776850386（2026-12-18T17:09:20.000Z）“It seems that YouTube’s MV-HEVC uploads don’t support 60fps uploads correctly?”，YouTube 3D/MV-HEVC 上传问题，与其 3D 视频相关，拿不准留下。其余为回复他人，另有纯转发 RT @EOZ_VR 2133963069428482511，不收。edit_history 仅自身。
- **official 100→100（+6/−6 cap）：** VRChat 2134076255624638611、MetaVR_Official 2134038146933526880、VRChat 2134030945422336089、getVITURE 2134030441434796168、BeatSaber 2133998487188451360、VRChat 2133985985130106937。丢掉最旧 6 条：MetaVRDevs 2127832063617511895 “Where are players leaving your in-app purchase (IAP) flow?”、VRChat 2127825107712344359 “Have a shoutout you'd like to make in our New Year's 2027 world?”、Play_for_dream 2127825058198425869 “🎮 3 VR games worth checking out!”、MetaVR_Official 2127815751189090418 “Catch up with Quest this holiday season!”、getVITURE 2127794876611698818 “⚔️ 5 TGA nominations deserve more than a small screen.”、magicleap 2127750814337040542 “Big news: We’re expanding in Texas with a new 167,000 sq. ft. headquarters and advanced waveguide manufacturing facility”。lastBuildDate 更新为 Sat, 19 Dec 2026 00:02:15 GMT。
- **media-kol 100→100（+4/−4 cap）：** SadlyItsBradley 2134037361621340486、nathie 2134017438547132679（合成自回复 2134017969436938479）、SadlyItsBradley 2133984005640827233、SadlyItsBradley 2133972895776850386。丢掉最旧 4 条：Dilmerv 2125845038898843959 “This is such a cool crossover of AI agents and Quest 👏”、Dilmerv 2125836978537025765 “Here’s a quick Meta VR Glasses / Quest performance tip! 👇”、Dilmerv 2125816855403073832 “I’ve been thinking about this quite a bit while polishing my latest MR games.”、Dilmerv 2125767482640076866 “Added an optional Comic Look to Hand Skate 🛹”。lastBuildDate 更新为 Sat, 19 Dec 2026 00:02:15 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-19 00:00 BJT media-kol +1（4dbb104）。

## 上一轮有记录：2026-12-19 00:00 BJT


- 预检 18 账号。对比基准是上一轮（20:00 BJT 2026-12-18）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：getVITURE、ARealityEvent、nathie、Dilmerv。equal-watermark 跳过：MetaVR_Official、PICOXR、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、pimaxofficial、Play_for_dream、PICOXR_Dev、MetaVRDevs、magicleap、VRChat、BeatSaber、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- getVITURE most_recent 2133589285940957678 → 2133934697814356356。since_id 后 1 条为回复 @MichaelTheGrey_（2133934697814356356，固件/售后支持），exclude replies+retweets 后 result_count 0，无原创，入库 0。
- ARealityEvent most_recent 2133854292150980927 → 2133928698151879157。since_id 后 1 条为纯转发 RT @phaiworld 2133928611510091797（Physical AI World / NVIDIA），exclude 后 result_count 0，入库 0。
- nathie most_recent 2133741726938321260 → 2133919919351742782。原创 1 条 2133919919351742782（2026-12-18T13:38:49.000Z）“While I’m obviously hoping for the best, I really wonder what Meta’s next move will be if the Meta VR glasses end up not selling well.”，讨论 Meta VR glasses 销量与 Meta 下一步，XR 设备相关，初筛留下。无链接、无媒体、非引用。会话内 from:nathie 检索仅根帖，无自回复，不合成。edit_history 仅自身。since_id 后其余 9 条为此前已见的回复/转发。
- Dilmerv most_recent 2133775046955208934 → 2133951270868439319。since_id 后原创根帖 2133938382728577119（2026-12-18T14:52:11.000Z）“I don’t usually post videos of where I live, but I had to share this one!”，Salt Lake City 日出与去健身房路上的生活视频，属博主生活，初筛丢弃；自回复 2133951270868439319（推荐 Salt Lake City 冬季户外活动）同属生活内容，不入库。其余为 iPhone Duo 会话内回复。入库 0。
- **official 100 不变（+0）：** 无新原创。lastBuildDate 保持 Fri, 18 Dec 2026 12:09:15 GMT。
- **media-kol 100→100（+1/−1 cap）：** nathie 2133919919351742782。丢掉最旧 1 条：Dilmerv 2125733794116186138 “Something I’ve been wondering about lately…”。lastBuildDate 更新为 Fri, 18 Dec 2026 16:08:15 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-18 20:00 BJT official +1、media-kol +1（39334a6）。

## 上一轮有记录：2026-12-18 20:00 BJT

- 预检 18 账号。对比基准是上一轮（16:00 BJT 2026-12-18，无变化未提交）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：pimaxofficial、ARealityEvent。equal-watermark 跳过：MetaVR_Official、PICOXR、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、getVITURE、Play_for_dream、PICOXR_Dev、MetaVRDevs、magicleap、VRChat、BeatSaber、nathie、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- pimaxofficial most_recent 2133151935108988960 → 2133858332196958422。since_id 后 3 条为同一自串：根帖原创 2133858327176106468（2026-12-18T09:34:05.000Z）“Try our headsets. Join our seminar.”，Pimax 参加 Sim Formula Europe（MECC Maastricht，14-17 January）并在 SimRacingStore 展位试戴头显，XR 设备与展会，初筛留下；自回复 2133858329877430336（Gamechangers seminar）与 2133858332196958422（MECC Maastricht 门票）合成进该条。图片 t.co 换成 /photo/1，另两个 t.co 换成 https://simformula.eu/seminar 与 https://simformula.eu 。根帖回复数 1、中间回复数 1，串内仅此 3 条作者发言。edit_history 仅自身。
- ARealityEvent most_recent 2133121260762677752 → 2133854292150980927。原创 1 条 2133854292150980927（2026-12-18T09:18:03.000Z）“Xiaomi launches AI Glasses Pro with eye tracking and iris payments, and Magic Leap to build a Texas factory for up to 10 million AR waveguides a year.”，小米 AI Glasses Pro 与 Magic Leap 德州 AR 光波导工厂，XR 设备与技术，初筛留下。订阅 t.co 换成 https://na2.hubs.ly/H09LksN0 ，视频 t.co 换成 /video/1。回复数 0，无自回复。edit_history 仅自身。
- **official 100→100（+1/−1 cap）：** pimaxofficial 2133858327176106468（合成自回复 2133858329877430336、2133858332196958422）。丢掉最旧 1 条：PICOXR_Dev 2127698546845798783 “⏳ An app that freezes time, built end to end by Claude Code + Opus 5.5.”。lastBuildDate 更新为 Fri, 18 Dec 2026 12:09:15 GMT。
- **media-kol 100→100（+1/−1 cap）：** ARealityEvent 2133854292150980927。丢掉最旧 1 条：Dilmerv 2125723311925604424 “I just finished a guide on developing VR/MR experiences using Muse Code + Meta VR CLI + Unity CLI! 🛠️”。lastBuildDate 更新为 Fri, 18 Dec 2026 12:09:15 GMT。
- 已发出且仍保留的条目正文未改。
- 16:00 BJT 2026-12-18 轮次无变化、未提交：预检 18，仅 Dilmerv 最新 id 更新（2133773164408938742 → 2133775046955208934），since_id 后 23 条均为 iPhone Duo 会话内回复，无原创，入库 0。
- 上一有变更档：2026-12-18 12:00 BJT official +1、media-kol +1（3ea43cf）。

## 上一轮有记录：2026-12-18 12:00 BJT

- 预检 18 账号。对比基准是上一有记录轮次（08:00 BJT 2026-12-18）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：MetaVR_Official、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：PICOXR、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、PICOXR_Dev、MetaVRDevs、magicleap、VRChat、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- MetaVR_Official most_recent 2133266439650062498 → 2133715612840976488。原创 1 条 2133715612840976488（2026-12-18T00:06:59.000Z）“Watch the CFP first-round live from ESPN in 180° on Meta Quest 🏉”，CFP 首轮两场比赛在 Meta Quest 上以 ESPN 180° 直播，XR 应用与内容，初筛留下。长帖用 note_tweet 全文。两个 go.meta.me 短链换成 meta.com 真实地址，2 张图片补为 /photo/1、/photo/2。回复数 0，无自回复。edit_history 仅自身。
- nathie most_recent 2133689692298346773 → 2133741726938321260。since_id 后 1 条为回复 @msg（2133741726938321260），无原创，入库 0。
- Dilmerv most_recent 2133691993041871262 → 2133773164408938742。since_id 后 22 条（两页）均为回复别人，多在 iPhone 帖会话 2133688010424434831 内，无原创，入库 0。
- SadlyItsBradley most_recent 2133604458957578649 → 2133734591319957907。原创 1 条 2133717913274077689（2026-12-18T00:16:07.000Z）“I have something REALLY FREAKING EPIC to show off in tomorrows YouTube video”，预告明日 YouTube 视频（提到 cars, trucks, motorcycles），未说明是否 XR，拿不准留下；自回复 2133718368163147916 ““You wouldn’t download a car”” 合成进该条。视频 t.co 换成 /video/1。会话内作者发言仅此 2 条。另 1 条为纯转发 RT @arcturusvision 2133734591319957907，不收。edit_history 仅自身。
- **official 100→100（+1/−1 cap）：** MetaVR_Official 2133715612840976488。丢掉最旧 1 条：XREAL_Global 2127614426672967999 “What if the world around you became part of your instrument? 🎵”。lastBuildDate 更新为 Fri, 18 Dec 2026 04:03:13 GMT。
- **media-kol 100→100（+1/−1 cap）：** SadlyItsBradley 2133717913274077689（合成自回复 2133718368163147916）。丢掉最旧 1 条：Dilmerv 2125685976349421768 “For the next 2–3 weeks, I’m going to be extremely busy!”。lastBuildDate 更新为 Fri, 18 Dec 2026 04:03:13 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-18 08:00 BJT official +3、media-kol +3（fd633c4）。

## 上一轮有记录：2026-12-18 08:00 BJT

- 预检 18 账号。对比基准是上一有记录轮次（00:00 BJT 2026-12-18）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：PICOXR、VRChat、MetaVRDevs、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、magicleap、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- PICOXR most_recent 2133561030358008104 → 2133638026811396372。原创 1 条 2133638026811396372（2026-12-17T18:58:41.000Z）“See every detail. Read every word. Work in a whole new way.”，PICO 预告“virtual space”成为 productivity hub、Something new is coming，XR 相关，初筛留下。视频 t.co 换成 /video/1。回复数 0，无自回复。edit_history 仅自身。
- VRChat most_recent 2133338439374217636 → 2133669225940074758。该最新 id 是自回复 2133669225940074758 “Today's world thumbnail features Aurora Pines by _Froggi!”。根帖原创 1 条 2133669223717056642（2026-12-17T21:02:39.000Z）“It's the last Dev Update of the year!”，VRChat 年度最后一次 Dev Update（NYE 与一月计划），XR 应用与内容，初筛留下；自回复合成进该条。链接换成 https://ask.vrchat.com/t/developer-update-17-december-2026/49720 ，图片换成 /photo/1，自回复链接换成 https://vrchat.com/home/world/wrld_fe23e372-4e4b-4e11-ba3c-7e9dae2114af/info 。会话内作者发言仅此 2 条，其余回复来自他人。edit_history 仅自身。
- MetaVRDevs most_recent 2133268034517422100 → 2133640053327114266。原创 1 条 2133640053327114266（2026-12-17T19:06:44.000Z）“Wrap up 2026 with a new episode of VR Developer Level Up!  📺”，VR Developer Level Up 新一期（Unity/Unreal/Android/WebXR 更新、Meta VR Glasses 前的 gaze/pinch 交互），XR 技术与开发工具，初筛留下。长帖用 note_tweet 全文。YouTube t.co 换成 https://www.youtube.com/watch?v=ww-fyhC7p_8 。作者时间线此后无自回复，不合成。edit_history 仅自身。
- nathie most_recent 2133379478743118048 → 2133689692298346773。不带 exclude 查看 since_id 后 3 条：回复 @Dilmerv 1 条（2133689692298346773）、纯转发 RT @Sam_hlab 1 条（2133640838316187899）、回复 @bioshock 1 条（2133640641238208664），无原创，入库 0。
- Dilmerv most_recent 2133594727505432710 → 2133691993041871262。since_id 后原创 3 条：2133691993041871262（2026-12-17T22:33:07.000Z）“Well, I can now say that I am going to work on new YouTube videos on my own channel.”，预告自己频道新视频但未说明主题，拿不准留下；2133688010424434831（2026-12-17T22:17:18.000Z）“I’m not one to complain about a product, and I honestly love my iPhone Duo.”，iPhone 屏幕损坏，非 XR，丢弃；2133650741399368044（2026-12-17T19:49:12.000Z）“📣 XR devs, what an incredible year for VR! 🚀🕶️”，Meta for Developers 上线 VR Developer Level Up 新一期，回顾 Meta VR Glasses 与 VR 开发工具，XR 技术与开发工具，初筛留下；其自回复 2133650744008167695 “📌 Watch the full video at” 合成进该条，YouTube t.co 换成 https://www.youtube.com/watch?v=ww-fyhC7p_8 ；根帖视频 t.co 不在 note_tweet 全文中，未另加。长帖用 note_tweet 全文。其余为自回复（iPhone 帖自回复 2133689356930212267）及回复别人，不收。edit_history 仅自身。
- SadlyItsBradley most_recent 2133592828278157729 → 2133604458957578649。原创 1 条 2133596076305494280（2026-12-17T16:11:59.000Z）“AR Glasses are not the answer to the “visionOS problem””，讨论 AR 眼镜与 Vision Pro / 沉浸式 AR/VR，XR 设备观点，初筛留下。正文 280 字符，is_note_tweet 为 false，按返回原文照录（结尾 “They just add way more”）。另 2 条为回复别人（@mlajtos_mu “Agreed”、@mangoman917111），不收。作者时间线无该帖自回复，不合成。edit_history 仅自身。
- **official 100→100（+3/−3 cap）：** VRChat 2133669223717056642、MetaVRDevs 2133640053327114266、PICOXR 2133638026811396372。丢掉最旧 3 条：pimaxofficial 2127585821687726174 “Meet OpenMR — A Community for VR Enthusiasts”、BigscreenVR 2127492763239534805 “Only 12 Hours Left in our Cyber Monday Sale!”、getVITURE 2127473989991743725 “Big thanks to Simon Hill for including The Beast in @WIRED's list of can't-miss #CyberMonday accessory deals!”。lastBuildDate 更新为 Fri, 18 Dec 2026 00:07:20 GMT。
- **media-kol 100→100（+3/−3 cap）：** Dilmerv 2133691993041871262、Dilmerv 2133650741399368044（合成自回复 2133650744008167695）、SadlyItsBradley 2133596076305494280。丢掉最旧 3 条：nathie 2125682080684134443 “Can we just take a moment to appreciate the VR hands in Batman: Arkham Shadow?”、ARealityEvent 2125650804950626629 “We all know AI makes XR better.”、Dilmerv 2125649965460414943 “All, if you’re working with Meta XR SDKs, you can search our official developer docs directly from your terminal using M”。lastBuildDate 更新为 Fri, 18 Dec 2026 00:07:20 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-18 00:00 BJT official +3、media-kol +2（7f10d69）。

## 上一轮有记录：2026-12-18 00:00 BJT

- 预检 18 账号。对比基准是上一有记录轮次（16:00 BJT 2026-12-17）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：PICOXR、RokidGlobal、getVITURE、BeatSaber、Dilmerv、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、pimaxofficial、Play_for_dream、magicleap、VRChat、ARealityEvent、nathie。无 most_recent 低于 watermark，未做删帖核对。
- PICOXR most_recent 2132883583195128171 → 2133561030358008104。since_id 后 4 条均为回复别人（@gonduras、@ehabkhedrfathy、@ajsgamedev、@DedManWak），不收，入库 0。
- RokidGlobal most_recent 2133200480297800154 → 2133577963526652027。原创 1 条 2133577963526652027（2026-12-17T15:00:01.000Z）“Quick glance. What did you see first? 👀”，Rokid Color 全彩显示 CES 2027 预热，XR 设备，初筛留下。3 张图片 t.co 换成 /photo/1–/photo/3。会话内唯一回复来自他人，无自回复，不合成。edit_history 仅自身。
- getVITURE most_recent 2133304884577628556 → 2133589285940957678。原创 1 条 2133589285940957678（2026-12-17T15:45:00.000Z）“We're excited to welcome Jason England as our new Director of Communications, leading comms for VITURE.”，VITURE 人事并提及 XR/AR 眼镜与 CES 2027，XR 业务，初筛留下。链接换成 Tom's Guide 真实地址。另 1 条为回复 @MrJasonEngland “Welcome aboard, Jason!”，不收。回复数 0，无自回复。edit_history 仅自身。
- BeatSaber most_recent 2132993113903800349 → 2133565430535000229。原创 1 条 2133565430535000229（2026-12-17T14:10:13.000Z）“Even the phones in the crowd are moshing. @beatsaberita fit right in. 📱🤘”，Beat Saber 相关视频，VR 内容，初筛留下。视频 t.co 换成 /video/1。回复数 0。edit_history 仅自身。
- Dilmerv most_recent 2133306962234298409 → 2133594727505432710。原创 2 条均留下：2133594727505432710（2026-12-17T16:06:37.000Z）“I’m starting to plan my trip to MIT Reality Hack next year!”，MIT Reality Hack 与 XR 行业，XR 活动；2133581340885025086（2026-12-17T15:13:26.000Z）“New video dropping today on our Meta for Developers YouTube channel! 🚀🕶️”，Meta VR Glasses 与 VR 开发工具年度回顾视频预告。后者为编辑后版本（edit_history 含 2133580651546939592），编辑前 id 不在 feed 中，按当前 id 入库。另 1 条为纯转发自己的 2133306958853865614，不收。两条回复数 0。
- SadlyItsBradley most_recent 2133454976391467372 → 2133592828278157729。since_id 后 3 条：纯转发 2 条（RT @jsauxofficial、RT @Machinedelusion），回复别人 1 条（@prismexpress），入库 0。
- **official 100→100（+3/−3 cap）：** getVITURE 2133589285940957678、RokidGlobal 2133577963526652027、BeatSaber 2133565430535000229。丢掉最旧 3 条：getVITURE 2127467305105781015 “⏰ FINAL HOURS.”、MetaVRDevs 2127466488475099519 “Don't leave your players guessing why a move won't work.”、getVITURE 2127459201392005628。lastBuildDate 更新为 Thu, 17 Dec 2026 16:10:08 GMT。
- **media-kol 100→100（+2/−2 cap）：** Dilmerv 2133594727505432710、Dilmerv 2133581340885025086。丢掉最旧 2 条：Dilmerv 2125605830888165521、nathie 2125587072400384338 “You can officially start voting for VR Game of the Year!”。lastBuildDate 更新为 Thu, 17 Dec 2026 16:10:08 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-17 16:00 BJT media-kol +1（3651b24）。

## 上一轮有记录：2026-12-17 16:00 BJT


- 预检 18 账号。对比基准是上一轮（12:00 BJT 2026-12-17）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：XREAL_Global、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、BeatSaber、ARealityEvent、nathie、Dilmerv。无 most_recent 低于 watermark，未做删帖核对。
- XREAL_Global most_recent 2133149549179064645 → 2133470722563711456。since_id 后共 7 条，全部为纯转发（RT @GetFitOverForty 2133296207854510210、RT @Naysy 2132622667182399896、RT @anshelsag 2133421542545777125、RT @tobalog 2133150607758487994、RT @itmedia_news 2133337653038989379、RT @lifehacker 2133411903900635628、RT @ssamat 2133298525249146969），无原创，入库 0。
- SadlyItsBradley most_recent 2133380999148970368 → 2133454976391467372。since_id 后共 3 条：原创 1 条 2133451502379503825（2026-12-17T06:37:30.000Z）“Editing a new video for the YouTubes, should be out tomorrow or the day after”，预告新视频、3D 素材将明显更好且高帧率；回复里提到在头显内剪辑与 Apple Vision Pro，XR 内容，拿不准也留下，初筛留下。图片 t.co 换成 /photo/1。会话内无作者自回复，不合成。edit_history 仅自身。另 2 条为回复别人（回复 @GlitchyMagic_ “Yeah”、回复 @PSYCHOV3N0M “What is dead shall never die”），不收。
- **official 100 不变（+0）：** 无新原创。lastBuildDate 保持 Thu, 17 Dec 2026 04:07:09 GMT。
- **media-kol 100→100（+1/−1 cap）：** SadlyItsBradley 2133451502379503825。丢掉最旧 1 条：Dilmerv 2125501625792147675 “Daniel didn’t get enough visibility on this, but honestly, this is INSANELY good! 🤯”。lastBuildDate 更新为 Thu, 17 Dec 2026 08:10:45 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-17 12:00 BJT official +1（ab20cb2）。

## 上一轮有记录：2026-12-17 12:00 BJT

- 预检 18 账号。对比基准是上一轮（08:00 BJT 2026-12-17）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：BigscreenVR、nathie、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、BeatSaber、ARealityEvent、Dilmerv。无 most_recent 低于 watermark，未做删帖核对。
- BigscreenVR most_recent 2133309609423364111 → 2133390246889029916。原创 1 条 2133390246889029916（2026-12-17T02:34:05.000Z）“Don't Delay! Get your Bigscreen Beyond 2 in time for Christmas!”，Bigscreen Beyond 2 圣诞前下单提醒（12 月 18 日前订购），XR 设备，初筛留下。t.co 换成 https://store.bigscreenvr.com/blogs/beyond/beyond-2-holiday-update ；图片换成 /photo/1。回复数 0，无自回复。edit_history 仅自身。
- nathie most_recent 2133317692115632224 → 2133379478743118048。该最新 id 是回复 @Femgeta，回复别人不收，无入库。
- SadlyItsBradley most_recent 2133275465460646100 → 2133380999148970368。since_id 后共 4 条：纯转发 3 条（RT @GregMadison 2133380350164509171、RT @GregMadison 2133380348058951711、RT @arcturusvision 2133361351884189993），回复别人 1 条（回复 @GregMadison），无原创，入库 0。
- **official 100→100（+1/−1 cap）：** BigscreenVR 2133390246889029916。丢掉最旧 1 条：htcvive 2127453891704836417 “Cyber Monday.”。lastBuildDate 更新为 Thu, 17 Dec 2026 04:07:09 GMT。
- **media-kol 100 不变（+0）：** 无新原创。lastBuildDate 保持 Thu, 17 Dec 2026 00:07:00 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-17 08:00 BJT official +5、media-kol +1（c967aa0）。

## 上一轮有记录：2026-12-17 08:00 BJT

- 预检 18 账号。对比基准是上一轮（00:00 BJT 2026-12-17）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：MetaVR_Official、MetaVRDevs、BigscreenVR、getVITURE、VRChat、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：PICOXR、PICOXR_Dev、htcvive、XREAL_Global、RokidGlobal、pimaxofficial、Play_for_dream、magicleap、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- MetaVR_Official most_recent 2132974165674385602 → 2133266439650062498。原创 1 条 2133266439650062498（2026-12-16T18:22:08.000Z）“Watch your favorites with select movies now in 3D on Peacock through Meta Quest.”，Meta Quest 上 Peacock 3D 电影，XR 应用与内容，初筛留下。三张图片换成 /photo/1、/photo/2、/photo/3。会话内回复均来自他人，无自回复。edit_history 仅自身。
- MetaVRDevs most_recent 2132915523428270423 → 2133268034517422100。原创 1 条 2133268034517422100（2026-12-16T18:28:28.000Z）“If you're prototyping VR interactions in Unity, Muse Code and Meta VR CLI can help you get to a playable version sooner.”，Meta VR 开发指南（Muse Code + Meta VR CLI），XR 技术与开发工具，初筛留下。bit.ly 换成 https://developers.meta.com/vr/blog/muse-code-meta-vr-cli-unity/?utm_source=social-x&utm_medium=MVRD&utm_campaign=organic&utm_content=musecodevrcli ；视频换成 /video/1。回复数 0，无自回复。edit_history 仅自身。
- BigscreenVR most_recent 2132916445428187465 → 2133309609423364111。该最新 id 是回复 @HobkinBoi，不收。原创（引用自己）1 条 2133297360868376582（2026-12-16T20:25:00.000Z）“What's the first thing you're gonna play if you win one? (other than @VRChat , which you'll obviously play first).”，引用 BigscreenVR 自己的 VRChat 圣诞头显抽奖帖 2130709559811383711，XR 设备活动，初筛留下；被引全文附在“引用 @BigscreenVR：”之后。会话内 BigscreenVR 其余发言均为回复他人，无自回复串。edit_history 仅自身。
- getVITURE most_recent 2132929752004481136 → 2133304884577628556。exclude=replies,retweets 后 result_count 0，最新为回复/转发，无入库。
- VRChat most_recent 2132992002656481411 → 2133338439374217636。原创 2 条：2133266781187846266（2026-12-16T18:23:29.000Z）“Have you visited Virtual Market (Vket) yet? ❄️”，VRChat 内 Virtual Market 与 VketReal，XR 应用与内容，初筛留下；自回复 2133266783876624633 “👉 Visit this page for VketReal:” 合成进该条，链接换成 https://vket.com/en/lp/2026Winter_real/visit ，视频换成 /video/1。2133338439374217636（2026-12-16T23:08:14.000Z）“so how are those Steam Replays”，未直接提到 XR，但是否与 VRChat 的 Steam 回顾相关拿不准，按拿不准留下。会话内回复均来自他人，无其他自回复。edit_history 仅自身。
- nathie most_recent 2132962676867272756 → 2133317692115632224。exclude 后 result_count 0，最新为回复/转发，无入库。
- Dilmerv most_recent 2132894513664524709 → 2133306962234298409。该最新 id 是对自己根帖的自回复。根帖 2133306958853865614（2026-12-16T21:03:08.000Z）“📣 My new blog post is finally out! 🚀”，Muse Code + Meta VR CLI + Unity CLI 加速 VR/MR 开发的博客，XR 技术与开发工具，初筛留下；自回复 2133306962234298409 合成进该条，链接换成 https://developers.meta.com/vr/blog/muse-code-meta-vr-cli-unity/ ；视频换成 /video/1。edit_history 仅自身。
- SadlyItsBradley most_recent 2133027360060350792 → 2133275465460646100。exclude 后 result_count 0，最新为回复/转发，无入库。
- **official 100→100（+5/−5 cap）：** VRChat 2133338439374217636、BigscreenVR 2133297360868376582、MetaVRDevs 2133268034517422100、VRChat 2133266781187846266（合成自回复 2133266783876624633）、MetaVR_Official 2133266439650062498。丢掉最旧 5 条：XREAL_Global 2127447781585396049 “LAST CALL! ⏰🔥”；PICOXR 2127432642865901810 “Left your controllers on the table?”；RokidGlobal 2127432471214281200 “Last chance ⏳”；PICOXR 2127385741693276382 “Don't miss the opportunity to be part of the PICO Space Program!”；RokidGlobal 2127383643945312616 “Rokid Open Day Seoul 2026 is a wrap 🇰🇷 Thank you to every developer and partner who joined us.”。lastBuildDate 更新为 Thu, 17 Dec 2026 00:07:00 GMT。
- **media-kol 100→100（+1/−1 cap）：** Dilmerv 2133306958853865614（合成自回复 2133306962234298409）。丢掉最旧 1 条：Dilmerv 2125337486905717034 “I'm writing a new guide for building VR/MR games with Muse Code + Meta VR CLI + Unity VR CLI 🛠️”。lastBuildDate 更新为 Thu, 17 Dec 2026 00:07:00 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-17 00:00 BJT official +1（f4acfe9）。

## 上一轮有记录：2026-12-17 00:00 BJT

- 预检 18 账号。对比基准是上一轮（20:00 BJT 2026-12-16）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：RokidGlobal。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、BeatSaber、ARealityEvent、nathie、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- RokidGlobal most_recent 2132490797232631896 → 2133200480297800154。原创 1 条 2133200480297800154（2026-12-16T14:00:02.000Z）“Rokid is officially in the Middle East! 🇦🇪”，Rokid 参加 GITEX GLOBAL 2026（迪拜），XR 展会与活动，初筛留下。三张图片换成 /photo/1、/photo/2、/photo/3。回复数 0，无自回复。edit_history 仅自身。
- **official 100→100（+1/−1 cap）：** RokidGlobal 2133200480297800154。丢掉最旧 1 条：PICOXR_Dev 2127286304065159334 “🚀 Never opened Unity? Build for PICO anyway: your AI agent writes the Unity + C# with you.”。lastBuildDate 更新为 Wed, 16 Dec 2026 16:02:50 GMT。
- **media-kol 100 不变（+0）：** 无新原创。lastBuildDate 保持 Wed, 16 Dec 2026 00:09:13 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-16 20:00 BJT official +3（693bdd3）。

## 上一轮有记录：2026-12-16 20:00 BJT

- 预检 18 账号。对比基准是上一轮（16:00 BJT 2026-12-16）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉取：XREAL_Global、pimaxofficial、magicleap、ARealityEvent。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、RokidGlobal、getVITURE、Play_for_dream、VRChat、BeatSaber、nathie、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。（16:00 BJT 2026-12-16 一轮无内容变化，未提交，STATUS 未单独记录。）
- XREAL_Global most_recent 2133031538539528585 → 2133149549179064645。since_id 时间线返回 0 条，按 id 取到原创 1 条 2133149549179064645（2026-12-16T10:37:39.000Z）“We hear you 👀”，XREAL AURA 即将到来的软件更新（手势追踪、DP-in 有线投屏、散热），XR 设备系统更新，初筛留下。无链接、无附图。回复数 0，无自回复。edit_history 仅自身。
- pimaxofficial most_recent 2132167828509708569 → 2133151935108988960。原创 1 条 2133151935108988960（2026-12-16T10:47:08.000Z）“See what's next in PC VR.”，Pimax 参加 CES 2027 展位 #20954，XR 展会，初筛留下。链接换成 https://store.pimax.com/blogs/blogs/see-whats-next-in-pc-vr-pimax-at-ces-2027 。会话内仅他人回复，无自回复。edit_history 仅自身。
- magicleap most_recent 2130392130216395098 → 2133170283460628782。原创 1 条 2133170283460628782（2026-12-16T12:00:02.000Z）“Our custom-built simulation tools help engineers explore more waveguide design possibilities, identify promising candidates faster, and make better use of development time.”，Magic Leap 光波导设计仿真工具，XR 技术与零部件，初筛留下。链接换成 https://www.magicleap.com/stories/how-simulation-narrows-the-waveguide-design-space ；图片换成 /photo/1。会话内无回复。edit_history 仅自身。
- ARealityEvent most_recent 2128142169747980300 → 2133121260762677752。1 条为纯转发（RT @phaiworld），不收，入库 0。
- **official 100→100（+3/−3 cap）：** magicleap 2133170283460628782、pimaxofficial 2133151935108988960、XREAL_Global 2133149549179064645。丢掉最旧 3 条：BigscreenVR 2127110783364657656 “Only 36 Hours left to take advantage of our biggest sale ever!”；PICOXR 2127070212134457498 “Looking for something different to play?”；PICOXR 2126768180123115571 “Join the Winx and Epic Roller Coasters on a magical adventure as Bloom races to Cloud Tower to save her friends! 🧚‍♀️”。lastBuildDate 更新为 Wed, 16 Dec 2026 12:08:58 GMT。
- **media-kol 100 不变（+0）：** 无新原创。lastBuildDate 保持 Wed, 16 Dec 2026 00:09:13 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-16 12:00 BJT official +2（7db5bdb）。

## 上一轮有记录：2026-12-16 12:00 BJT

- 预检 18 账号。对比基准是上一轮（08:00 BJT 2026-12-16）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉时间线：XREAL_Global、VRChat、BeatSaber、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、magicleap、ARealityEvent、nathie、Dilmerv。无 most_recent 低于 watermark，未做删帖核对。
- XREAL_Global most_recent 2132807908647657646 → 2133031538539528585。5 条均为纯转发（RT @tokufxug、RT @MoguraVR、RT @androidcentral、RT @9to5Google、RT @PCMag），不收，入库 0。
- VRChat most_recent 2132919114079281402 → 2132992002656481411。原创 1 条 2132992002656481411（2026-12-16T00:11:37.000Z）“VRChat’s New Year’s Eve performance includes bbno$ and… Ironmouse?!”，VRChat 跨年夜演出，XR 应用与内容，初筛留下。链接换成 https://vrch.at/nye27-x ；图片换成 /photo/1。会话内无自回复。edit_history 仅自身。
- BeatSaber most_recent 2132942667470266709 → 2132993113903800349。原创 1 条 2132993113903800349（2026-12-16T00:16:02.000Z）“New to Beat Saber? 🤘”，Beat Saber 游戏与 Rock Mixtape 2: Heavy Hitters 捆绑包，XR 游戏内容，初筛留下。链接换成 https://linktr.ee/beatsaber ；图片换成 /photo/1。会话内无自回复。edit_history 仅自身。
- SadlyItsBradley most_recent 2132983967427199097 → 2133027360060350792。1 条为纯转发（RT @Michael_Moroz_），不收，入库 0。
- **official 100→100（+2/−2 cap）：** BeatSaber 2132993113903800349、VRChat 2132992002656481411。丢掉最旧 2 条：XREAL_Global 2126738783626207473 “Concepts is now on XREAL AURA. ✍️”；VRChat 2126737891057402193 “❄️ Virtual Market 2026 Winter is coming soon! ❄️”。lastBuildDate 更新为 Wed, 16 Dec 2026 04:03:04 GMT。
- **media-kol 100 不变（+0）：** 无新原创。lastBuildDate 保持 Wed, 16 Dec 2026 00:09:13 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-16 08:00 BJT official +9、media-kol +1（cdb9315）。

## 上一轮有记录：2026-12-16 08:00 BJT

- 预检 18 账号。对比基准是上一轮（00:00 BJT 2026-12-16）的 most_recent watermark。最新 id 高于该 watermark 且本轮已拉时间线：MetaVR_Official、MetaVRDevs、PICOXR、BigscreenVR、getVITURE、Play_for_dream、VRChat、BeatSaber、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：PICOXR_Dev、htcvive、XREAL_Global、RokidGlobal、pimaxofficial、magicleap、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。（00:00 BJT 2026-12-16 一轮无内容变化，未提交，STATUS 未单独记录。）
- MetaVR_Official most_recent 2131502459042574712 → 2132974165674385602。原创 2 条留下：2132974165674385602（2026-12-15T23:00:44.000Z）“Holiday plans: finally getting everyone online at the same time 🎮”，Meta VR 官方号节日帖，未明说但拿不准，初筛留下；2132927929310974024（2026-12-15T19:57:00.000Z）“No matter your interests, Meta Quest has a way to help you get more into what you’re into.”，Meta Quest 宣传，XR 设备，初筛留下。视频换成 /video/1。会话内无自回复。edit_history 仅自身。
- MetaVRDevs most_recent 2132539546277736499 → 2132915523428270423。原创 1 条 2132915523428270423（2026-12-15T19:07:43.000Z）“A rubberband sparked a galaxy. 🌌”，nDreams “Oh My Galaxy!” Meta Quest 手势解谜游戏开发者故事，XR 应用与内容，初筛留下。bit.ly 换成 https://developers.meta.com/vr/discover/success-stories/ndreams/?utm_source=social-x&utm_medium=MVRD&utm_campaign=organic&utm_content=ogmygalaxyss ；视频换成 /video/1。
- PICOXR most_recent 2132820440771105038 → 2132883583195128171。原创 1 条 2132883583195128171（2026-12-15T17:00:47.000Z）“VR can take you anywhere.”，PICO 新品预告，XR 设备，初筛留下。会话内无自回复。视频换成 /video/1。
- BigscreenVR most_recent 2130720953567264957 → 2132916445428187465。该最新 id 是回复 @piknickli，不收。原创（引用自己）1 条 2132911650072305969（2026-12-15T18:52:19.000Z）“Oh man i hope i win one 🤞🤞”，引用 BigscreenVR 自己的 VRChat 圣诞头显抽奖帖 2130709559811383711，XR 设备活动，初筛留下；被引全文附在“引用 @BigscreenVR：”之后。
- getVITURE most_recent 2132590478767829436 → 2132929752004481136。该最新 id 是回复 @gahl_peter，不收。原创 1 条 2132928873713062190（2026-12-15T20:00:46.000Z）““I tested a lot of smart glasses in 2026, and (The Beast) were some of my absolute favorites.””，VITURE The Beast 获 Mashable 2026 最佳大屏娱乐 XR 眼镜，XR 设备，初筛留下。链接换成 https://mashable.com/tech/best-gadgets-2026 。
- Play_for_dream most_recent 2130361776189407380 → 2132898490498036185。原创 1 条 2132898490498036185（2026-12-15T18:00:02.000Z）“Your perfect winter night in VR? ❄️”，VR 冬日社交场景互动帖，XR 内容，初筛留下。视频换成 /video/1。
- VRChat most_recent 2131535754262388739 → 2132919114079281402。该最新 id 是回复 @FuwaBunny_，不收。原创 1 条 2132917210821656870（2026-12-15T19:14:25.000Z）“The Makeship VRCat Second Edition plushie has extended the campaign deadline to Dec 25!”，VRChat 官方 VRCat 毛绒玩具预购延期，属周边而非 XR 本体，拿不准，初筛留下。链接换成 https://www.makeship.com/products/vrcat-2nd-edition-plush ；动图换成 /photo/1。
- BeatSaber most_recent 2132489865388347528 → 2132942667470266709。原创 1 条 2132942667470266709（2026-12-15T20:55:34.000Z）“🎬 Our new Dev Bloq is live!”，Beat Saber Rock Mixtape 2: Heavy Hitters 与 OST 9 开发幕后，XR 游戏内容，初筛留下。链接换成 https://youtu.be/0nh65nP5FHY ；视频换成 /video/1。
- nathie most_recent 2132819294975091151 → 2132962676867272756。原创 1 条 2132912156337402207（2026-12-15T18:54:20.000Z）“Crazy how in just a few years my AR smart glasses collection has outgrown a decade’s worth of VR headsets.”，AR 智能眼镜与 VR 头显收藏对比，XR 内容，初筛留下。其余 5 条为回复别人，不收。会话内该帖之后的回复是回复 @officialanvith，不是自回复。
- Dilmerv most_recent 2131884296923418707 → 2132894513664524709。2 条均为纯转发（RT @OscarFalmer、RT @JaimePichardoG），不收，入库 0。
- SadlyItsBradley most_recent 2132523015321567344 → 2132983967427199097。3 条均为纯转发（RT @h4nkdog、RT @doomdave、RT @pushmatrix），不收，入库 0。
- 以上新帖 edit_history 均仅自身，无作者编辑。
- **official 100→100（+9/−9 cap）：** MetaVR_Official 2132974165674385602、BeatSaber 2132942667470266709、getVITURE 2132928873713062190、MetaVR_Official 2132927929310974024、VRChat 2132917210821656870、MetaVRDevs 2132915523428270423、BigscreenVR 2132911650072305969、Play_for_dream 2132898490498036185、PICOXR 2132883583195128171。丢掉最旧 9 条：BigscreenVR 2126732947802001758 “Don't let them tell you there is nothing to do in VR.”；XREAL_Global 2126647301577843149 “For Gabor, the creative process is as important as the finished work.”；BigscreenVR 2126409459471950110 “Our Black Friday Sale is happening!”；BeatSaber 2126378527427613042 “🎧 OST 9 is now streaming!”；MetaVR_Official 2126376646148010372 “Front-row energy for The Lone Star Showdown.”；getVITURE 2126367271157199084 “BIG NEWS! VITURE Beast and Pro 2 are now in stores at @BestBuy! 🙌”；XREAL_Global 2126360766894809462 “This Black Friday just got XREAL! 🖤🔥”；PICOXR 2126345463531966687 “Not just for gaming.”；RokidGlobal 2126342685212717557 “Rokid Glasses Hackathon 👓 Build remotely.”。lastBuildDate 更新为 Wed, 16 Dec 2026 00:09:13 GMT。
- **media-kol 100→100（+1/−1 cap）：** nathie 2132912156337402207。丢掉最旧 1 条：Dilmerv 2125316559140700577 “XR Devs Tips: Static MRUK occlusion 🛹”。lastBuildDate 更新为 Wed, 16 Dec 2026 00:09:13 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-15 20:00 BJT official +7、media-kol +2（a96ba80）。

## 上一轮有记录：2026-12-15 20:00 BJT

- 预检 18 账号。对比基准是上一有记录档（16:00 BJT 2026-12-14）的 most_recent watermark；其间仓库停在 4244391，无提交。最新 id 高于该 watermark 且本轮已拉时间线：MetaVRDevs、PICOXR、XREAL_Global、RokidGlobal、getVITURE、BeatSaber、nathie、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、PICOXR_Dev、htcvive、BigscreenVR、pimaxofficial、Play_for_dream、magicleap、VRChat、ARealityEvent、Dilmerv。无 most_recent 低于 watermark，未做删帖核对。
- MetaVRDevs most_recent 2131547347666755845 → 2132539546277736499。原创 1 条 2132539546277736499（2026-12-14T18:13:43.000Z）“How should your Meta Quest app's UI adapt to the Meta VR Glasses field of view?”，Meta VR Glasses 视野下的 Quest 应用 UI 设计指南，XR 开发工具/设计，初筛留下。bit.ly 换成 https://developers.meta.com/vr/blog/designing-for-the-meta-vr-glasses-field-of-view/?utm_source=social-x&utm_medium=MVRD&utm_campaign=organic&utm_content=FieldofView ；视频换成 /video/1。edit_history 仅自身。
- PICOXR most_recent 2130694986413080965 → 2132521452993974764。该最新 id 是对根帖 2132521449558839627 的自回复。根帖（2026-12-14T17:01:48.000Z）“Today it’s possible to rebuild your favorite games with AI.”，PICO Developer Series：用 AI 在 PICO 混合现实中重建 Super Mario 64，XR 开发/内容，初筛留下；自回复 2132521452993974764 合成进该条。视频换成 /video/1；bit.ly 换成 YouTube 真实地址；PICO CLI 链接换成 https://developer.picoxr.com/resources/ 。
- XREAL_Global most_recent 2132379704858669082 → 2132807908647657646。since_id 后共 4 条：转发 2 条（RT @PCMag、RT @androidcentral）不收；原创 2 条留下。2132681239148765300（2026-12-15T03:36:45.000Z）“Smoother interactions. Clearer content. More possibilities.”，XREAL AURA 即将到来的软件更新详情（散热、手势、DP-in、空间相册、应用生态），XR 设备系统更新，初筛留下。edit_history 先前版本 2132678703645860282 已不存在，且不在 feed 中，按当前版本入库。6 张图同一 t.co，正文附 /photo/1 至 /photo/6。2132807908647657646（2026-12-15T12:00:05.000Z）“🏆 Ending 2026 on a high note!”，XREAL 1S 获 Mashable 2026 最佳生产力 XR 眼镜，XR 设备，初筛留下。附图换成 /photo/1。
- RokidGlobal most_recent 2132128421249728830 → 2132490797232631896。原创 1 条 2132490797232631896（2026-12-14T15:00:00.000Z）“Hi Rokid 1.19.0 is here.”，Hi Rokid 应用与 YodaOS-Sprite 配套更新，AI 眼镜软件，初筛留下。另有转发 @shi3z 1 条不收。附图换成 /photo/1。
- getVITURE most_recent 2132197745649975536 → 2132590478767829436。该最新 id 是回复 @jsega1974。since_id 后原创 1 条 2132573854362914872（2026-12-14T20:30:02.000Z）“The Sweetest Screen of the Season. 🍪”，VITURE XR/AR 眼镜圣诞折扣最高 45%，XR 设备价格，初筛留下。其余为回复别人，不收。链接换成 http://viture.com/christmas 与 http://viture.us/christmas ；附图换成 /photo/1。
- BeatSaber most_recent 2132164549340024988 → 2132489865388347528。原创 1 条 2132489865388347528（2026-12-14T14:56:18.000Z）“Monday. Alarm goes off. Body says no. Bullet For My Valentine says: 🔊”，Beat Saber 曲目宣传视频，XR 游戏内容，初筛留下。另有回复 @Agente_Enders 1 条不收。视频换成 /video/1。
- nathie most_recent 2132243351642788262 → 2132622354622906637。原创 2 条留下：2132622354622906637（2026-12-14T23:42:46.000Z）“Me when someone tweets “VR is dead””，VR 相关梗，初筛留下；2132493183519248566（2026-12-14T15:09:29.000Z）“Whatever happened to VR demo stations? How do we expect VR to go mainstream if people can't even try it?”，VR 体验/普及讨论，初筛留下。回复别人 3 条不收。视频换成 /video/1。
- SadlyItsBradley most_recent 2132298230968807858 → 2132523015321567344。该最新 id 是转发 @h4nkdog，纯转发不收；since_id 后无原创，入库 0。
- **official 100→100（+7/−7 cap）：** XREAL_Global 2132807908647657646、XREAL_Global 2132681239148765300、getVITURE 2132573854362914872、MetaVRDevs 2132539546277736499、PICOXR 2132521449558839627（合成自回复 2132521452993974764）、RokidGlobal 2132490797232631896、BeatSaber 2132489865388347528。丢掉最旧 7 条：pimaxofficial 2126330328172388610 “Our redesigned Support Center and dedicated YouTube channel are now live!”；XREAL_Global 2126285156772143410 “Where tradition meets another dimension. 🌿”；BigscreenVR 2126093369474748569 “When they had buddy playing VR in the trailer I didn't expect THIS.”；Play_for_dream 2126013122859221062 “Grateful for the worlds we explore and the people we share them with. 🧡”；XREAL_Global 2125998268635115626 “Grateful for every moment. 🧡”；BeatSaber 2125978970055135606 “310 BPM. "Flameblade" by @cametek.”；RokidGlobal 2125972066050757017 “Thankful for this community today and every day.”。lastBuildDate 更新为 Tue, 15 Dec 2026 12:05:03 GMT。
- **media-kol 100→100（+2/−2 cap）：** nathie 2132622354622906637、nathie 2132493183519248566。丢掉最旧 2 条：SadlyItsBradley 2125293622560170322 “My “Spatial Darkroom” app has a Live 3D View feature that ensures both lenses on my Canon stereo camera is set to the co”；nathie 2125289841910813055 “Here's a unique behind-the-scenes look at how the NYPD is using VR to train officers to respond to a wide range of calls”。lastBuildDate 更新为 Tue, 15 Dec 2026 12:05:03 GMT。
- 已发出且仍保留的条目正文未改。
- 上一有变更档：2026-12-14 16:00 BJT official +1（4244391）。

## 上一轮有记录：2026-12-14 16:00 BJT


- 预检 18 账号；最新 id 高于上一轮（12:00 BJT 2026-12-14）watermark 且本轮已拉时间线：XREAL_Global。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、BeatSaber、ARealityEvent、nathie、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。（12:00 BJT 2026-12-14 一轮无内容变化，未提交，STATUS 未单独记录。）
- XREAL_Global most_recent 2130947187932869076 → 2132379704858669082。该最新 id 是转发 @ShinyQuagsire（Monado driver for XREAL Aura on macOS），纯转发不收。since_id 2130947187932869076 后共 7 条：转发 6 条，原创 1 条 2132373210700402791（2026-12-14T07:12:45.000Z）“We hear you 👀”，预告 XREAL AURA 软件更新（手势追踪、DP-in 有线镜像、散热），XR 设备系统更新，初筛留下。该帖 edit_history 含 4 个先前版本 id（2132371360848769171 / 2132372513158021592 / 2132373104563482665 / 2132373169612943442），均不在 feed 中，按当前版本 2132373210700402791 入库。会话内无回复，无自回复。附图 t.co 换成 /photo/1。
- **official 100→100（+1/−1 cap）：** XREAL_Global XREAL AURA 软件更新预告 2132373210700402791。丢掉最旧 1 条：VRChat 2125953646907322831 “Mrow? What's this?!”。lastBuildDate 更新为 Mon, 14 Dec 2026 08:05:10 GMT。
- **media-kol 100 不变**，lastBuildDate 仍为 Mon, 14 Dec 2026 00:08:46 GMT。
- top guid 抽查：official 现为 XREAL_Global 2132373210700402791 / pimaxofficial 2132167828509708569 / BeatSaber 2132164549340024988；media-kol 现为 nathie 2132243351642788262 / nathie 2132110824483275119 / Dilmerv 2131486734743400515。
- 上一有变更档：2026-12-14 08:00 BJT official +2、media-kol +1（ae686f4）。

## 上一轮有记录：2026-12-14 08:00 BJT

- 预检 18 账号；最新 id 高于上一轮（00:00 BJT 2026-12-14）watermark 且本轮已拉时间线：getVITURE、pimaxofficial、BeatSaber、nathie。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、Play_for_dream、magicleap、VRChat、ARealityEvent、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- getVITURE most_recent 2131928686819680326 → 2132197745649975536。该最新 id 是转发 @GameSpot（Cyberpunk 2077 $599），纯转发不收。since_id 2131486438760018228 后共 6 条：转发 3 条、回复别人 3 条，无原创，入库 0。
- pimaxofficial most_recent 2131301231654023438 → 2132167828509708569。since_id 后原创 1 条：2132167828509708569（2026-12-13T17:36:38.000Z）“11 years of Pimax, and our biggest price drop yet.”，Pimax Dream Air / Crystal Super 降价，XR 设备价格，初筛留下。会话内回复均来自他人，无自回复。edit_history 仅自身，无作者编辑。YouTube t.co 换成 https://youtu.be/g8RrR4sijs8。
- BeatSaber most_recent 2131828956982620399 → 2132164549340024988。since_id 后原创 1 条：2132164549340024988（2026-12-13T17:23:36.000Z）“Rock Mixtape 2 hits hard. So did its big brother, four years ago today. 🤘”，Beat Saber Rock Mixtape 音乐包，VR 游戏内容，初筛留下。会话内回复均来自他人，无自回复。edit_history 仅自身，无作者编辑。视频 t.co 换成 /video/1。
- nathie most_recent 2132111252730130858 → 2132243351642788262。since_id 2132110824483275119 后共 5 条：新原创 1 条 2132243351642788262（2026-12-13T22:36:44.000Z）“Here's a first look at what it's like to step inside your favorite movies in VR using Astra 6.3.”，VR 内走进电影场景，VR 内容，初筛留下；回复别人 3 条不收；已合成的自回复 Source 2132111252730130858 跳过。会话内回复均来自他人，无自回复。edit_history 仅自身，无作者编辑。视频来自 @h4nkdog 原帖，t.co 按惯例换成 https://x.com/h4nkdog/status/2132187434460774697/video/1。
- **official 100→100（+2/−2 cap）：** pimaxofficial 11 years price drop 2132167828509708569；BeatSaber Rock Mixtape 2132164549340024988。丢掉最旧 2 条：XREAL_Global 2125924529704771679 “Your room, meet your Blender scene. 🎨” / XREAL_Global 2125849255621636496 “Words you can walk around.”。lastBuildDate 更新为 Mon, 14 Dec 2026 00:08:46 GMT。
- **media-kol 100→100（+1/−1 cap）：** nathie Astra 6.3 movies in VR 2132243351642788262。丢掉最旧 1 条：Dilmerv 2125247608570679721 “Awesome to see more detailed hand gestures with Meta Ray-Ban Displays.”。lastBuildDate 更新为 Mon, 14 Dec 2026 00:08:46 GMT。
- top guid 抽查：official 现为 pimaxofficial 2132167828509708569 / BeatSaber 2132164549340024988 / RokidGlobal 2132128421249728830；media-kol 现为 nathie 2132243351642788262 / nathie 2132110824483275119 / Dilmerv 2131486734743400515。
- 上一有变更档：2026-12-14 00:00 BJT official +1、media-kol +1（9eba77f）。

## 上一轮有记录：2026-12-14 00:00 BJT

- 预检 18 账号；最新 id 高于上一轮（20:00 BJT 2026-12-13）watermark 且本轮已拉时间线：RokidGlobal、nathie。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、BeatSaber、ARealityEvent、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。（12:00、16:00、20:00 BJT 2026-12-13 三轮无内容变化，未提交，STATUS 未单独记录。）
- RokidGlobal most_recent 2131041252187525520 → 2132128421249728830。since_id 2131041252187525520 后共 1 条，原创：2132128421249728830（2026-12-13T15:00:03.000Z）“🎄 Christmas Giveaway: Match & Win 1 of 3 Rokid AI Glasses Style 👓”，Rokid AI 眼镜圣诞抽奖，AI 眼镜产品，初筛留下。会话内无自回复。edit_history 仅自身，无作者编辑。附图 t.co 换成 /photo/1。
- nathie most_recent 2131872699777728890 → 2132111252730130858。该最新 id 是对自己根帖 2132110824483275119 的自回复 “Source:”。since_id 2131095107474510323 后新原创 1 条：2132110824483275119（2026-12-13T13:50:07.000Z）“Came across this great comment on why VR still hasn’t gone mainstream. Do you agree?”，讨论 VR 为何尚未主流，VR 内容，初筛留下；自回复 2132111252730130858 的 Reddit 来源链接合成进该条。另有回复 @stspanho 1 条（2132108461311656179），回复别人不收。edit_history 仅自身，无作者编辑。附图换成 /photo/1；来源 t.co 换成 https://www.reddit.com/r/virtualreality/s/wNK3JHghM7。
- **official 100→100（+1/−1 cap）：** RokidGlobal Christmas Giveaway Rokid AI Glasses Style 2132128421249728830。丢掉最旧 1 条：XREAL_Global 2125800881421697049 “A better view shouldn’t mean taking your eyes off the patient.”。lastBuildDate 更新为 Sun, 13 Dec 2026 16:03:33 GMT。
- **media-kol 100→100（+1/−1 cap）：** nathie VR 尚未主流评论 2132110824483275119（合成自回复 Source 2132111252730130858）。丢掉最旧 1 条：SadlyItsBradley 2125173193891856768 “I’m recording a YouTube video for a new series that I’ve been envisioning for months”。lastBuildDate 更新为 Sun, 13 Dec 2026 16:03:33 GMT。
- top guid 抽查：official 现为 RokidGlobal 2132128421249728830 / BeatSaber 2131828956982620399 / PICOXR_Dev 2131616171640430911；media-kol 现为 nathie 2132110824483275119 / Dilmerv 2131486734743400515 / Dilmerv 2131470544415637834。
- 上一有变更档：2026-12-13 08:00 BJT official +1（02a0ef0）。

## 上一轮有记录：2026-12-13 08:00 BJT

- 预检 18 账号；最新 id 高于上一轮（00:00 BJT 2026-12-13）watermark 且本轮已拉时间线：BeatSaber、nathie、Dilmerv。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、ARealityEvent、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。（20:00 BJT 与 00:00 BJT 2026-12-13 两轮无内容变化，未提交，STATUS 未单独记录。）
- BeatSaber most_recent 2131456543983841503 → 2131828956982620399。since_id 后原创 1 条：2131828956982620399（2026-12-12T19:10:05.000Z）“Our mappers are the true rockstars behind these heavy hitters! ⭐”，Beat Saber 谱面作者，VR 游戏内容，初筛留下。会话内回复均来自他人，无自回复。edit_history 仅自身，无作者编辑。三张附图的 t.co 按惯例换成 /photo/1。
- nathie most_recent 2131770427869638979 → 2131872699777728890。该最新 id 是回复 @levine（“Wait...”），回复别人不收。since_id 后 exclude 结果仅已判定的 Bioshock 非 XR 帖及其自回复，以及已合成的 HoloLens 自回复，无新原创，入库 0。
- Dilmerv most_recent 2131573835866788240 → 2131884296923418707。since_id 后共 3 条新帖：转发自己的 2131470544415637834（2131884296923418707）、转发自己的 2131486734743400515（2131865620392132867）、回复 @danieloquelis（2131805914365587599），无原创；exclude=replies,retweets 后 result_count 0，入库 0。
- **official 100→100（+1/−1 cap）：** BeatSaber mappers 2131828956982620399。丢掉最旧 1 条：BigscreenVR 2125772610130829398 “Our Black Friday sale isn't the only cool announcement this week.”。lastBuildDate 更新为 Sun, 13 Dec 2026 00:04:57 GMT。
- **media-kol 100 不变**，lastBuildDate 仍为 Sat, 12 Dec 2026 00:14:05 GMT。
- top guid 抽查：official 现为 BeatSaber 2131828956982620399 / PICOXR_Dev 2131616171640430911 / MetaVRDevs 2131547340578459723；media-kol 现为 Dilmerv 2131486734743400515 / Dilmerv 2131470544415637834 / Dilmerv 2131419274761670951。
- 上一有变更档：2026-12-12 16:00 BJT official +1（fc25bee）。

## 上一轮有记录：2026-12-12 16:00 BJT

- 预检 18 账号；最新 id 高于上一轮（12:00 BJT 2026-12-12）watermark 且本轮已拉时间线：PICOXR_Dev。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、BeatSaber、ARealityEvent、nathie、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- PICOXR_Dev most_recent 2130500321889972729 → 2131616171640430911。since_id 后原创 1 条：2131616171640430911（2026-12-12T05:04:33.000Z）“Cool vid fr!  Appreciate your support! 🔥”，引用 @iBrews 的 #PICOSpaceProgram 开发者竞赛介绍帖，PICO XR 开发者活动，初筛留下。引用帖正文附在条目末尾（引用 @iBrews：）。会话内无回复，无自回复。edit_history 仅自身，无作者编辑。devpost t.co 换成真实地址；引用链接换成 https://x.com/iBrews/status/2131042375946391763；被引帖视频换成 /video/1。
- **official 100→100（+1/−1 cap）：** PICOXR_Dev 引用 @iBrews PICO Space Program 2131616171640430911。丢掉最旧 1 条：VRChat 2125711956757655999 “Gift VRC+ or store items to unlock rewards, hit community goals, and earn bonus VRChat Credits!”。lastBuildDate 更新为 Sat, 12 Dec 2026 08:02:51 GMT。
- **media-kol 100 不变**，lastBuildDate 仍为 Sat, 12 Dec 2026 00:14:05 GMT。
- top guid 抽查：official 现为 PICOXR_Dev 2131616171640430911 / MetaVRDevs 2131547340578459723 / VRChat 2131535754262388739；media-kol 现为 Dilmerv 2131486734743400515 / Dilmerv 2131470544415637834 / Dilmerv 2131419274761670951。
- 上一有变更档：2026-12-12 12:00 BJT official +1（30d1a7f）。

## 更早有记录：2026-12-12 12:00 BJT

- 预检 18 账号；最新 id 高于上一轮（08:00 BJT 2026-12-12）watermark 且本轮已拉时间线：MetaVRDevs、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- MetaVRDevs most_recent 2131492118912958873 → 2131547347666755845。since_id 后原创串帖 1 条：根帖 2131547340578459723（2026-12-12T00:31:02.000Z）“🏆 The Meta VR Start Developer Competition 2026 winners are in!”，Meta VR Start Developer Competition 2026 获奖名单，XR 开发者竞赛/活动，初筛留下。自回复 2/ 2131547342482669773、3/ 2131547344244244493、4/ 2131547346081321090、5/ 2131547347666755845 合成进该条。五条 edit_history 仅自身，无作者编辑。bit.ly 换成 developers.meta.com 与 devpost.com 真实地址；根帖视频换成 /video/1。
- nathie most_recent 2131511410446549284 → 2131559993304293824。该最新 id 是回复 @HNNightmares（“Yes please!!!”），回复别人不收。since_id 后无新原创（exclude 结果仅已判定的 Bioshock 非 XR 帖及其自回复，以及已合成的 HoloLens 自回复），入库 0。
- Dilmerv most_recent 2131536288218268007 → 2131573835866788240。since_id 后共 4 条：回复别人 3 条（2131573835866788240 回复 @IshiyamaTokina、2131543894349304124 回复 @dannyaroslavski、2131543790687047981 回复 @Aidan_Wolf），转发 @MetaforDevs 1 条（2131562048425255171，Meta VR Start Developer Competition 2026 winners），无原创，入库 0。
- SadlyItsBradley most_recent 2131174758461079988 → 2131543854197490003。该最新 id 是转发 @Yeove_ 回复他的 Blender VR 视口帖，纯转发不收；exclude=replies,retweets 后 result_count 0，入库 0。
- **official 100→100（+1/−1 cap）：** MetaVRDevs Meta VR Start Developer Competition 2026 获奖名单 2131547340578459723（合成自回复 2/–5/）。丢掉最旧 1 条：MetaVR_Official 2125674090594029966 “Courtside seats that fit in your carry on.”。lastBuildDate 更新为 Sat, 12 Dec 2026 04:06:01 GMT。
- **media-kol 100 不变**，lastBuildDate 仍为 Sat, 12 Dec 2026 00:14:05 GMT。
- top guid 抽查：official 现为 MetaVRDevs 2131547340578459723 / VRChat 2131535754262388739 / MetaVR_Official 2131502459042574712；media-kol 现为 Dilmerv 2131486734743400515 / Dilmerv 2131470544415637834 / Dilmerv 2131419274761670951。
- 上一有变更档：2026-12-12 08:00 BJT official +9、media-kol +2（01d79f4）。

## 再早有记录：2026-12-12 08:00 BJT

- 预检 18 账号；最新 id 高于上一轮（00:00 BJT 2026-12-12）watermark 且本轮已拉时间线：MetaVR_Official、MetaVRDevs、getVITURE、VRChat、BeatSaber、nathie、Dilmerv。equal-watermark 跳过：PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、pimaxofficial、Play_for_dream、magicleap、ARealityEvent、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- MetaVR_Official most_recent 2131080290139529641 → 2131502459042574712。since_id 后原创 1 条：2131502459042574712（2026-12-11T21:32:42.000Z）“HBO Max is now on Meta Quest! 🍿”，HBO Max 登陆 Meta Quest，XR 应用内容，初筛留下。会话内回复均来自他人，无自回复。edit_history 仅自身。附图 t.co 换成 /photo/1。
- MetaVRDevs most_recent 2131155638806028411 → 2131492118912958873。since_id 后共 8 条。原创 2 条：2131491711713231200（2026-12-11T20:49:59.000Z）“December VR updates 🎁”，十二月 VR SDK 更新串帖，自回复 2/ 2131491802192773292、3/ 2131491927564660769、4/ 2131492049971269654、5/ 2131492118912958873 合成进该条，初筛留下；2131459255769387444（2026-12-11T18:41:01.000Z）“Thanks for building with us at @droidconLondon 2026!”，droidcon London 上的 Meta VR / Android 空间应用开发工具，初筛留下，附图换成 /photo/1。其余为转发 Dilmerv 2 条（2131486422599336434、2131458145432244289），不收。两条 edit_history 仅自身。bit.ly 换成 developers.meta.com 真实地址。
- getVITURE most_recent 2131213595497447525 → 2131506836150870118。since_id 后共 11 条。原创 3 条，均留下：2131486438760018228（2026-12-11T20:29:02.000Z）“The official Cyberpunk: @edgerunners 2 XR/AR glasses, unboxed. ⚡”，Luma Cyber Ultra 开箱，XR/AR 眼镜；该帖 edit_history 为 2131483659999842684 → 2131486438760018228，前一版本不在 feed 中，按当前版本收录，链接换成 https://cyberpunk.viture.com，视频换成 /video/1。2131468560295743680（2026-12-11T19:18:00.000Z）“THE BLADE WINS. THE BEAST AWAKENS. ⚔️”，Phantom Beast XR/AR 眼镜，链接换成 https://viture.com/phantombeast，视频换成 /video/1。2131433373210120352（2026-12-11T16:58:10.000Z）“Meet the Next Big Leap at CES 2027. 👀”，VITURE CES 2027 展位预告，XR 展会，链接换成 https://viture.us/TheNextBigLeap，附图换成 /photo/1。其余 8 条均为回复别人，不收。会话内作者回复都是回复他人，不合成。
- VRChat most_recent 2131071784569213380 → 2131535754262388739。since_id 后原创 2 条，均留下：2131535754262388739（2026-12-11T23:45:00.000Z）“Reminder: you can watch free Hatsune Miku performances on VRChat in 15 minutes! #HatsuneMikuYOZORA”，VRChat 内初音未来演出，VR 内容；2131469064165818369（2026-12-11T19:20:00.000Z）“AI continues to be a hotly debated topic around VRChat.”，VRChat 平台 AI 政策说明，属 VRChat 平台动态，初筛留下。两条会话内无自回复，edit_history 仅自身。附图换成 /photo/1；演出链接换成 https://www.discovervr.chat/miku/playback/。
- BeatSaber most_recent 2131416619960152330 → 2131456543983841503。since_id 后原创 1 条：2131456543983841503（2026-12-11T18:30:15.000Z）“How To Build A Stage for the Heaviest Songs in Beat Saber”，Beat Saber 舞台，VR 游戏内容，初筛留下。会话内回复均来自他人。视频换成 /video/1。
- nathie most_recent 2131403686400360789 → 2131511410446549284。since_id 后共 6 条，全部是回复（含对自己 Bioshock 帖 2131403686400360789 的自回复 2131439488891244757，该根帖上轮已判定非 XR 未入库），无新原创，入库 0。
- Dilmerv most_recent 2131419274761670951 → 2131536288218268007。since_id 后共 8 条。原创 2 条，均留下：2131486734743400515（2026-12-11T20:30:13.000Z）与 @ValemVR 一起做 Meta VR Start Developer Competition 获奖公布；2131470544415637834（2026-12-11T19:25:53.000Z）“What an incredible way to wrap up the Meta VR Start Developer Competition 2026! 🏆🚀”。两条都是 Meta VR 开发者竞赛，初筛留下。会话内作者回复都是回复他人，不合成。edit_history 仅自身。附图换成 /photo/1，视频换成 /video/1。其余为转发 3 条（2131476889848205467 转发 @ValemVR、2131464558351200365 转发自己的 2131419274761670951、2131455405809438866 转发 @ValemVR）和回复别人 3 条，不收。
- **official 100→100（+9/−9 cap）：** VRChat 初音未来演出提醒 2131535754262388739；MetaVR_Official HBO Max 登陆 Meta Quest 2131502459042574712；MetaVRDevs December VR updates 2131491711713231200（合成自回复 2/–5/）；getVITURE Cyberpunk XR/AR 眼镜开箱 2131486438760018228；VRChat AI 政策说明 2131469064165818369；getVITURE Phantom Beast XR/AR 眼镜 2131468560295743680；MetaVRDevs droidcon London 2026 2131459255769387444；BeatSaber 舞台搭建 2131456543983841503；getVITURE CES 2027 预告 2131433373210120352。丢掉最旧 9 条：BeatSaber 2125641068486041632、PICOXR 2125620683614892490、pimaxofficial 2125605552701227050、XREAL_Global 2125591084340261323、getVITURE 2125590821437112463、XREAL_Global 2125579410753679425、PICOXR_Dev 2125542244900032734、XREAL_Global 2125535085260853389、XREAL_Global 2125520767677014018。lastBuildDate 更新为 Sat, 12 Dec 2026 00:14:05 GMT。
- **media-kol 100→100（+2/−2 cap）：** Dilmerv 与 ValemVR 获奖公布 2131486734743400515；Dilmerv 竞赛收官感谢 2131470544415637834。丢掉最旧 2 条：Dilmerv 2125010915313827884、SadlyItsBradley 2124960075135779074。lastBuildDate 更新为 Sat, 12 Dec 2026 00:14:05 GMT。
- top guid 抽查：official 现为 VRChat 2131535754262388739 / MetaVR_Official 2131502459042574712 / MetaVRDevs 2131491711713231200；media-kol 现为 Dilmerv 2131486734743400515 / Dilmerv 2131470544415637834 / Dilmerv 2131419274761670951。
- 上一有变更档：2026-12-12 00:00 BJT media-kol +1（f450f2c）。

## 上一轮有记录：2026-12-12 00:00 BJT

- 预检 18 账号；最新 id 高于上一轮（20:00 BJT 2026-12-11）watermark 且本轮已拉时间线：BeatSaber、nathie、Dilmerv。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、ARealityEvent、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- BeatSaber most_recent 2131345717931184204 → 2131416619960152330。since_id 后共 3 条：回复 @codethewulf 2 条（2131416619960152330、2131392107977802070），转发 @codethewulf 2131144228864753841 1 条（2131392135811215836），无原创，入库 0。
- nathie most_recent 2131197938693026055 → 2131403686400360789。since_id 后原创 1 条：2131403686400360789（2026-12-11T15:00:13.000Z）“I might have taken my love for Bioshock a little too far.”，视频为 Bioshock 实体雕像/收藏展示，非 XR，丢弃。入库 0。
- Dilmerv most_recent 2131257742518284636 → 2131419274761670951。since_id 后共 4 条。原创 1 条：2131419274761670951（2026-12-11T16:02:09.000Z）“📣 It’s almost time! 🏆🚀”，Meta VR Start Developer Competition 2026 获奖公布直播预告，Meta VR Glasses / Quest 开发者竞赛，初筛留下。会话内无自回复。edit_history 仅自身，无作者编辑。t.co 换成 https://www.youtube.com/live/1fAgPmChcwY。其余为转发 2 条（2131417508838342968 转发 @tevfikufuk、2131399007041892781 转发自己的 2131215398972649980）和回复 @iamabdull_h 1 条（2131398818424098904），不收。
- **official 100 不变**，lastBuildDate 仍为 Fri, 11 Dec 2026 12:05:48 GMT。
- **media-kol 100→100（+1/−1 cap）：** Dilmerv Meta VR Start Developer Competition 2026 获奖公布直播预告 2131419274761670951。丢掉最旧 1 条：Dilmerv 2124883095727767763 “I’m working on two exciting things this week!”。lastBuildDate 更新为 Fri, 11 Dec 2026 16:08:21 GMT。
- top guid 抽查：official 现为 pimaxofficial 2131301231654023438 / MetaVRDevs 2131155638806028411 / MetaVR_Official 2131080290139529641；media-kol 现为 Dilmerv 2131419274761670951 / Dilmerv 2131215398972649980 / SadlyItsBradley 2131170549414105256。
- 上一有变更档：2026-12-11 20:00 BJT official +1（44249e0）。

## 更早有记录：2026-12-11 20:00 BJT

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

下一例行节点（北京时间）：2026-12-14 **08:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
