# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-09 20:11 PST（例行 12:00 BJT 2026-12-10）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Thu, 10 Dec 2026 00:11:17 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Thu, 10 Dec 2026 04:10:40 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-10 12:00 BJT

- 预检 18 账号；最新 id 高于上一轮（08:00 BJT 2026-12-10）watermark 且本轮已拉时间线：RokidGlobal、Dilmerv、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、BeatSaber、ARealityEvent、nathie。无 most_recent 低于 watermark，未做删帖核对。
- RokidGlobal most_recent 2130679109135327409 → 2130866009859088858。since_id 后（含回复/转发）2 条均为回复别人（2130866009859088858 回复 @DutchMartin、2130860994507501858 回复 @HamakosSupay），exclude replies+retweets 后 result_count 0，不收。
- Dilmerv most_recent 2130784227511980221 → 2130854687524143249。该最新 id 是回复 @rpnickson。since_id 后（含回复/转发）6 条均为回复或转发（含转发自己的 2130423335813357715、转发 @ValemVR），exclude replies+retweets 后 result_count 0，不收。
- SadlyItsBradley most_recent 2130793719355843057 → 2130872843898667290。since_id 后原创 1 条：2130872843898667290（2026-12-10T03:50:50.000Z）“Working on a very strange project that connects my headset’s SLAM space to my robot vacuum/mop’ LiDAR mapping and live state..”，把自己头显的 SLAM 空间与扫地机器人 LiDAR 建图和实时状态连起来的项目，涉及头显空间定位，XR 初筛留下。edit_history 仅自身，无作者编辑。视频 t.co 换成 /video/1。标题按 120 字截断。
- **official 100 不变**，lastBuildDate 仍为 Thu, 10 Dec 2026 00:11:17 GMT。
- **media-kol 100→100（+1/−1 cap）：** SadlyItsBradley 头显 SLAM × 扫地机器人 LiDAR 项目 2130872843898667290。丢掉最旧 1 条：Dilmerv 2124340557078032645 “One thing I keep thinking about with Meta VR Glasses is how much the form factor could change the experiences we build.”
- top guid 抽查：official 现为 MetaVRDevs 2130739696011776405 / BeatSaber 2130717674934046900 / BigscreenVR 2130709559811383711；media-kol 现为 SadlyItsBradley 2130872843898667290 / Dilmerv 2130780236879163584 / SadlyItsBradley 2130756065830596821。
- 上一有变更档：2026-12-10 08:00 BJT official +3、media-kol +5（70edb54）。

## 上一轮有记录：2026-12-10 08:00 BJT

