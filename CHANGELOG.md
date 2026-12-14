# Changelog

本项目的显著变更记录在这里，格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

## [0.7.3] - 2026-12-14

### Fixed

- 修复 DSH 0.3.0-rc.1 上**完全没有提醒**（桌面通知不弹、全局和页面内提示音都不响，设置页仍正常）：
  0.3.0 把会话状态表从 `uiSession` 搬进独立包
  `@deepseek-ai/dsh-client-ui-session-status`，注册为子服务 `uiSession.sessionStatus`。插件原来只注入
  `['uiSession']`，读取该属性时被 Cordis 拒绝
  （`cannot get property "uiSession.sessionStatus" without inject`），异常发生在 `ctx.inject` 回调里，
  通知器因此从未订阅状态快照。现在 `inject` 改为
  `['uiSession', 'uiSession.sessionStatus']` 并直接读子服务，`getSnapshot` / `subscribe` 的契约
  （`running`、`pendingInteraction`）在 0.3.0 未变。
- `package.json` 新增 `engines.dsh: ^0.3.0-rc.1`：0.2.x 上这套注入永远等不到子服务，
   会静默失效，所以由 DSH 的兼容性检查直接拒绝，而不是装作正常。

## [0.7.2] - 2026-12-02

### Changed

- 文档：README（中文/英文同步）新增「设置 → 通知提醒」界面截图；README 里的图片改用 GitHub raw 绝对地址，
  避免 npmjs.com 把相对路径解析成 404。
- 本次为文档补丁版本，用于验证 tag 触发的 npm staged 发布流程。

## [0.7.1] - 2026-11-22

### Changed

- 设置 → 通知提醒 的「提醒提示音」更名为「**全局提醒提示音**」，说明按实际行为重写：页面在后台或
  未聚焦时，出现提醒（审批、提问、任务完成）响两声短提示音，并把桌面通知设为静音以免响两次；
  即使 Edge 或 Windows 抑制了桌面通知也能听到；你正看着页面时由下面的「页面内提醒提示音」负责。
  旧说明里的「一声」与实际播放的两声提示音不符，也没有说清与页面内提示音的分工。
- 文档：README（中文/英文同步）同步新名称与说明。

## [0.7.0] - 2026-11-20

### Added

- **页面内提醒提示音**：你正看着 DSH 页面（窗口可见且聚焦）时，出现待审批请求、待回答的
  提问（含 `plan-review`），或（「任务完成通知」开启时）某个会话跑完一轮，也会响两声短提示音。
  桌面通知仍只在你看不到页面时弹出，页面内不额外弹窗。同一 `sessionId + request key`
  只提醒一次：页面内响过之后离开页面，仍会补发桌面通知；反过来，已因桌面通知提醒过的请求，
  回到页面时不再补响页面内提示音（两个方向都不重复提醒）。提示音不依赖通知权限，
  只依赖首次用户手势解锁的音频上下文。
- **开关**：设置 → 通知提醒 新增「页面内提醒提示音」行（`role="switch"`、`aria-checked`），
  **默认开启**，开关值存在本机浏览器 `localStorage` 的 `dsh-approval-reminder:in-page-chime`；
  行内带「试听提示音」按钮，点击即播放两声并顺带解锁音频上下文。

### Changed

- 设置 → 通知提醒 现在按顺序是四行：「审批桌面通知」「任务完成通知」「提醒提示音」
  「页面内提醒提示音」。
- 文档：README（中文/英文同步）安装章节新增 npm 安装方式，编号顺延为
  1) npm / 2) GitHub 简写 / 3) 本地目录。
- 文档：README（中文/英文同步）更新提醒时机、页面内提示音、排查字段与已知限制。

## [0.6.0] - 2026-10-31

### Added

- 已发布到 npm：`dsh-approval-reminder@0.6.0`（npm staged publishing，2FA 放行后上线），
  可直接用 `dsh plugin --profile web add dsh-approval-reminder` 安装已发布版本。

### Changed

