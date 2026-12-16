# dsh-approval-reminder

**English** | [中文](README.md)

[![check](https://github.com/In-clude/dsh-approval-reminder/actions/workflows/check.yml/badge.svg)](https://github.com/In-clude/dsh-approval-reminder/actions/workflows/check.yml)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![node](https://img.shields.io/badge/node-%3E%3D20-brightgreen.svg)](package.json)
[![npm package](https://img.shields.io/npm/v/dsh-approval-reminder.svg?label=npm%20package)](https://www.npmjs.com/package/dsh-approval-reminder)
[![npm downloads](https://img.shields.io/npm/dt/dsh-approval-reminder.svg?label=npm%20downloads)](https://www.npmjs.com/package/dsh-approval-reminder)
[![DSH Web Plugin](https://img.shields.io/badge/DSH%20Web-Plugin-0f766e.svg)](https://github.com/In-clude/dsh-approval-reminder)
[![DSH ≥ 0.3.0-rc.1](https://img.shields.io/badge/DSH-%E2%89%A5%200.3.0--rc.1-2563eb.svg)](#install)

Raise a **Windows desktop notification** while a command waits for approval, the agent waits for you to pick an option, or a Session finishes a turn in DeepSeek Harness — and when you are looking at the DSH page, let a short **chime** sound too.

Target: **the DeepSeek Harness (DSH) Web UI with Microsoft Edge on Windows.**
The plugin is plain JavaScript — **no runtime dependencies, no build step** — and the Host half is an empty shell entry.

- 🔔 A command waits for approval → one Windows notification (it lands in the Action Center)
- ❓ The agent offers options through `ask_user_question` and waits for your choice → one notification too (**exactly the same rules as the approval reminder**)
- ✅ A task finishes (the Session goes idle) → a light notification, **toggleable in Settings**
- 🙈 **Only while you are not looking at the page**: silent while you are on the conversation, announced once you switch away or minimize
- 🔊 **In-page reminder chime**: a pending approval, question or task completion that appears while you *are* looking at the DSH page also plays a short two-tone chime — **on by default, can be turned off in Settings**
- 🔊 **Global reminder chime**: while the page is in the background or unfocused, every reminder plays a short two-tone chime. A desktop notification can be dropped silently (Edge/Windows suppress it in some states, fullscreen especially), so with this switch on the notification is marked `silent` and the chime carries the sound, so it does not sound twice (**off by default; turn it on in Settings**)
- 🖱 Click the notification → opens that conversation and brings Edge to the front
- 🧹 Once the request settles (answered, allowed, rejected, cancelled or withdrawn) → that notification closes
- 🔒 Reads local state only, **never takes part in the decision and never answers for you**, makes no network request

<img src="https://raw.githubusercontent.com/In-clude/dsh-approval-reminder/main/docs/images/client-2x.png" width="720" alt="DSH Settings → Notifications: approval desktop notifications, task-finished notifications, global reminder chime and in-page reminder chime">

---

## Contents

- [What it does](#what-it-does)
- [Requirements](#requirements)
- [Install](#install)
- [First-time permission](#first-time-permission)
- [Using it and testing the channel](#using-it-and-testing-the-channel)
- [Troubleshooting: no notification in fullscreen](#troubleshooting-no-notification-in-fullscreen)
- [How it works](#how-it-works)
- [Security and privacy](#security-and-privacy)
- [Repository layout](#repository-layout)
- [Development](#development)
- [Verification status](#verification-status)
- [Known limitations](#known-limitations)
- [Uninstall](#uninstall)
- [Market listing](#market-listing)
- [Version and changelog](#version-and-changelog)
- [License](#license)

## What it does

When a command needs higher privileges, DSH raises an approval request (for example an escalation after the sandbox denied a write) and the Host shows an approval panel above the composer.

Another wait is just as common: the agent calls `ask_user_question` and puts a handful of options in front of you (the `plan-review` plan card is the same kind of request). Until you choose, it stays parked.

The problem is timing: you switched to another conversation, minimized Edge, or walked away — the panel is waiting, but you cannot see it.

This plugin closes that gap: **when a Session has a pending approval request, the agent waits for your choice, or the Session finishes a turn and goes idle, and you are not looking at the DSH page, it raises a system notification.**

When you *are* looking, notifications stay quiet by design (the Host panel is already on screen) — yet if you are looking at another conversation in DSH, your eyes are on another monitor, or you simply did not notice the panel above the composer, you can still miss it. So there is now an **in-page reminder chime**: when the same events happen, it plays a short two-tone chime (on by default, with a switch of its own) and adds no popup.

One approval notification carries:

| Part | Content |
| --- | --- |
| Title | `Approval needed` |
| Body | The reason supplied by the requester (or “Tool `pwsh` requests privileged execution”) + a newline + the Session name |
| Click | Opens that conversation and focuses the Edge window, then closes the notification |
| Lifetime | Closed as soon as the request is answered, cancelled or withdrawn; a newer request in the same Session replaces the older notification |

One question notification carries (**exactly the same rules as the approval one**, only the copy and the `tag` differ):

| Part | Content |
| --- | --- |
| Title | `A choice is needed` |
| Body | The first question of the request + a newline + the Session name (a fixed line when the request carries no readable question text) |
| Trigger | `pendingInteraction.kind === 'question'` or `'plan-review'`; the read-only “review” card of an already answered question is skipped |
| Click | Opens that conversation and focuses the Edge window, then closes the notification |
| Lifetime | Closed as soon as the question is answered or cancelled; a newer request in the same Session replaces the older notification |

The task-finished notification (**on by default, can be switched off in Settings**):

| Part | Content |
| --- | --- |
| Title | `Task finished` |
| Body | The Session name |
| Trigger | That Session goes from running to idle (a turn ended); subagent Sessions are skipped |
| Lifetime | Transient (not pinned), so the system may collect it; returning to the page also closes it |

When you are looking at the page this one stays quiet too; with **In-page reminder chime** on, a task completion also chimes in the page (it stays silent when **Task-finished notifications** is off).

What it does **not** do: it does not change outcomes, does not touch sandbox policy, does not answer for you, and does not collect anything.

## Requirements

0. **DSH ≥ `0.3.0-rc.1`** (`engines.dsh` in `package.json`): since 0.3.0 the Session status table is the
   separate sub-service `uiSession.sessionStatus`, which is the contract this plugin subscribes to; on
   0.2.x stay on `0.7.2`.
1. Windows **Settings → System → Notifications** must allow **Microsoft Edge** (when it is off, Windows drops web notifications).
2. Do not be in Focus assist / Do Not Disturb — and check Windows' automatic DND: **Settings → System → Notifications → Automatically turn on Do Not Disturb** is on by default for “when using an app in full-screen mode” on Windows 11, and while it is on, fullscreen silently drops notifications. Clear that box — see [Troubleshooting: no notification in fullscreen](#troubleshooting-no-notification-in-fullscreen).
3. Keep the DSH Web page open — minimizing is fine, but a closed tab stops the notifications (no Service Worker / Push here).
4. Allow notifications for this site in Edge once — see [First-time permission](#first-time-permission).

## Install

Pick one, on the machine that runs DSH:

```powershell
# 1) From npm (the published version)
dsh plugin --profile web add dsh-approval-reminder

# 2) From GitHub (pnpm's GitHub shorthand)
dsh plugin --profile web add In-clude/dsh-approval-reminder

# 3) From a local directory (development)
dsh plugin --profile web add "D:\path\to\dsh-approval-reminder"
```

```text
4) Or use Settings → Plugins in the DSH Web UI to install / enable / disable / remove it.
```

How to tell it is live: the **Notifications** page in **Settings** shows four rows — **Approval desktop notifications**, **Task-finished notifications**, **Global reminder chime** and **In-page reminder chime**. The bundle activates as one plugin entry of the current profile; usually no DSH restart is needed, and a browser reload is enough.

## First-time permission

Browsers only grant notification permission on a **user gesture**, so there are two paths — either one is enough:

- on the **first click or key press** after the page loads, the plugin asks once (at most once per page load);
- or open **Settings → Notifications → Approval desktop notifications** and press **Enable**.

Once granted, that row reads **Enabled** and gains a **Send a test notification** button. That same gesture also unlocks the chime's audio context (browsers only allow audio after a user gesture; without it the notification keeps the system sound).

If you accidentally pressed “Block”: click the site icon at the left of Edge's address bar → Permissions → Notifications → allow, then reload the page. The row then reports **Blocked by the browser** with that same hint.

## Using it and testing the channel

- **Self-test**: Settings → Notifications → **Approval desktop notifications** → with the state at **Enabled**, press **Send a test notification**; a system notification titled “Approval desktop notifications” should appear. This needs no real approval.
- **Real check**: any tool call that needs approval triggers it. If you are looking at the page it deliberately stays silent (with **In-page reminder chime** on, it chimes once) — switch the window away and the pending request is announced.
- **Question check**: have the agent call `ask_user_question` (for example, ask it to “ask me with options what I should do first today”). It also stays silent while you are looking at the page (with **In-page reminder chime** on, it chimes once); switch the window away and the pending question is announced with the title “A choice is needed”.
- **Task-finished notifications**: use the switch in Settings → Notifications → **Task-finished notifications** to enable or disable them (on by default; the choice is stored in this browser). Send a message, switch the window away, and the end of the turn raises a “Task finished” notification.
- **Global reminder chime**: the switch in Settings → Notifications → **Global reminder chime** (**off by default**; turn it on when you need the audio fallback). With it on, a reminder raised while the page is in the background or unfocused plays a two-tone chime and the desktop notification is marked silent so it does not sound twice — the chime is still heard when the notification is suppressed (browser fullscreen, Windows suppression). With it off, notifications keep the system sound. The **Play the chime** button next to it checks the audio channel at any time (the click itself counts as the user gesture that unlocks the audio context).
- **In-page reminder chime**: the switch in Settings → Notifications → **In-page reminder chime** (**on by default**; the choice is stored in this browser's `localStorage` under `dsh-approval-reminder:in-page-chime`). While you are looking at the page (the window is visible and focused), a pending approval, a pending question or a task completion plays a short two-tone chime and no desktop notification is raised; a completion stays silent when **Task-finished notifications** is off. It does not need notification permission, but it does need the audio context unlocked by the first click or key press; the **Play the chime** button next to it checks the audio channel at any time.
- **Troubleshooting "no notice / no sound"**: in the DSH page, open F12 → Console and run `localStorage.setItem('dsh-approval-reminder:debug','1')` (clear it with `localStorage.removeItem('dsh-approval-reminder:debug')` when done). Every reminder decision is then written to this tab's `sessionStorage` (key `dsh-approval-reminder:log`, up to 100 entries) and mirrored to the console. **After** reproducing, read it back with the command below — DevTools does not have to be open while the event happens:

  ```js
  JSON.parse(sessionStorage.getItem('dsh-approval-reminder:log') || '[]').forEach(e => console.log(e.at, e.label, e.details))
  ```

  Key fields: `viewing` (whether the page counts as “being viewed”), `visibility` / `focused`, the `outer` / `inner` / `screen` sizes, `permission`, `soundEnabled` / `inPageEnabled` / `doneEnabled`, `chimeReady`, `soundPlayed` (whether the off-page chime played), and `pendingKinds` (the kinds of interaction waiting for you in that snapshot); in-page chime decisions are also recorded separately as `in-page chime played` / `in-page chime skipped` (including `fresh` / `completions`).
- **Too noisy?** One `sessionId + request key` is announced exactly once, and a notification that is already on screen is closed when you come back to the page.

## Troubleshooting: no notification in fullscreen

While the browser is fullscreen (F11, web-fullscreen video, a presentation), a missing notification usually means the reminder was raised but something outside the plugin swallowed it. Check these in order:

<img src="https://raw.githubusercontent.com/In-clude/dsh-approval-reminder/main/docs/images/windows11-notification-settings.png" width="80%" alt="Windows 11 Settings → System → Notifications (Chinese UI): “Automatically turn on Do Not Disturb” lives on this page and is expanded in step 1">

1. **Windows' automatic Do Not Disturb**: Windows 11 turns DND on by default “when using an app in full-screen mode”, and DND silently drops every notification (not just web ones). Open **Settings → System → Notifications → Automatically turn on Do Not Disturb** and clear **“When using an app in full-screen mode”**; clear “When duplicating my display”, “When playing a game” and “For the first hour after Windows updates” too if you want them out of the way.
2. **DND / Focus assist turned on manually**: check the notification centre (the moon / bell icon in the taskbar) and switch it off.
3. **Turn on the global reminder chime** (the fullscreen fallback, **off by default**): DSH **Settings → Notifications → Global reminder chime**. With it on, a reminder raised outside the page plays a two-tone chime and the desktop notification is marked silent so it does not sound twice — even when Chromium's fullscreen blocker still suppresses the popup, you hear the sound. The **Play the chime** button confirms the audio channel first.

If neither sound nor popup appears, open the [debug switch](#using-it-and-testing-the-channel) in the page console and read the decision log. `soundPlayed: true` with no sound and no popup means the problem is in the Windows notification layer (DND, the master notification switch, volume), not in the plugin; `chimeReady: false` means click the page once (user gesture) and try again.

## How it works

| Concern | Approach |
| --- | --- |
| Where the state comes from | Subscribe to the client's `uiSession.sessionStatus` (a plain `getSnapshot` / `subscribe` observable): approvals are `pendingInteraction.kind === 'approval'`, questions are `'question'` / `'plan-review'` (a `review` card that only replays history is skipped), completions are the `running` `true → false` transition. Since DSH 0.3.0 it is a **sub-service** registered by its own package, so the plugin injects both `uiSession` and `uiSession.sessionStatus` — injecting only the former makes Cordis refuse the property read and leaves every reminder silent (fixed in 0.7.3) |
| When to announce | `document.visibilityState === 'visible' && document.hasFocus()` means “the user is looking” → desktop notifications stay silent, and the **in-page reminder chime** decides whether to sound; the check runs again on `visibilitychange` / `focus` / `blur`, so a request that arrived while reading is announced once you leave; one request (`sessionId + request key`) raises its desktop notification at most once and its in-page chime at most once: after the in-page chime has sounded, leaving the page still raises the desktop notification, while a request already announced by the desktop notification does **not** chime again when you come back |
| Approval notification | `new Notification(title, { body, tag, requireInteraction: true })` with `tag = 'dsh-approval:<sessionId>'` so notifications of one Session replace each other |
| Question notification | The same rules as an approval: the same “only while off-page” decision, the same deduplication and auto-close, `requireInteraction: true`; only the title (`A choice is needed`), the body (the first question) and `tag = 'dsh-question:<sessionId>'` differ |
| Completion notification | `tag = 'dsh-done:<sessionId>'` without `requireInteraction` (the system may collect it); subagent Sessions are skipped; the switch lives in `localStorage` under `dsh-approval-reminder:task-finished` |
| Global reminder chime | A desktop notification can be dropped silently: Chromium suppresses popups while a browser window is fullscreen, and Windows may suppress them in other states (web-fullscreen video, for example). So, when the **switch is on and** the chime is available (the `AudioContext` was unlocked by a user gesture and is running), the notification is created `silent` and a two-tone Web Audio chime plays — the reminder sounds **exactly once** whichever channel survives; when the switch is off or audio is unavailable the notification stays audible. The switch lives in `localStorage` under `dsh-approval-reminder:chime`, **off by default** |
| In-page chime | While the page is visible and focused, no desktop notification is raised; instead the **in-page reminder chime** switch (`localStorage` under `dsh-approval-reminder:in-page-chime`, **on by default**) plays the same short Web Audio chime: a new request is deduplicated by `sessionId + request key` (a request already announced by a desktop notification does not chime again on return), a task completion follows the `running` `true → false` transition and only while **Task-finished notifications** is on, and subagent Sessions are skipped; it does not depend on notification permission, only on an unlocked `AudioContext` |
| Click | `uiWorkspace.openSession(sessionId)` + `window.focus()` + `close()` |
| Failure handling | A refused construction is logged under the `[approval-reminder]` console prefix and marked as attempted, so later snapshot changes do not retry it |
| Cleanup | Subscriptions, gesture and visibility listeners, the settings page, and open notifications are all released with the plugin |
| Host half | An empty shell (`index.js` is just `apply() {}`): no Service, no Tool, no Config, no session events |

**Why not listen to `approval/request` / `user-questions/request`?** On the client those waterfalls are forwarded to every listener; any listener that returns a result (or wraps `next()`) can claim or block the Host panel, and registration order is not under our control. Reading the pending-interaction snapshot is read-only and cannot change an outcome.

**Why a desktop notification instead of an in-page banner?** The reminder is for the moment you are *not* looking; when you are looking, the Host panel (approval or question options) is already on screen, so the page only adds a chime and no banner on top.

## Security and privacy

- Reads the browser's existing Session status snapshot: the approval reason text and the question text (only for the notification body) — **no message content, no command text**.
- **No network requests at all**; the notification is rendered by the local browser.
- **Never part of the decision and never answers for you**: no `approval/request` or `user-questions/request` listener, no policy, option or outcome changes.
- Zero runtime dependencies: the only `require` is the `react` the Host already provides; no `@deepseek-ai/dsh-client-*` package is imported.
- Styling uses public theme tokens (`--dsw-alias-*`) only.

## Repository layout

| Path | Purpose |
| --- | --- |
| `client.js` | The browser bundle: notification channel + two kinds of reminder chime (global / in-page) + one notifications settings page (four rows) (core logic, first line `// @ts-check`) |
| `index.js` | Host-half shell (makes the package an installable Loader entry) |
| `cordis.patch.yml` | The bundle's Loader patch: inserts the `approval-reminder` row |
| `locale/en.json`, `locale/zh.json` | Plugin card title and description |
| `icon.svg` | Plugin card icon |
| `types/globals.d.ts` | Declarations for the loader's `require('react')` and `window.__ModuleLoader__` |
| `types/dsh-client.d.ts` | Minimal local declarations of the DSH client contract (status snapshot, pending interaction, locale, slots) |
| `jsconfig.json` | Type-check configuration (`checkJs` + `strict`) |
| `scripts/check.mjs` | Dependency-free static checks (39 of them) |
| `.github/workflows/check.yml` | CI: `npm ci` → type check → static checks |
| `.github/workflows/release.yml` | Release CI: on a `v*.*.*` tag, runs tests and sends the version to npm's approval queue via OIDC |

## Development

No runtime dependencies and no build: `client.js` is the artifact the browser loads, `index.js` is the ES module the Host loads. Only two devDependencies (`typescript`, `@types/react`) exist, both for type checking.

```powershell
npm install              # dev dependencies only
npm run typecheck        # tsc -p jsconfig.json
npm test                 # = typecheck + node scripts/check.mjs (39 checks)
```

`client.js` starts with `// @ts-check`; together with `jsconfig.json` (`checkJs`, `strict`) and `types/*.d.ts`, both `window.__ModuleLoader__` and `require('react')` are genuinely typed, and the DSH client contract is described by minimal local declarations. Editors such as VS Code therefore give completions and errors out of the box — **without importing any Harness client package**.

The static checks cover: manifest fields and `exports` targets, locale metadata, the patch row, the `// @ts-check` opt-in, local paths in the docs (only placeholder drive paths are allowed), and the syntax of both JS files (compiled through `node:vm`, never executed).

Project rules live in a local `AGENTS.md` (git-ignored, not published with the repository); read it before changing code: it lists the constraints that must not break, the fixed names, the release flow and the privacy rules.

## Verification status

Verified on Windows + Edge (DSH Web on `127.0.0.1`):

- a command waiting for approval **raises** a Windows desktop notification; **clicking** it closes the notification and returns to that conversation;
- once the approval is decided (allow or reject) the notification for that request closes;
- **Send a test notification** proves the channel independently;
- **announcement timing (0.2.0)**: while you look at the conversation page → **no toast**; after switching away or minimizing → **toast**; coming back → the notification closes;
- **types and static checks (0.2.1)**: `npm test` and GitHub Actions both pass (clean runner: `npm ci` + typecheck + 39 checks);
- **reminder chime (0.5.0)**: verified on Windows + Edge — the chime is audible for task-finished reminders both in true fullscreen and in Bilibili “web fullscreen”; the “notification `silent` while the chime plays, exactly one sound per reminder” pairing is covered by `npm test` / `node --check` and a sandbox behaviour harness.
- **question reminder (0.5.0)**: recognising `ask_user_question` / `plan-review`, the copy, the `tag`, deduplication, “silent while you look, announced once you leave” and skipping review cards are each asserted in a local stub environment (a fake `uiSession.sessionStatus` plus a fake `Notification`); **whether the real system notification appears still needs a real run to confirm**.
- **in-page reminder chime (0.7.0)**: asserted item by item in a local stub environment (a fake `uiSession.sessionStatus`, a fake `Notification` and a fake `AudioContext`): it sounds in-page by default, exactly once per request and again for a new request; leaving the page raises the desktop notification without a duplicate; **a request already announced by a desktop notification does not chime again when you return**; it still sounds when notification permission is denied; it stays silent with the switch off; task completions are governed by the **Task-finished notifications** switch and the subagent rule; it sounds after the first gesture unlocks the audio context; the settings page renders four rows and both chime switches have the expected defaults. **Whether the sound really reaches the speakers still needs your own real run to confirm** (the plugin cannot verify that a sound arrived at the speakers).
- **DSH 0.3.0 sub-service contract (0.7.3)**: verified on DSH 0.3.0-rc.1 + Edge — a question chimes in-page
  while you are looking at the page, and leaving **without answering** raises the “A choice is needed”
  desktop notification; asking again in the same Session still reminds (deduplicated by
  `sessionId + request key`). The same fix has a before/after stub comparison: on the 0.3.0 inject rules,
  0.7.2 throws `cannot get property "uiSession.sessionStatus" without inject` and subscribes 0 listeners
  (so it raises nothing at all), while 0.7.3 subscribes and notifies.
- **approval channel (re-tested on 0.7.3)**: a real approval request after the same fix (an escalated
  out-of-workspace write) chimes in-page while you are looking at the approval panel, and leaving
  **without answering** raises the “Approval needed” desktop notification with the tool name (`pwsh`)
  and the reason; allowing it afterwards runs the command and clears the reminder.
- **task-finished channel (re-tested on 0.7.3)**: a turn was held open for 90 seconds so the page could
  go to the background, and its end (`running` `true → false`) raised the “Task finished” desktop
  notification (no `requireInteraction`, so the system clears it after a few seconds); while the page
  stays visible the same event sounds the in-page reminder chime.

Not covered: headless / API Sessions, reminders after the page is closed, macOS / Linux desktop notifications, and multiple tabs open at the same time.

## Known limitations

- Browser Sessions only; headless / API Sessions produce no notifications.
- Chromium (Edge) on Windows does not support “allow / reject” actions on notifications, so a notification only reminds you — open the conversation to answer.
- Whether a notification is actually displayed depends on Windows notification settings and Focus assist; the plugin cannot override that.
- **Desktop notifications can be dropped silently**: Chromium suppresses web-notification popups while a browser window is fullscreen (its fullscreen notification blocker), and Windows may suppress them in other states such as web-fullscreen video playback; the OS-side “Automatically turn on Do Not Disturb” can be cleared (see [Troubleshooting: no notification in fullscreen](#troubleshooting-no-notification-in-fullscreen)), but no web API can guarantee the popup, so the chime is the reliable channel.
- The chime needs an audio context unlocked by a user gesture: if the page was never clicked or typed into after loading, no sound is produced (browser autoplay policy); the notification then keeps the system sound, and the in-page chime stays silent too (it sounds after the first click or key press).
- The **In-page reminder chime** only sounds while the page is visible **and** focused; when the window is visible but not focused the desktop notification takes over (it needs notification permission), so the two channels never sound twice.
- The **In-page reminder chime** switch lives in browser `localStorage` under `dsh-approval-reminder:in-page-chime` (per origin): another port, another browser, or cleared site data falls back to the default (on).
- During web fullscreen (e.g. Bilibili “web fullscreen”) the popup may not appear if the system suppresses notifications; the chime still plays.
- With several tabs open, each page notifies about the requests it received.
- After the tab is closed there are no reminders (no Service Worker / Push).
- Task-finished notifications key off the running → idle transition only; they do not distinguish a completed turn from an aborted or failed one, and subagent Sessions are skipped.
- The task-finished switch lives in browser `localStorage` (per origin): another port, another browser, or cleared site data falls back to the default (on).
- A question notification only carries the **first question** (one request may contain several); the remaining questions and the options are visible only after opening the conversation.
- Question notifications have no switch of their own — like the approval reminder they only fire while you cannot see the page; the in-page chime, by contrast, is controlled centrally by **In-page reminder chime** (shared with approvals and task completions).
- Styling and copy follow the DSH version; if a contract changes, `npm run typecheck` reports it first.

## Uninstall

```powershell
dsh plugin --profile web remove dsh-approval-reminder
```

Or disable / remove it from **Settings → Plugins**. Uninstalling removes the notifications and the settings page and leaves no Session data behind.

## Market listing

The plugin reaches dsh-market through the [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) curated list (the market repository itself does not take plugin entries). The entry file is:

```yaml
# data/plugins/In-clude__dsh-approval-reminder.yml
category: notify
```

Listing requirements: `package.json` declares `dsh.bundle`, the repository is at least one day old, it carries the `dsh-plugin` topic, and the description matches the code.

## Version and changelog

Current version `0.7.2`. See [CHANGELOG.md](CHANGELOG.md); the project follows semantic versioning — behaviour changes bump minor, documentation-only changes do not bump the version.

Release flow: update `package.json` `version` and `CHANGELOG.md` → push `main` → push a `vX.Y.Z` tag.
The tag triggers `.github/workflows/release.yml`, which runs `npm test`, checks that the tag matches `package.json`,
and runs `npm stage publish` through npm trusted publishing (OIDC, no `NPM_TOKEN`). The package uses staged
publishing, so the version waits in the approval queue until a maintainer approves it with 2FA on npmjs.com;
maintainers configure this repository's `release.yml` as the npm trusted publisher once.

## License

[MIT](LICENSE) © 2026 In-clude
