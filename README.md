# 贴吧静净 (TiebaQuiet)

基于 [libxposed API 102](https://repo.maven.apache.org/maven2/io/github/libxposed/) 的 LSPosed 模块，为百度贴吧（`com.baidu.tieba`）提供去广告、界面精简、功能增强与隐私保护。

- 模块版本：**0.3.13**（versionCode 19）
- 目标版本：百度贴吧 **22.15.5.0**（versionCode 370083072）
- 包名：`io.github.yigenhuobah.tiebaquiet`
- 运行环境：LSPosed 2.1+ / Vector 2.2+（Zygisk），API 102
- 主平台：[CodeFloe](https://codefloe.com/quiet-tools/tiebaquiet) ｜ 项目主页：[quiet-tools.codefloe.page](https://quiet-tools.codefloe.page/) ｜ 反馈：[Issues](https://codefloe.com/quiet-tools/tiebaquiet/issues/new) ｜ 通知：[Telegram](https://t.me/yigenhuobah)

更新日志见 [CHANGELOG.md](CHANGELOG.md)。

> 源码、Issues 与 Releases 已迁移到 CodeFloe；GitHub 官方 Xposed 镜像保留旧版本，恢复后同步。


## 功能

设置页按用途分组，顺序固定 **AD 广告净化 → UI 界面精简 → PV 隐私保护 → EN 功能增强**。编号用于文档、日志与诊断页；remote prefs 键保持不变。

### AD 广告净化（默认开）

| 编号 | 功能 | 说明 |
|---|---|---|
| AD-01 | 无开屏广告 | 复用官方禁开屏开关，启动不再加载广告 |
| AD-02 | 广告请求源头掐断 | FunAd/Nad/getFeedAd 三类广告请求不再发出 |
| AD-03 | 信息流广告卡 | 过滤首页/吧内/评论列表中的广告与推广卡片 |
| AD-04 | 吧页推广卡 | 过滤吧页面解析出的推广/活动卡片 |
| AD-05 | 直播卡过滤 | 信息流中不再展示“直播中/开播”卡片 |
| AD-06 | 实时热点卡过滤 | 信息流中不再展示“实时热点”卡片 |
| AD-07 | 悬浮广告 | 隐藏首页与帖子页的悬浮广告浮标 |
| AD-08 | 营销与活动弹窗 | 关闭云端下发的活动、签到、营销类弹窗 |
| AD-09 | 推荐吧卡 | 不展示“推荐吧/常逛吧”推广卡片 |
| AD-10 | 彩蛋广告 | 关闭节日彩蛋类广告弹层 |

### UI 界面精简（默认开）

| 编号 | 功能 | 说明 |
|---|---|---|
| UI-01 | 底部 Tab 红点 | 隐藏底部导航的红点与角标 |
| UI-02 | 更新弹窗 | 拦截“发现新版本”强制更新弹窗 |
| UI-03 | 个人中心精简 | 隐藏“我的”页的会员横幅、钱包、任务赚贴贝与游戏专区 |
| UI-04 | 底栏小卖部 | 隐藏底部“小卖部”Tab，并恢复原底栏发布按钮 |

### PV 隐私保护（默认关）

| 编号 | 功能 | 说明 |
|---|---|---|
| PV-01 | 剪贴板保护 | 贴吧不再读取剪贴板内容（口令/图片口令失效） |
| PV-02 | 个性化广告强制关闭 | 忽略设置项，始终按“关闭个性化广告”运行 |
| PV-03 | 保活服务拦截 | 阻止 ALa 保活服务启动，减少后台驻留 |

### EN 功能增强（默认关）

| 编号 | 功能 | 说明 |
|---|---|---|
| EN-01 | 频道栏默认关注 | 把“关注”频道排到首页频道栏第一位 |
| EN-02 | 强制夜间模式 | 固定使用夜间皮肤（4） |
| EN-03 | 只看楼主 | 帖子页请求始终按只看楼主过滤 |
| EN-04 | 楼层倒序 | 帖子楼层按倒序加载 |
| EN-05 | 图片去水印 | 图片加载不再附加用户名/吧名水印 |
| EN-06 | 原图入口常显 | 图片查看器始终显示“查看原图”入口 |
| EN-07 | 视频直链复制 | 播放视频时自动复制直链到剪贴板 |
| EN-08 | 一键签到 | 设置页按钮触发贴吧自带的全部吧签到 |

默认值只影响新安装；已保存的开关不会被覆盖。旧版本写在 `features` 分组中的配置会继续读取，并在首次绑定后一次性迁移到 `config` 分组；新版本只写 `config`，不再双写旧分组。旧分组保留一个版本供降级回滚，读取顺序为 `config` → `features` → 默认值。

## 设置页状态

顶部状态卡有四种状态，用 `getScope()` + `getRunningTargets()` 判断：

- **正在连接框架…**：service 尚未绑定（绑定后自动刷新）
- **未激活**：已连接框架，但作用域没勾选百度贴吧
- **框架已连接**：作用域已勾选，但贴吧进程当前未注入（启动贴吧后生效）
- **已激活**：贴吧进程已注入，显示框架 API 版本

异常横幅只在两种情况下出现：贴吧版本不在已适配清单中，或已启用且明确失败的功能数 ≥ 2。框架未绑定时开关置灰，避免“改了没用”。设置页末尾提供「恢复默认」：二次确认后写入全部默认值、清理旧 group 键并回读校验，失败会明确提示。

## 诊断与关于

- **诊断页**：逐功能显示 `编号 标题` 与 `registered · hit N · skip 原因`；无数据显示 `—`。页首显示刷新时间，页尾可刷新或复制全部诊断信息。诊断数据只来自目标进程回传，不包含用户内容。
- **关于页**：模块版本、目标应用与适配版本、源码地址、四模块互链、免责声明与 MIT 许可证。

## 安装

1. 从 [Releases](https://codefloe.com/quiet-tools/tiebaquiet/releases) 下载最新 APK 安装。
2. 在 LSPosed 管理器中启用「贴吧静净」，作用域勾选「百度贴吧」。
3. 强制停止并重新打开贴吧。

要求：LSPosed 2.1+ / Vector 2.2+（Zygisk），libxposed API 102；百度贴吧 22.14.1.0 / 22.15.1.1 / 22.15.5.0。

## 构建

要求：JDK 21、Android SDK Platform 37（libxposed 102 的 aar 要求 `compileSdk 37`）。

```bash
./gradlew :app:assembleDebug
```

产物：`app/build/outputs/apk/debug/app-debug.apk`；release 产物为 `app/build/outputs/apk/release/tiebaquiet-<versionName>.apk`（需在仓库根提供 `keystore.properties` 与签名文件，缺失时 release 构建直接失败）。

完整验证：

```bash
./gradlew :app:testDebugUnitTest :app:lintDebug :app:assembleRelease --no-daemon
```

当前共 **530 个 JVM 单测**（`app/src/test`），CI 在 push 到 main 和 PR 时运行单测与 lint。

本地预检：`bash tools/preflight.sh`；锚点体检：`bash tools/check-mounts.sh --apk <贴吧apk>`（缺省自动探测；无 DexSQL 时进入降级模式、只校验锚点表完整性并以 2 退出；确需放行时显式加 `--allow-degraded`）。

## 架构

全部为 Java 17 + XML + Material 3，不使用 Kotlin/Compose。

- `TiebaQuietModule`：libxposed 入口，仅注入贴吧主进程；安装完成后启动诊断回传。
- `Feature` / `FeatureRegistry`：25 个功能的编号、remote key、文案、默认值、分组与安装器。
- `anchor/AnchorTable`：读取打包进 APK 的 `anchors.json`（63 个基线方法/字段锚点 + 13 个基线类锚点，另含 `22.15.1.1` 的 25 个方法变体与 4 个类变体、`22.15.5.0` 的 21 个方法变体与 6 个类变体），按宿主版本选择 profile 后反射校验类/方法是否存在；缺失时只禁用对应功能，版本不匹配只告警不阻断。
- `FeatureAnchors` / `ProfileAvailability`：`feature_anchors.json` 声明每个功能依赖的 mount id（多个功能可共享同一 mount）；设置页据此把当前宿主版本缺少挂载点的功能置灰，并在选版未命中时显示未适配横幅。`ProfileAvailability` 已上收到 core-android，模块只保留 `Feature.requiredAnchors()` 投影。
- `feature/phase1|2|3`：各功能的 hook 安装器；`CardFilter` / `FeedCardSweeper` 为信息流过滤公共逻辑。
- `feature/BdWrapperMembers` + `bd_wrapper_candidates.json`：BdRecyclerAdapter/BdRecyclerView 的成员规格。22.15.1.1 与 22.15.5.0 已用真实 APK 的 dexsql 核对（`getWrappedAdapter()` → `L()` → 字段 `c`；`getHeaderViewsCount()` → `K()` → `pf.i()`），并以 `@22.15.1.1` variant-only 锚点收编进 `anchors.json`（`22.15.5.0` 经 `base` 继承）；运行时经 `AnchorTable` 解析。22.14.1.0 仍无本仓可用的 dex 证据，继续按 22.12 候选名 duck-typing 并输出诊断。`bd_wrapper_candidates.json` 只是文档化副本，不是运行时输入。
- `Config` / `ConfigStore` / `ConfigMigration`：目标进程读、模块 App 写；新写入只写 `config`，首次绑定后按 feature 一次性迁移旧 `features` 值（durable `config_migration_v1` 标记），读取按 `config` → `features` → 默认值兜底一个版本。
- `ServiceBridge`：XposedService 绑定、占位 binder 过滤与 remote prefs 获取。
- `HookState` / `hooks/Report` / `StatusProvider`：目标进程每 3 秒检查注册/命中/跳过状态，内容变化才回传、不变时每 5 分钟心跳；模块 App 侧校验 UID 后同步 `commit()` 落盘，并按会话标识、10 分钟 TTL 与 critical 标记供诊断页和失败横幅读取。
- `tools/gen_anchors.py`：构建期用 [DexSQL](https://github.com/LSPosed/dexsql-release) 校验所选 profile 的锚点，并生成 `AnchorKeys.java` / `FeatureAnchors.java`；`anchors.json` 是唯一事实来源。

贴吧更新后：先更新 `anchors.json` 的变体与 profile，再跑：

```bash
python tools/gen_anchors.py --apk <新版本apk> --version <新versionCode>
python tools/gen_anchors.py --apk <新版本apk> --version <新versionCode> --check
```

锚点未命中的功能会在日志中标记为 skipped，其余功能继续工作。

## 兼容性与风险

多版本锚点表：`anchors.json` 的 `profiles` 声明已适配版本，每个 profile 只增量挂载发生变化的锚点；运行时按宿主 versionCode 精确选版，未收录版本回退最新 profile（fail-open，日志 WARN）。

<!-- BEGIN:VERSION_MATRIX -->
| 宿主版本 | versionCode | 状态 | 可用功能数 | 缺失功能 |
| --- | --- | --- | --- | --- |
| 22.14.1.0 | 370016512 | 冻结 | 25 | — |
| 22.15.1.1 | 370082053 | 冻结 | 25 | — |
| 22.15.5.0 | 370083072 | 最新 | 25 | — |
<!-- END:VERSION_MATRIX -->

| 宿主版本 | 状态 | 说明 |
|---|---|---|
| 22.15.5.0（370083072） | 已适配（最新） | 21 个方法锚点（18 核心 + 3 AD-05 可选 binder）+ 6 个类锚点重定位（`BaseForumResParser` 解析入口 `a`→`c` 并新增布尔尾参；`lego_ad_wrapper`→`d1f$a`、`lego_ad_data`→`b1f`），继承 `22.15.1.1` 的 4 个 Bd wrapper 成员（已用 22.15.5.0 dex 复核）；静态体检 83/83、0 SIG / 0 GONE |
| 22.15.1.1（370082053） | 已适配（冻结） | 18 个方法锚点 + 4 个类锚点重定位，另新增 7 个 variant-only 运行时锚点（4 个 Bd wrapper 成员 + 3 个 AD-05 binder 补漏）；`tools/profile-locks.json` 锁定展开结果 |
| 22.14.1.0（370016512） | 已适配（冻结） | 基线 profile，`tools/profile-locks.json` 锁定展开结果 |
| 22.13.1.1（369950981） | 历史适配，不再保证 | 0.3.6 及以前使用；22.14.1.0 混淆名洗牌后需重新生成锚点 |

- 仅声明支持表中列出的版本；混淆类（`fz8` 等）通过语义锚点在 `anchors.json` 中定位，跨版本只新增变体，不覆写已冻结 profile。
- 贴吧业务方法普遍带 Titan 热修桩（`$ic`）。模块遵循：优先 replace/after，before 不 return，不 hook clinit/构造器。
- 已知暴露面：贴吧内置 sofire/weapon 等检测会随请求上报 Xposed 环境特征；本模块不做任何检测绕过，只减少主动触碰（不 hook 框架方法、不碰签名/发送层、不做设备号伪造）。
- “启动任务精简”曾 hook `LaunchTask.run()`，但它是所有启动任务的模板方法，跳过会导致 Fresco 图片管线未初始化、贴吧启动即闪退，已移除。
- 修改开关后需要强制停止并重新打开贴吧生效（RemotePreferences 在进程启动时读取）。

### 已知限制（0.3.13）

- **安装包签名校验**：启动时核对 APK 签名证书与内置指纹；签名不符会首次启动警告一次（不阻断功能）。该校验只能提示二次打包，恶意修改仍可移除，请优先从 CodeFloe Releases / Telegram 频道下载。
- **22.15.5.0 锚点已按 DexSQL 重定位并复核**：21 个方法锚点（含 3 个 AD-05 可选 binder）与 6 个类锚点以 `@22.15.5.0` 变体增量挂载，4 个 Bd wrapper 成员在 22.15.5.0 dex 上复核一致并经 `base` 继承，`check-mounts.sh` 83/83、0 SIG / 0 GONE；本轮未对 22.15.5.0 做真机回归。
- **22.15.1.1 锚点已冻结**：18 个方法锚点 + 4 个类锚点 + 7 个 variant-only 锚点由 `tools/profile-locks.json` 锁定。
- **22.14.1.0 锚点已重生成，已完成真机冒烟、未逐项回归**：2026-11-14 基于 22.14.1.0（versionCode 370016512）APK 全量重定位 22 个锚点/类（16 个方法锚点 + 6 个类锚点，20 个 c/m/s 值变更），当前 61 方法 + 2 字段 + 13 类，`check-mounts.sh` 63/63 + 13/13、0 MISSING；真机 `ready: 14 installed, 0 skipped, target=22.14.1.0`，功能行为未逐项真机回归。
- **AD-05 直播卡过滤**：sweep 的 `BdRecyclerAdapter` 解包在 22.14 实机验证（`feed_sweep` registered、无 adapter mismatch）。22.15.1.1 的 `L/K/getWrappedAdapter/getHeaderViewsCount` 已用真实 APK dex 核对并收编进 anchors profile；22.14 仍按候选名 duck-typing（`bd_wrapper_candidates.json` 保持 unverified）。新增的 22.15.1.1 binder 锚点覆盖 `live`/`live_card`/`side_voice_room` 三种模板，其中 `side_voice_room` 不含 live token，是旧 token 白名单的确定漏网；`feed_voice`（`CardPlayVoiceView`）因无法证明是直播/语音房卡而未收编，留作候选。
- **AD-05 binder 隐藏未真机复用验证**：22.15.1.1 的 `feed_live_bind`/`feed_live_card_bind`/`side_voice_room_bind` 只完成 dex 锚点核对与 JVM 状态机测试（binder 先隐藏、sweep 后隐藏不会覆盖 `OriginalState`）；设备在拉取 APK 后已断连，本轮未在真机复现滚动回收/复用，过滤效果仍属静态 + 单测验证，不宣称真机已确认。
- **FRS/吧内插入直播卡（AD-05）**：22.14.1.0 上由 `z88#s` 迁到 `a98#s`（参数 `v4f` → `c7f`），绑定后隐藏整卡；真机已确认锚点注册、AD-05 命中 `template_set_list`，尚未用可复现的 FRS/吧内插入直播卡确认过滤效果。
- **信息流语音房/开播推荐卡（AD-05）**：issue #3 截图里的卡片由 `CardFeedVoiceRoomView#v` 渲染，22.14.1.0 参数由 `le9` → `re9`；22.15.1.1 另新增 `side_voice_room_bind`（`c0a#e`）覆盖 `SideVoiceRoomView`。绑定后隐藏整卡，真机已确认锚点注册，过滤效果仍需可复现卡片确认。
- **AD-06 实时热点卡过滤**：sweep 已生效，但本次没有热点卡样本，实际隐藏未验证。

- **一键签到需 EN-08 开启**：关闭 EN-08 时接收器忽略签到广播，设置页按钮提示“请先开启”；点击按钮不再静默改写开关。
- **签到页可打开，但本账号无法完成签到**：2026-10-29 真机（0.2.1）已触发并打开贴吧签到页；页面提示「吧内等级 7 级以上才可使用」，当前账号各吧为 1–6 级，因此没有实际完成签到。这是贴吧的账号等级门槛，不是模块失败。
- **冷启动需系统确认**：贴吧未运行时点按钮，HyperOS 会弹「启动应用」确认框；本次未验证人工点「本次允许」后的完整路径，先手动启动贴吧再触发是正常的。
- **25 项逐项回归未做**：本轮未对 25 个功能逐项在真机做开启/关闭回归，仅完成单测、lint 与 release 构建验证。

## 许可证

MIT