- 设置位置调整：「审批桌面通知」「任务完成通知」「提醒提示音」三行从 **设置 → 通用** 移到新的独立设置页
  **设置 → 通知提醒**（`settings.section`，`order: 25`），设置面板左侧导航新增「通知提醒」/「Notifications」
  一项。三行仍各自独立可配，通知行为、默认值与 `localStorage` 键都不变。
- 设置页只渲染一份共享样式表，三行不再各自插入 `<style>`；页面内最后一行不显示分隔线。
- 文档中的导航路径同步为「设置 → 通知提醒」（中文版与英文版内容对等）。

### Removed

- 移除了三条 `settings.general.item` 注册（`approval-reminder`、`approval-reminder-done`、
  `approval-reminder-sound`），改用一条 `settings.section` 页面注册。

## [0.5.0] - 2026-10-23

### Added

- **提问提醒**：智能体用 `ask_user_question` 给出选项、等你选择时，也发一条桌面通知
  （标题「需要你的选择」，正文是第一道题 + 换行 + 会话名）。规则与审批提醒完全一致：
  只在你不看这个页面时提醒、同一 `sessionId + request key` 只提醒一次、
  `requireInteraction: true` 钉在通知中心、点击回到对应会话并聚焦窗口、
  `tag = 'dsh-question:<sessionId>'`、有提示音时通知设为 `silent` 且只响一次。
  `plan-review`（计划审阅卡）同属提问，同样提醒。
- 已答问题的“回顾卡”（`review` 非空，只回放历史、不接受作答）不提醒，翻旧题时不会误弹。
- **提醒提示音**：桌面通知可能被静默丢弃——浏览器窗口全屏时 Chromium 会拦掉网页通知弹窗
  （上游 `chrome/browser/notifications/fullscreen_notification_blocker.cc`），Windows 在网页全屏、
  播放视频等场景也可能抑制通知，网页侧没有 API 可以保证弹窗出现。所以开关打开、且提示音可用
  （`AudioContext` 由首次用户手势解锁且处于 running）时，就把通知创建为 `silent` 并播放两声短
  提示音（Web Audio 现场合成）——保证**恰好响一次**；开关关闭或音频不可用时不静音、退回系统通知声。
  审批、提问与任务完成提醒共用。
- **开关**：设置 → 通用新增「提醒提示音」行（`role="switch"`、`aria-checked`），**默认关闭**，
  开关值存在本机浏览器 `localStorage` 的 `dsh-approval-reminder:chime`；打开后通知才设为 `silent`
  并只响提示音，关闭时通知保留系统提示音。
- 「提醒提示音」行带**「试听提示音」按钮**：点击即播放两声，同时用这次用户手势解锁/唤醒
  音频上下文，不必等真实审批就能验证声音通道。
- **排查开关**：`localStorage` 的 `dsh-approval-reminder:debug` 置 `1` 后，每次提醒判定会打印
  `[approval-reminder]` 前缀的 `console.debug`，并写入 `sessionStorage` 的
  `dsh-approval-reminder:log`（上限 100 条，事故后可用 `JSON.parse(...)` 回看，不需要当时开着 DevTools）。

### Changed

- 待处理交互的本地类型由 `ApprovalInteraction` 扩展为 `PendingInteraction`（新增
  `questions`、`review` 字段）；`ApprovalNotifier` 更名 `ReminderNotifier`，审批与提问
  共用同一套去重 / 关闭 / 点击逻辑，只有文案与 `tag` 不同。
- 设置 → 通用「审批桌面通知」行的说明文案同时覆盖提问提醒；插件页描述同步更新。
- 排查日志新增 `pendingKinds` 字段（本轮快照里等你处理的交互类型）。
- 两个 `localStorage` 开关行改由同一个 `createSwitchRow` 工厂生成；`NotifierDeps` 增加
  `alertSoundEnabled` / `chimeReady` / `playAlertSound`；`CompletionReminderRowProps` 合并为 `SwitchRowProps`。
