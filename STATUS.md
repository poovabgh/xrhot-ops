# STATUS — XRHOT X 采集状态

最后在本文件手工更新：2026-12-06 00:07 PST（例行 16:00 BJT 2026-12-06）。

## 订阅现状

| Feed | Items | lastBuildDate (GMT) | Raw URL |
|------|------:|---------------------|---------|
| x-official.xml | 100 | Sun, 06 Dec 2026 08:07:22 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml |
| x-media-kol.xml | 100 | Sun, 06 Dec 2026 08:07:22 GMT | https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml |

核对命令：

```bash
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-official.xml | grep -c '<item>'
curl -sL https://raw.githubusercontent.com/poovabgh/xrhot-ops/main/feeds/x-media-kol.xml | grep -c '<item>'
```

## 本轮：2026-12-06 16:00 BJT

- 预检 18 账号；最新 id 高于 watermark 且本轮已拉时间线：PICOXR_Dev、SadlyItsBradley。与上一轮（12:00 BJT 2026-12-06）most_recent 相同、未重拉：BigscreenVR（仍为自回复 2127493170095370391 store link）、XREAL_Global（仍为转发 @ChewbacaTeam 2128432642219819400）、RokidGlobal（仍为自回复 2128314713671131138，根帖已入库 AI glasses moment 2128142145504661910）、VRChat（仍为 Vket 2026 Winter 自回复 2129021842446766390，已合成入库）、nathie（仍为自回复 2129308246607274144，已合成入库）、Dilmerv（仍为对 @_JoshuaTimothy / @Muse 的回复 2129146950603915403）。equal-watermark 跳过：MetaVR_Official、MetaVRDevs、PICOXR、htcvive、getVITURE、pimaxofficial、Play_for_dream、magicleap、BeatSaber、ARealityEvent。无 most_recent 低于 watermark，未做删帖核对。
- PICOXR_Dev most_recent 2129463837795717125 为引用帖。已拉时间线（since_id 2128391487230779867，exclude replies+retweets 后 result_count 1）。入库 1 条：Mind-blowing project 🤯，引用 @xbh_artist 在 PICO Space Pro 上用 Astra / PICO CLI 做的 3D Gaussian splats 与手势交互项目。
- SadlyItsBradley most_recent 2129431248510861680 为引用自己已入库根帖 2128918561523687730（Forked Blender Spatial Preview）的原创引用帖（配图）。已拉时间线（since_id 2129023096208195756，exclude replies+retweets 后 result_count 1）。入库 1 条：We testing the funny/heavy scenes to squash all the bugs。
- **official 100→100（+1/−1 cap）：** PICOXR_Dev Atlas/PICO Space Pro quote 2129463837795717125。丢掉最旧 1 条：RokidGlobal 2124155883684859968 Family wanted the TV tonight。
- **media-kol 100→100（+1/−1 cap）：** SadlyItsBradley scene bug-testing quote 2129431248510861680。丢掉最旧 1 条：Dilmerv 2123512111540080852 Finally back home after Tokyo。
- top guid 抽查均在（official 现为 PICOXR_Dev 2129463837795717125 / VRChat Vket 2026 Winter 2129021840655839497 / MetaVR_Official Georgia vs. Texas 8K VR 2129003242264891708 / getVITURE GTA 6 quote 2128985840114454989）；media-kol 现为 SadlyItsBradley 2129431248510861680 / nathie MGS VR 2129304878388216009 / nathie Kojima VR mod 2129204642844492234 / SadlyItsBradley OpenVR SDK 2129023096208195756）。
- 上一有变更档：2026-12-06 08:00 BJT media-kol +1（86a9118）。

## 定时更新

| 项 | 状态 |
|----|------|
| 规范 | Asia/Shanghai 每日 **08:00、12:00、16:00、20:00、00:00（24:00）** 共五次（整点），每周七天；有变化才 commit |
| 调度机制 | **Grok Bot routine** 按上述时刻唤醒；**只更新 RSS，有变化也不主动通知用户** |
| 旧规范「每 30 分钟」 | **已废止** |
| 省 token | 见 `scripts/cheap_check_plan.md` |

下一例行节点（北京时间）：2026-12-06 **20:00**。

## 待办

- [ ] 可选：实现 `refresh_feeds.py` 自动化合并