- 预检 18 账号；最新 id 高于上一轮（00:00 BJT 2026-12-10）watermark 且本轮已拉时间线：MetaVRDevs、PICOXR、BigscreenVR、VRChat、BeatSaber、nathie、Dilmerv、SadlyItsBradley。equal-watermark 跳过：MetaVR_Official、PICOXR_Dev、htcvive、XREAL_Global、RokidGlobal、getVITURE、pimaxofficial、Play_for_dream、magicleap、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- MetaVRDevs most_recent 2130433632309551117 → 2130739696011776405。since_id 后原创 1 条：2130739696011776405（2026-12-09T19:01:45.000Z）“Next stop: London 🇬🇧”，Meta VR 的 Android 开发带到 droidcon London，涉及 Meta Quest / Meta VR Glasses，XR 初筛留下。edit_history 仅自身，无作者编辑。正文 5 个 bit.ly 换成 developers.meta.com 真实地址，附图换成 /photo/1。
- PICOXR most_recent 2128473387072950396 → 2130694986413080965。该最新 id 是回复 @Ferhan_XRB，exclude replies+retweets 后 result_count 0，不收。
- BigscreenVR most_recent 2127493170095370391 → 2130720953567264957。该最新 id 是回复 @Juzo_VR（说明抽奖手柄是 Valve Index Knuckles），不收。since_id 后原创 1 条：2130709559811383711（2026-12-09T17:02:00.000Z）“We teamed up with @VRChat to give away the ultimate VRChat headset for Christmas 🎄”，Beyond 2e 圣诞抽奖，XR 设备内容，初筛留下。edit_history 仅自身。gleam 链接换成真实地址，附图换成 /photo/1。
- VRChat most_recent 2130318355387326558 → 2130709647862423571。该最新 id 是转发 @BigscreenVR 的圣诞抽奖，纯转发不收。since_id 后 exclude replies+retweets result_count 0。
- BeatSaber most_recent 2130669267326730715 → 2130727352149663862。该最新 id 是回复 @kirimimoon，不收。since_id 后原创 1 条：2130717674934046900（2026-12-09T17:34:15.000Z）“The full Rock Mixtape 2: Heavy Hitters setlist. 🎸”，Beat Saber 曲包完整歌单，XR 游戏内容，初筛留下。edit_history 仅自身。视频 t.co 换成 /video/1。
- nathie most_recent 2130678987395616848 → 2130812799790247973。该最新 id 是回复 @andrea_fanelli，不收。since_id 后原创 1 条：2130765244255662144（2026-12-09T20:43:16.000Z）只有图片链接、没有文字，按「只有图片或视频、没有文字的帖子」丢弃。
- Dilmerv most_recent 2130431219598803249 → 2130784227511980221。该最新 id 是回复 @laziuskayeXR，不收。since_id 后原创 2 条：2130780236879163584（2026-12-09T21:42:51.000Z）“Muse Code + Unity CLI + Meta VR CLI blog post will be available soon…”，VR/MR 开发博客预告，初筛留下；2130731501419479232（2026-12-09T18:29:11.000Z）“🎉 Today marks 2 years at Meta! 🤯”，入职两周年，但正文写到 VR developer hackathon 获奖公布和 Meta VR Glasses 2027 春，涉及 XR，拿不准偏留。两条 edit_history 仅自身。周年帖附图换成 /photo/1。会话内其余是回复别人，不合成。
- SadlyItsBradley most_recent 2130439108170600868 → 2130793719355843057。该最新 id 是转发 @Griff_ 的 Journey VR，纯转发不收。since_id 后原创 3 条：2130756065830596821（2026-12-09T20:06:48.000Z）“I have a lot of interesting hardware coming to the channel”，提到即将到来的硬件、部分不是头显但对这个媒介的未来重要，拿不准偏留；2130748915423281501（2026-12-09T19:38:23.000Z）“Liminal af”，引用 @satofishi 讲 Apple Vision Pro 极地使用（电池保温、戴手套手势识别），引用帖附后，初筛留下；2130713551631249462（2026-12-09T17:17:52.000Z）“The funny thing is that this has been a thing since the Galaxy XR headset released”，谈 MV-HEVC / Galaxy XR，引用 @Flatpanels 的 YouTube 3D/空间视频报道，初筛留下。三条 edit_history 仅自身。
- **official 100→100（+3/−3 cap）：** MetaVRDevs droidcon London 2130739696011776405；BeatSaber Rock Mixtape 2 完整歌单 2130717674934046900；BigscreenVR × VRChat 圣诞抽奖 2130709559811383711。丢掉最旧 3 条：getVITURE 2124954034205253744 “Introducing VITURE Liquid (Open Beta) 💧”；BigscreenVR 2124941466510463443 “Our Black Friday Sale Starts NOW!”；htcvive 2124921856587124781 “Black Friday starts now. 20% off VIVE Eagle.”
- **media-kol 100→100（+5/−5 cap）：** Dilmerv Muse Code + Unity CLI + Meta VR CLI 博客预告 2130780236879163584；SadlyItsBradley 硬件预告 2130756065830596821；SadlyItsBradley Liminal af 引用 satofishi Vision Pro 2130748915423281501；Dilmerv 入职 Meta 两周年 2130731501419479232；SadlyItsBradley Galaxy XR / MV-HEVC 引用 Flatpanels 2130713551631249462。丢掉最旧 5 条：Dilmerv 2124300999653233099 “With Hand Skate, I’ve spent a lot of time experimenting with gestures…”；nathie 2124257333731786887 “This Zelda: Ocarina of Time VR mod looks absolutely insane.”；Dilmerv 2124239952581919229 “XR devs, here’s a small test worth trying with your next demo! 👇”；nathie 2124151464733835739 “People already got a sneak peek at a potential first-person VR mod without even knowing it.”；Dilmerv 2124094675485364351 “I’ve been discovering so many interesting projects from devs participating in the Meta VR Start Developer Competition!”
- top guid 抽查：official 现为 MetaVRDevs 2130739696011776405 / BeatSaber 2130717674934046900 / BigscreenVR 2130709559811383711；media-kol 现为 Dilmerv 2130780236879163584 / SadlyItsBradley 2130756065830596821 / SadlyItsBradley 2130748915423281501。
- 上一有变更档：2026-12-10 00:00 BJT official +2、media-kol +1（c8e4283）。