- 设置 → 通用 现在按顺序是三行：「审批桌面通知」「任务完成通知」「提醒提示音」。
- 首次用户手势除了请求通知权限，还会解锁提示音的音频上下文（浏览器的自动播放限制）。

### Removed

- 删除了窗口尺寸启发式的全屏判定（`isBrowserFullscreen` 与 24px 容差）：实测 Edge 在 Windows
  全屏时 `outerWidth/outerHeight` 比 `screen` 小约 12px，且自动隐藏任务栏会误判最大化窗口；
  改为「每次提醒都响提示音并把通知设为 silent」，不再需要猜窗口状态。

## [0.3.1] - 2026-10-23

### Fixed

- 设置 → 通用 的两行（「审批桌面通知」「任务完成通知」）改由**同一个** `ctx.slots.inject`
  生成器统一注册：对同一个 `settings.general.item` slot 调两次独立 `inject` 时，后注册的
  「任务完成通知」行不保证与前一行共存，可能整行不显示。除注册方式外行为不变。

## [0.3.0] - 2026-10-21

### Added

- **任务完成通知**：会话从“运行中”转为“空闲”时，发一条轻量桌面通知（标题「任务完成」，
  正文为会话名）；点击同样回到对应会话。子代理会话跳过，避免工作流里刷屏。
- **开关**：设置 → 通用新增「任务完成通知」行（`role="switch"`、`aria-checked`），
  默认开启，开关值存在本机浏览器 `localStorage` 的 `dsh-approval-reminder:task-finished`。
- 完成通知沿用同一套“只在你不看页面时提醒”的判定；回到页面时会被主动关闭。

### Changed

- 状态快照的本地类型补充 `running` 字段；`NotifierDeps` 增加 `isSubagent`。

## [0.2.1] - 2026-10-21

### Added

- `client.js` 顶部改用 `// @ts-check`，配合 `jsconfig.json`（`checkJs`、`strict`）与
  `types/*.d.ts` 本地声明：模块加载器的 `require('react')`、`window.__ModuleLoader__`、
  以及 DSH 客户端契约（`uiSession.sessionStatus`、pending interaction、locale、slots）
  都有类型，编辑器里可直接看到错误与补全，且不引入任何 Harness 客户端包。
- 英文文案表用 `@type {typeof zh}` 约束，缺键/错键变成类型错误。
- `npm run typecheck`（`tsc -p jsconfig.json`）与 CI 的 npm 缓存 + 类型检查步骤；
  `npm test` 现在是「类型检查 + 静态检查」。

### Changed

- 设置行状态色的选择器从 `data-state` 属性改为 `dsh-approval-reminder-status--<state>`
  修饰类（视觉不变，避免在无 JSX 的属性对象里放非标准属性）。

## [0.2.0] - 2026-10-18

### Changed

- 提醒时机收敛为“只在你不看这个页面时”：页面可见且处于前台（`document.hasFocus()`）
  时不发通知，因为宿主审批面板已经在屏上；页面切到后台、最小化或失焦时才提醒。

### Added

- 在 `visibilitychange` / `focus` / `blur` 时重新评估页面状态：请求在你看页面时到达，
  等你切走后才提醒；回到页面时已弹出的通知自动关闭。
- 同一请求只提醒一次（按 `sessionId + request key` 记录），来回切页面不会反复刷屏。

## [0.1.0] - 2026-10-18

### Added

- 首个版本：监听客户端会话状态快照里的待审批交互（`kind === 'approval'`），
  为每个请求发出一次 Edge/Windows 桌面通知；审批结束后自动关闭通知。
- 点击通知跳回对应会话并聚焦窗口。
- 设置 → 通用 的「审批桌面通知」行：权限状态、开启入口、发送测试通知，
  以及被阻止/不支持时的恢复说明。
- 首次用户手势时自动请求通知权限；页面每次加载最多请求一次。
- 无依赖静态检查脚本（`node scripts/check.mjs`）与 GitHub Actions 工作流。

[0.1.0]: https://github.com/In-clude/dsh-approval-reminder/releases/tag/v0.1.0