## 更早有记录：2026-12-10 00:00 BJT

- 预检 18 账号；最新 id 高于上一轮（20:00 BJT 2026-12-09）watermark 且本轮已拉时间线：RokidGlobal、BeatSaber、nathie。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、PICOXR_Dev、htcvive、BigscreenVR、XREAL_Global、getVITURE、pimaxofficial、Play_for_dream、magicleap、VRChat、ARealityEvent、Dilmerv、SadlyItsBradley。无 most_recent 低于 watermark，未做删帖核对。
- RokidGlobal most_recent 2130239908870869490 → 2130679109135327409。since_id 后原创 1 条：2130679109135327409（2026-12-09T15:01:00.000Z）“Rokid Color is coming soon to Kickstarter. 🌈”，全彩显示 AI 眼镜即将上 Kickstarter，XR 初筛留下。edit_history 仅自身，无作者编辑。t.co 换成商店页真实地址，附图换成 /photo/1。
- BeatSaber most_recent 2129994410825830764 → 2130669267326730715。该最新 id 是转发 @MetaQuestJapan 的 Rock Mixtape 2，纯转发不收。since_id 后原创 1 条：2130664968945074384（2026-12-09T14:04:49.000Z）“Are you ready to ⚡ROCK⚡ - Part Two?!”，Beat Saber Rock Mixtape 2: Heavy Hitters 已上线，XR 游戏内容，初筛留下。edit_history 仅自身。正文 “Buy now” 的 t.co 换成 https://linktr.ee/beatsaber，并附视频 /video/1。
- nathie most_recent 2130384775060058593 → 2130678987395616848。since_id 后共 3 条：2 条是回复别人（2130659091622003198、2130656206771646857），不收；原创 1 条 2130678987395616848（2026-12-09T15:00:31.000Z）“Pretty surreal to hear from employees at Meta Lab stores that they use my smart glasses videos…”，讲 Meta Lab 门店用其智能眼镜视频培训员工并推荐给顾客，涉及 smart glasses，拿不准偏留。edit_history 仅自身。
- **official 100→100（+2/−2 cap）：** RokidGlobal Rokid Color Kickstarter 2130679109135327409；BeatSaber Rock Mixtape 2 已上线 2130664968945074384。丢掉最旧 2 条：MetaVRDevs 2124919669169754306 “What changes in VR development when eyes and hands become the primary input? 👀”；magicleap 2124905061793030381 “A waveguide may meet specifications, but a supplier’s expertise, process, and reliability are also crucial to producing”。
- **media-kol 100→100（+1/−1 cap）：** nathie Meta Lab smart glasses 2130678987395616848。丢掉最旧 1 条：nathie 2123945466383753670 “You agree?”。
- top guid 抽查：official 现为 RokidGlobal 2130679109135327409 / BeatSaber 2130664968945074384 / PICOXR_Dev 2130500321889972729；media-kol 现为 nathie 2130678987395616848 / Dilmerv 2130423335813357715 / Dilmerv 2130365827392385098。
- 上一有变更档：2026-12-09 12:00 BJT official +1（d3125a6）。其后 16:00、20:00 BJT 2026-12-09 无内容变化，未 commit。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-10 **16:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
