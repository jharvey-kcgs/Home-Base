# Home Base — Developer Guide & Documentation

*A solo-built project — this doc serves as both working documentation for
myself (commands, gotchas, decisions, what's still open) and an overview
for anyone else looking at the repo.*

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Install](#2-install)
3. [Running the dev server](#3-running-the-dev-server)
4. [What's here — project structure](#4-whats-here--project-structure)
5. [Notifications & badge behavior](#5-notifications--badge-behavior)
6. [Color accessibility](#6-color-accessibility)
7. [Known setup gotchas](#7-known-setup-gotchas)
8. [App Store / Google Play release readiness](#8-app-store--google-play-release-readiness)
9. [Roadmap (genuinely open, not yet built)](#9-roadmap-genuinely-open-not-yet-built)

Home Base is a personal all-in-one app — a Home screen made of six
widgets (Event Base, Quote Base, Task Base, Habit Base, Alert Base,
Thought Base), each with its own dedicated screen for adding, editing,
and deleting entries, plus a Settings area covering Profile, Theme,
Notifications, Data (backup/restore/reset), About, and FAQ.

Built with React Native + Expo, developed entirely on Windows — no Mac
required at any point, including getting to the App Store. Everything runs
and stores locally on-device; there's no account, no backend, and nothing
this app collects or transmits about you.

**What's actually in here, for anyone skimming this for the first time:**
- Six independent widgets, each following the same add/edit/delete
  pattern (see [Section 4](#4-whats-here--project-structure)), previewed
  live on the Home screen
- A personalized Home screen — asks for a name on first launch, reads
  "*Name*'s Base" from then on
- Real local notifications for Alert Base, including calendar-accurate
  recurrence and an honestly-designed badge system (see
  [Section 5](#5-notifications--badge-behavior))
- Full theming — Dark Mode, a choice of 10 accent colors, and 3 font
  sizes, all backed by real WCAG contrast math rather than a guess (see
  [Section 6](#6-color-accessibility))
- A complete local backup system — export, import, and a two-step-confirm
  full reset, all in Settings → Data

**Where this stands right now:** Home Base is **released on the Apple
App Store** as *Home Base: Plans & Habits*. **Google Play has not
released yet** - the Android side is set up to ship the same codebase
(Store-variant `.aab` builds plus a complete listing; see [Section 8](#8-app-store--google-play-release-readiness)
for where each store stands). Two Android-specific bugs reported by a
real tester (header/status-bar overlap from the wrong `SafeAreaView`
import, and modal editors with no hardware-back-button support - see
[Gotcha #11](#gotcha-11-safeareaview-has-two-completely-different-sources-and-the-wrong-one-is-invisible-on-ios)
and [#12](#gotcha-12-modal-renders-outside-the-screens-own-safeareaview-and-needs-its-own-back-button-wiring))
were found and fixed. A `npx tsc --noEmit` pass across the whole project
currently returns zero errors, and the full accessibility pass,
including on-device VoiceOver verification, is complete. The app is on
Expo SDK 58.

---

## 1. Prerequisites

- **Node.js 22.13+ (LTS "Jod" or newer) — this changed at SDK 58.**
  `react-native@0.88.2` and `metro`'s own `package.json` now declare
  `"node": "^22.13.0 || ^24.3.0 || >= 26.0.0"` - Node 20 has been dropped
  from the supported range entirely (it was `^20.19.4 || ^22.13.0 ||
  ^24.3.0 || >= 25.0.0` at SDK 57). This project was pinned to Node
  `20.20.2` specifically through SDK 54-57 to dodge
  [Gotcha #1](#gotcha-1-node-version)'s type-stripping crash, so moving
  to SDK 58 means moving off Node 20 for the first time. **Verified:**
  `npx expo start` boots and bundles clean on Node 22.13+ with no
  `ERR_UNSUPPORTED_NODE_MODULES_TYPE_STRIPPING` crash.
- [VS Code](https://code.visualstudio.com) (or any editor)
- The **Expo Go** app on a phone (iPhone from the App Store, or Android
  from Google Play) — lets you preview the app live during development
  with no build step. See
  [Gotcha #4](#gotcha-4-expo-go-sdk-mismatches) if it refuses to load the
  project.
- To ship: an **Apple Developer account** ($99/year) for the App Store
  and a **Google Play developer account** ($25 one-time, with identity
  and physical-device verification) for Google Play — see
  [Section 8](#8-app-store--google-play-release-readiness).

**Installing Node 22 LTS (recommended — via Chocolatey):**

Install Chocolatey first (skip if already installed):

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

Then install Node 22 LTS:

```powershell
choco install nodejs-lts
```

**Alternative — direct download:** grab the **LTS** installer from
[nodejs.org](https://nodejs.org) instead (not **Current**) - as of this
SDK 58 upgrade that's Node 22's line, which satisfies the `^22.13.0`
floor above.

Confirm either way with:

```powershell
node -v
```

If you ever need to switch between Node versions across different
projects, [nvm-windows](https://github.com/coreybutler/nvm-windows/releases)
does that without reinstalling each time (`nvm install 22`, `nvm use 22`).

**One more one-time Windows setting worth turning on** — this project's
dependency tree nests deep enough to occasionally exceed Windows'
default file path length limit. Run this once, in an **Administrator**
PowerShell window, then restart your terminal:

```powershell
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
```

---

## 2. Install

```powershell
cd Home-Base
npm install
```

`package.json` already lists every dependency this project needs, so a
plain `npm install` pulls all of them in one shot. **If it throws
`ERESOLVE` errors**, see
[Gotcha #2](#gotcha-2-eresolve-peer-dependency-errors) below.

### What's actually installed, and why

| Package | What it's for |
|---|---|
| `expo`, `react`, `react-native` | Core framework |
| `@react-navigation/native`, `@react-navigation/native-stack` | Screen navigation |
| `react-native-screens`, `react-native-safe-area-context` | Required by React Navigation |
| `@react-native-async-storage/async-storage` | All local data storage — the entire app's data layer runs on this |
| `@react-native-community/datetimepicker` | Date/time pickers (Event Base, Task Base, Alert Base, Vacation Mode) |
| `@react-native-community/slider` | Habit Base's Progress sliders |
| `react-native-get-random-values`, `uuid` | Generates unique IDs for every stored item |
| `expo-notifications` | Local notifications for Alert Base — see [Section 5](#5-notifications--badge-behavior) |
| `expo-splash-screen` | Controls the launch splash - held visible until fonts finish loading |
| `expo-file-system` | Writes/reads the actual backup .json file for Settings → Data (uses the class-based `File`/`Paths` API introduced in SDK 54 - the older `documentDirectory`/`writeAsStringAsync` functions most tutorials still show no longer exist. Still the same shape as of SDK 58's `expo-file-system@58.0.14` - re-verified against the package's own `.d.ts` files during both the SDK 54→57 and 57→58 upgrades, nothing to change. Was missing from this table and from `package.json`'s own dependency list for a while despite being directly imported - it only resolved via hoisting as a transitive dependency of `expo` itself; added explicitly to stop that being a future-install risk) |
| `expo-constants` | Reads the app's version and name for About's Version/Build card |
| `expo-sharing` | Opens the native share sheet for exporting that backup file |
| `expo-document-picker` | Lets the person pick a backup file to restore from |
| `expo-font`, `@expo-google-fonts/playfair-display` | The app's Playfair Display typeface |

If you ever need to add a **new** native dependency, always use
`npx expo install <package>` rather than plain `npm install` — it picks
the exact version compatible with the current Expo SDK, which matters a
lot (see [Gotcha #2](#gotcha-2-eresolve-peer-dependency-errors)).

---

## 3. Running the dev server

```powershell
npx expo start
```

On an iPhone, scan the QR code with the Camera app - it offers to open
in Expo Go. On Android, scan it from inside the Expo Go app itself. The
app then runs live on the phone. Saving any code change shows up in
about a second; this is the entire development loop, no build step
involved.

Expo Go prints two `expo-notifications` warnings on start (remote push
was removed from Expo Go in SDK 53, and notification support there is
limited). They are expected and harmless here: Home Base only uses
local notifications. For fully accurate notification testing, use a
development or UAT build instead of Expo Go.

Day-to-day versioning and builds use the scripts in `package.json`
(`npm run bump`, `bump:minor`, `bump:major`, `build:uat`,
`build:uat:android`, `build:store`, `build:store:android`) - see
[Section 8](#8-app-store--google-play-release-readiness).

---

## 4. What's here — project structure

```
app.config.js                    Expo config. Produces the UAT or Store
                                  variant from APP_VARIANT and reads the
                                  version from version.json (Gotcha #9)
eas.json                         EAS build/submit profiles
version.json                     Source of truth for the user-facing
                                  version (e.g. 1.0.0)
scripts/bump-version.js          Bumps version.json (and mirrors it into
                                  package.json) for the bump/build scripts
PRIVACY.md                       Privacy policy linked from both store
                                  listings - keep its "Last updated" date
                                  current when it changes

App.tsx                          Navigation entry point, ThemeProvider,
                                  font loading, the launch splash screen
                                  (held until fonts are ready), first-
                                  launch onboarding gate, and the
                                  app-wide badge-clearing listeners (see
                                  Section 5)

screens/
  HomeScreen.tsx                  The dashboard - all 6 widget previews,
                                   personalized title ("<Name>'s Base")
  OnboardingScreen.tsx            First-launch name entry, then an
                                   optional "want a quick tour?" prompt
                                   that links straight into About

  EventsScreen.tsx                Event Base    (widget 1)
  QuotesScreen.tsx                Quote Base    (widget 2)
  TasksScreen.tsx                 Task Base     (widget 3)
  HabitsScreen.tsx                Habit Base    (widget 4)
  AlertsScreen.tsx                Alert Base    (widget 5)
  ThoughtsScreen.tsx              Thought Base  (widget 6)

  SettingsScreen.tsx              Settings nav list
  ProfileSettingsScreen.tsx       Name
  ThemeSettingsScreen.tsx         Dark Mode, Font Size, accent color
  NotificationSettingsScreen.tsx  Enable/disable, Vacation Mode
  DataSettingsScreen.tsx          Backup export/import/reset
  AboutScreen.tsx                 What each widget does, how editing
                                   works, plus an info card (Version,
                                   Build, Storage)
  FAQScreen.tsx                   Common questions as a collapsible
                                   accordion (one open at a time), its
                                   own Settings page

lib/
  storage.ts                      Every piece of data logic - one
                                   function per action (addEvent,
                                   toggleTaskDone, getHabitReport, etc.)
                                   Read this file first to understand the
                                   data model.
  notifications.ts                Schedules/cancels local notifications,
                                   badge logic, permission handling - see
                                   Section 5 before touching this file
  theme.tsx                       App-wide theme via React Context -
                                   colors, dark mode, font scale,
                                   accentReadable - see Section 6
  responsive.ts                   iPad/tablet width-scaling helper used
                                   by every screen

types/models.ts                   Every TypeScript type and shared
                                   constant. Add a field here first when
                                   changing what an item stores.

components/
  AppText.tsx                     Drop-in replacement for RN's <Text> -
                                   auto-applies the Font Size setting and
                                   a default readable text color. Every
                                   screen imports Text from here, not
                                   from 'react-native'.

assets/
  icon.png                        App icon (1024x1024, no transparency)
  play-icon-512.png               Google Play icon (512x512)
  feature-graphic.png             Google Play Feature Graphic (1024x500)
```

Two more files live on the maintainer's machine and are deliberately
gitignored, so they are not in the public repo:
`Home-Base-App-Store-Info.md` and `Home-Base-Google-Play-Info.md` (every
store-listing field, ready to paste, plus review history).

### Where to make common changes

- **Change what a widget does or how it looks** → its screen file in
  `screens/`
- **Change what data an item stores** → add the field in
  `types/models.ts`, then add/update the matching function in
  `lib/storage.ts`
- **Change global colors, dark mode, or the accent system** →
  `lib/theme.tsx`
- **Change notification or badge behavior** → `lib/notifications.ts` —
  read [Section 5](#5-notifications--badge-behavior) first, several
  design decisions here look "wrong" until you know why
- **Change onboarding** → `screens/OnboardingScreen.tsx` and the gating
  logic in `App.tsx`'s `RootGate` component

---

## 5. Notifications & badge behavior

Alert Base schedules real local notifications via `expo-notifications` -
no backend, no push service. A few things about how this actually works
are worth knowing before changing anything in `lib/notifications.ts`:

**Recurrence uses calendar-accurate triggers.** Daily/weekly/monthly/
yearly repeats use Expo's `SchedulableTriggerInputTypes.DAILY` /
`WEEKLY` / `MONTHLY` / `YEARLY`, not a fixed-seconds repeat interval -
the latter would slowly drift from the actual calendar date over time
(a "yearly" reminder firing 365 days after whenever it happened to be
scheduled, not on the real anniversary).

**Permission is requested contextually, not on app launch.** Asking
immediately, before someone's seen anything, tends to get an automatic
"no." Instead, permission is requested the first time someone actually
sets up a notification (an Alert, or an Event's linked reminder). If
they'd already said no, the item still saves - a warning just points
them at Settings → Notifications instead of failing silently.

**Nothing schedules a notification without telling you, if it can't.**
`getAlertScheduleWarning()` checks two things before scheduling: whether
a "Notify" offset was actually picked, and whether the computed fire
time (alert time minus the offset) is already in the past. Either case
shows a plain-language warning instead of silently saving a reminder
that will never fire - this was a real bug, found and fixed after
testing showed alerts that looked correctly configured but never
notified.

**"None" was removed as a notify option on purpose.** Alerts exist to
alert you - a silently non-notifying "None" option was the actual root
cause of the bug above, and just confusing on top of that. Every timed
alert now defaults to "At the time" (0 minutes before) and always
notifies unless explicitly marked All Day.

**Events can auto-create a linked Alert.** The "Also set a reminder"
toggle in Event Base creates a real, separate Alert Base entry, editable
independently, that inherits the *event's own recurrence* - not an
assumption like "birthday = yearly." Editing or deleting the event keeps
the linked alert in sync automatically.

**The badge is intentionally a flat `1`, not a count.** This deserves
its own explanation because it looks like it could be "more correct,"
and isn't, for a real platform reason: local (non-push) notifications
have to be given a fixed badge number *at the moment they're scheduled*,
not when they actually fire. If several alerts are scheduled in advance
(the normal case - "remind me at 2, 3, and 4 o'clock," all set up in one
sitting), each one reads the same starting badge number, since none of
them have fired yet to change it. Multiple approaches were tried and
disproven by real device testing - counting scheduled notifications
(polluted by recurring alerts and stale test data), a separately-tracked
counter (drifted out of sync with the real device badge), and reading
the live badge count at schedule time (worked only if each alert was
created *after* the previous one had already fired, which isn't how
anyone actually uses a reminders app). A precise running count is
achievable on platforms like Teams or LinkedIn because a live server
computes it in real time at the moment of send - there's no equivalent
for a scheduled local notification with the app closed. Rather than show
a number that can be wrong, every alert sets the badge to a constant `1`
("something's waiting"), and clearing is handled thoroughly: on cold
launch, on returning to the foreground, and on receiving a notification
while already inside the app (all three needed - confirmed via testing
that any one alone leaves a gap).

---

## 6. Color accessibility

The app supports a user-selected accent color (10 options, including
White and Black) across both Light and Dark mode - which means the same
color has to stay legible in combinations that were never individually
designed for. A real WCAG audit (not a visual guess) found every single
accent color failed AA contrast (4.5:1) in at least one mode when used
as plain text, and the black-vs-white text-on-button picker was using a
crude brightness formula that was picking the *wrong* option for four
colors. The fix, in `lib/theme.tsx`:

- **`accentText`** - text sitting on top of a *filled* accent background
  (an active chip, a filled button). Picks whichever of black/white has
  the actual higher WCAG contrast ratio against that specific accent,
  not a brightness estimate.
- **`accentReadable`** - the accent color used as *plain text* on the
  screen's own background (back links, "•••" menus, Save buttons,
  badges). If the raw accent color doesn't hit 4.5:1 against the current
  background, this walks its HSL *lightness* up or down (preserving hue)
  until it does - so "Amber" picked as an accent still reads as
  recognizably amber, just a shade deep enough to actually be legible,
  rather than falling back to a generic black or white.
- **`accent`** stays the user's true, unmodified color choice - used for
  fills, swatches, and the habit slider tint, where contrast against a
  fixed background isn't the concern.

All 30 real combinations (10 colors × Light/Dark plain-text × button-fill
text) were verified passing after this fix, not just spot-checked.

**VoiceOver labeling and on-device verification are both complete.**
Every icon-only button (flower/house, every "•••" menu, every back button), every chip
and toggle (priority, recurrence, notify-offset, theme color, font size,
Yes/No habits, checkboxes), every slider, every list row, and every text
input across all 15 screens now carries a proper `accessibilityLabel` -
list rows in particular were rebuilt to read as one combined summary
("Mom's Birthday, July 15th, repeats yearly") instead of three or four
fragmented stops. **This has since been verified on a real device** -
every screen, every prompt, listened to with VoiceOver actually turned
on, alongside functional testing of each widget and the date/timezone
fix. Still open: a check against the system-level large-text settings
(iOS "Larger Text", Android "Font size"/"Display size"), which can go
further than this app's own Large font tier, and a TalkBack pass on
Android.

---

## 7. Known setup gotchas

Real issues hit during development, kept here so nobody has to
rediscover them from scratch.

### Gotcha #1: Node version

Node 22+ enabled experimental automatic TypeScript stripping. Some Expo
packages ship `.ts` source files, and Node refuses to strip types for
anything inside `node_modules` - hard crash on `npx expo start`:

```
Error [ERR_UNSUPPORTED_NODE_MODULES_TYPE_STRIPPING]: Stripping types is
currently unsupported for files under node_modules
```

Originally fixed by pinning Node 20 LTS specifically, through SDK 54-57.

**Update, SDK 58: Node 20 is no longer an option at all.**
`react-native@0.88.2`/`metro`'s declared `engines.node` range dropped
`^20.19.4` entirely - it's now `^22.13.0 || ^24.3.0 || >= 26.0.0` (at SDK
57 it was still `^20.19.4 || ^22.13.0 || ^24.3.0 || >= 25.0.0`). The
inclusion of `22.13+` in that SDK 57 range was a hint this crash might
already be fixed there, but that was never actually verified since the
SDK 57 dev environment just stayed on the already-working `20.20.2`.
There's no 20.x fallback anymore - SDK 58 requires Node 22.13+ (see
[Section 1](#1-prerequisites)). **Confirmed on a real Node 22.13+
install: `npx expo start` boots and bundles clean, so this crash is no
longer a concern.**

### Gotcha #2: ERESOLVE peer dependency errors

If `npm install` refuses to resolve the dependency tree, create a
`.npmrc` file in the project root:

```
legacy-peer-deps=true
```

Safe here - Expo's own installer (`npx expo install`) validates the
actual version set independently.

### Gotcha #3: Don't develop inside OneDrive

If the project folder lives inside a OneDrive-synced directory, OneDrive
tries to sync `node_modules` (tens of thousands of small files) while
npm writes to it - random "file not found" / "directory not empty"
errors, especially deleting `node_modules` to reinstall clean. Keep the
project somewhere plain, like `C:\Development\Home-Base`.

### Gotcha #4: Expo Go SDK mismatches

Apple's App Store review queue for the Expo Go app itself often lags
behind Expo's latest SDK release by several versions. "Project is
incompatible with this version of Expo Go" usually means the project's
SDK is newer than what's currently on the App Store, not a setup
mistake. Fix: `npx expo install expo@<older-version> --fix` to step the
project back to whatever SDK the App Store's Expo Go currently supports.
This project currently targets **SDK 58** (was SDK 54, then SDK 57;
upgraded each time once Expo Go dropped support for the previous one -
if Expo Go ever refuses SDK 58, that's the pattern repeating, not a new
problem).

### Gotcha #5: TypeScript files with JSX need `.tsx`, not `.ts`

Any file with JSX syntax (`<Component>` tags) must use `.tsx`.
`lib/theme.tsx` is named that way specifically because it renders a
`<Context.Provider>` - naming it `.ts` produces a build error the moment
JSX shows up in an otherwise-plain-logic file.

### Gotcha #6: `npm` ENOENT on `AppData\Roaming\npm`

```
npm error enoent ENOENT: no such file or directory, lstat
'C:\Users\<you>\AppData\Roaming\npm'
```

npm's global folder went missing (a Node reinstall that didn't fully set
up, antivirus/cleanup tooling, a profile hiccup). Fix: just recreate it -
`mkdir "C:\Users\<you>\AppData\Roaming\npm"` - then retry. If it
persists, check `npm config get prefix` points somewhere sensible.

### Gotcha #7: `npx expo start` offers to install a newer Expo than the project uses

```
Need to install the following packages:
expo@58.0.26
Ok to proceed? (y)
```

**Don't say yes.** This means `npx` couldn't find a *local* copy of Expo
in `node_modules` (usually because a previous `npm install` failed
partway through, often right after Gotcha #6) and is offering to fetch
whatever's newest on npm instead of the SDK this project actually
depends on (SDK 58, as of this writing) - accepting it can reintroduce
Gotcha #1's Node crash on an older Node. Fix: get
a clean `npm install` to finish successfully first, then `npx expo
start` should launch directly with no prompt at all.

### Gotcha #8: `expo-file-system`'s API completely changed in SDK 54

Most tutorials and AI-generated examples for `expo-file-system` use
`FileSystem.documentDirectory`, `FileSystem.writeAsStringAsync()`, and
`FileSystem.EncodingType` - none of that exists anymore as of the
version this project uses (`58.0.14`, matching the SDK 58 upgrade -
this same class-based shape already existed at SDK 54's `19.x`, so
nothing here needed to change across either the 54→57 or 57→58
upgrades). It was replaced with a class-based API:

```ts
import { File, Paths } from 'expo-file-system';

const file = new File(Paths.document, 'my-file.json');
file.create();
file.write(someString);   // synchronous, not a Promise
const text = await file.text(); // reading is still async
```
`write()`/`create()`/`delete()` are synchronous now, not
Promise-returning. If TypeScript says a property like
`documentDirectory` "does not exist on type," this is almost certainly
why - check the actually-installed version's own `.d.ts` files rather
than trusting an older example.

### Gotcha #9: Two bundle identifiers, one codebase

`app.config.js` (not `app.json` anymore) produces a different app
depending on the `APP_VARIANT` environment variable:

- **No env var set** (a plain `eas build`, or `eas build --profile
  production`, `preview`, or `development`) → UAT variant,
  `com.JHarvey.HomeBase`, named "Home Base (UAT)." This is every normal
  build and always has been - nothing about day-to-day building changed.
- **`APP_VARIANT=production`** (only ever set by `eas build --profile
  store`, per `eas.json`) → Store variant, `com.JHarvey.HomeBaseStore`,
  named "Home Base: Plans & Habits" (the real public name). Only ever
  run this profile when actually submitting to a store.

Both variants share one EAS project and one `projectId` - it's not
"two separate projects," just two different bundle identifiers the same
project can produce, which is Expo's own recommended pattern for this
exact situation (a TestFlight-only build and a real Store build that
need to coexist without overwriting each other on a device, or getting
mixed up in App Store Connect).

### Gotcha #10: `npx expo install --fix` can't self-edit `app.config.js`

Upgrading a native module that ships an Expo config plugin (e.g.
`@react-native-community/datetimepicker`, `expo-sharing`) sometimes
requires that plugin be registered in the `plugins` array so it runs
during prebuild/EAS build. `expo install --fix` normally adds this
automatically - but only for a static `app.json`. Against this project's
`app.config.js` (needed for the UAT/Store variant logic - see Gotcha #9)
it can't safely rewrite a JS file, so it fails outright instead:

```
Cannot automatically write to dynamic config at: app.config.js
Add the following to your Expo config

{
  "plugins": [
    "@react-native-community/datetimepicker",
    "expo-sharing"
  ]
}
```

Fix: add the missing entries to the existing `plugins: [...]` array in
`app.config.js` by hand (plain string entries, same as `'expo-font'`
already there), then re-run `npx expo install --fix` - it proceeds
normally once the file no longer needs edits it can't make itself. Any
future SDK upgrade that adds or updates a config-plugin-carrying package
will hit this the same way; check the `expo install --fix` output for
this exact error rather than assuming a silent success.

### Gotcha #11: `SafeAreaView` has two completely different sources, and the wrong one is invisible on iOS

`import { SafeAreaView } from 'react-native'` and
`import { SafeAreaView } from 'react-native-safe-area-context'` are two
unrelated components with the same name. The plain `react-native` one
is iOS-only in practice (it does nothing useful on Android), so a screen
built and tested only on an iPhone simulator/device looks completely
fine even when every single screen is using the wrong import - this is
exactly what happened here: all 15 screens imported `SafeAreaView` from
`'react-native'`, and it took a real Android tester to surface it
(header text and the status bar clock/icons overlapping, buttons
unclickable underneath the status bar). Fix: always import
`SafeAreaView` from `'react-native-safe-area-context'` - never from
plain `'react-native'` - and don't trust that it "looks fine" without
checking on a real Android device at least once.

### Gotcha #12: `Modal` renders outside the screen's own `SafeAreaView`, and needs its own back-button wiring

Two related Android-only bugs, also only caught by a real device tester:

1. React Native's `Modal` component renders as a separate native layer,
   entirely outside whatever `SafeAreaView` hierarchy the screen
   underneath it has - so fixing Gotcha #11 at the screen level does
   nothing for content inside an open `Modal`. Every editor modal
   (Alert/Event/Habit×2/Quote×3/Task/Thought - 9 total) had its own
   hardcoded `paddingTop: Platform.OS === 'ios' ? 60 : 24` guess instead
   of real safe-area insets, which left Cancel/Save buttons caught
   behind Android's status bar and unclickable. Fix: wrap each modal's
   content in its own `SafeAreaView` (from
   `react-native-safe-area-context`) and drop the hardcoded padding.
2. None of those same 9 modals had `onRequestClose`, which Android
   specifically requires to route the hardware/on-screen back button -
   without it, the back button silently does nothing while a modal is
   open, with no way to back out (compounding bug #1, since Cancel was
   also unreachable). Fix: every `<Modal>` needs
   `onRequestClose={() => setShowX(false)}` wired to that modal's own
   existing cancel-state setter, even though iOS never needed it.

Both are a direct consequence of the same root cause: this project's
entire first round of device testing happened on iOS, where neither bug
is visible at all. Any new modal or screen added going forward should
assume Android testing is required, not optional, for anything involving
`SafeAreaView` or `Modal`.

### Gotcha #13: Recurring items show the next date, not the date you picked

A yearly event or alert created in 2026 still has `2026-09-15` stored
as its date - that original "anchor" is what editing and the local
notification schedule (a true repeating trigger) are built on. The
lists used to print that stored date, so recurring items looked stale
once the anchor passed. The Events and Alerts rows now show
`nextOccurrenceDate()` (in `lib/storage.ts`) instead, and alerts sort by
it. Never overwrite the stored anchor date to "roll it forward" - that
would break editing and re-scheduling. Anything new that lists
recurring items should call `nextOccurrenceDate()` for display.

### Gotcha #14: Bottom-of-form text fields hide behind the keyboard

The editor modals are `ScrollView` forms inside a `KeyboardAvoidingView`.
That shrinks the form for the keyboard, but a multiline field that is the
last thing in the form then sits exactly at the keyboard's edge with
only a sliver showing. The Alert notes, Event description, Task notes
and Quote notes fields now have bottom scroll padding plus an
`onLayout`/`onFocus` pair that scrolls the focused field near the top of
the visible area. Any new editor with a text field low in the form needs
the same treatment.

---

## 8. App Store / Google Play release readiness

Current status, as of the 1.0 release:

- **Bundle identifiers**: `app.json` was replaced with `app.config.js`,
  which produces two real, separate builds from this one codebase - UAT
  (`com.JHarvey.HomeBase`, every normal `eas build`) for TestFlight and
  testing, and Store (`com.JHarvey.HomeBaseStore`, only via
  `eas build --profile store`) reserved for actual App Store / Google
  Play releases. Both permanent once Apple/Google register
  them, so chosen deliberately.
- **`ios.supportsTablet`**: was `false` - meaning the app only ever ran
  in iPhone-compatibility mode on iPad, so the tablet-width work done
  earlier in this project never actually rendered on a real device.
  Fixed to `true` in the same `app.config.js` change above (this also
  triggered Apple's 13" iPad screenshot requirement, since a tablet-
  capable binary gets reviewed on tablet too).
- **App icon**: finalized - a sage-green house outline with a black
  play-button "door," on the app's own cream background color
  (`#F7F3EC`), matched consistently across the icon, the in-app Cream
  theme option, and the Android adaptive icon background, plus the
  separate 512×512 Play Store icon size and the 1024×500 Play Store
  Feature Graphic (both Android-only asset requirements with no Apple
  equivalent).
- **Privacy**: `PRIVACY.md` (linked from both store listings) says
  what the app really does - no account, no network requests, no
  analytics or ads, everything on-device, notifications scheduled
  locally. Update its "Last updated" date whenever it changes. The app
  adds only the standard notification permissions on Android (post
  notifications, re-schedule after reboot).
- **Data safety**: full export/import backup system plus a two-step-
  confirm "Reset App Data," both in Settings → Data, tested working
  end-to-end (export → reset → restore, confirmed data and theme
  settings both come back correctly).
- **Notifications**: working and tested on-device - see
  [Section 5](#5-notifications--badge-behavior) for the badge design
  decisions specifically.
- **Accessibility**: color contrast pass complete and verified; VoiceOver
  labeling complete and verified on-device across all 15 screens (see
  [Section 6](#6-color-accessibility)).
- **Android-specific bugs**: a real Android tester found and confirmed
  fixes for the `SafeAreaView` header-overlap bug and the modal
  Cancel/Save/back-button bug - see
  [Gotcha #11](#gotcha-11-safeareaview-has-two-completely-different-sources-and-the-wrong-one-is-invisible-on-ios)
  and [#12](#gotcha-12-modal-renders-outside-the-screens-own-safeareaview-and-needs-its-own-back-button-wiring).
- **TypeScript**: `npx tsc --noEmit` currently returns zero errors
  across the whole project (re-verified after the SDK 58 upgrade).
- **Splash screen**: configured - shows the app icon (logo on the
  established cream background) via `expo-splash-screen`, held on screen
  until fonts have finished loading rather than a fixed timer, so there's
  no flash of the wrong font underneath it.
- **Apple App Store**: released (1.0 live). Full 1.0 metadata (description,
  keywords, privacy questionnaire, Copyright, Content Rights
  Information, screenshots for both iPhone and 13" iPad, **9+** age
  rating, "Made for Kids" off) is recorded in
  `Home-Base-App-Store-Info.md` (gitignored, not in this repo
  publicly). The first review pass came back twice - once as a
  standard Guideline 2.1 information request (answered with a screen
  recording plus a written Q&A) and once flagged for the Kids Category
  because of an accidental "Made for Kids" toggle under Age Rating,
  which had nothing to do with the app's real Productivity/Lifestyle
  category - fixed, and both exchanges are kept in that doc's
  Sections 13-14 for reference.
- **Google Play Console**: **not yet released.** Store-variant build pipeline and full
  listing metadata are done (`com.JHarvey.HomeBaseStore`,
  `npm run build:store:android`, producing an `.aab`; description,
  Tags, Content Rating, Target Audience and Content, Data Safety form,
  Feature Graphic, exact-ratio phone screenshots) - see
  `Home-Base-Google-Play-Info.md` (also gitignored). Google requires a
  one-time developer identity verification and physical Android device
  verification before a first release. Uploads are manual (`.aab`
  through Play Console's web UI) until a Google service-account key is
  set up for `eas submit`.
- **`eas-cli` / build pipeline**: fully set up and exercised for real -
  the `build:*` scripts below wrap the `eas build` commands for both
  variants, and `eas submit --profile store` (using `ascAppId` from
  `eas.json`) handles App Store Connect uploads.
- **Versioning**: the user-facing semantic version (what shows in
  TestFlight/the App Store/Play Console) lives in `version.json`, not
  hardcoded in `app.config.js` - EAS's own `autoIncrement` (see
  `eas.json`) only ever bumps the separate internal build number, never
  this. `npm run build:uat` / `build:uat:android` / `build:store` /
  `build:store:android` each bump the patch version via
  `scripts/bump-version.js` (through `npm run bump`) before kicking off
  the matching `eas build`; run `npm run bump:minor` or `bump:major` by
  hand first if a build should land on a different version tier. Same
  pattern and script names as League Base and Cooking Base.

---

## 9. Roadmap (genuinely open, not yet built)

- **In-app search** - once Quote Base or Thought Base have enough
  entries that scrolling to find one gets annoying. Not needed yet with
  light data.
- **A cap on Habit Report history** - every habit logs a new entry every
  day, indefinitely, with no cleanup yet. Fine for a long while, worth
  capping (e.g. last 90 days) eventually so storage doesn't grow forever.
- **Real native iOS home-screen widgets** - not just the in-app
  dashboard, an actual widget on the phone's home screen. A meaningfully
  bigger project on top of Expo, not a quick add.
- **Timezone handling** for recurring events and habit resets - untested
  if the app is ever used while traveling across timezones. Testers are
  all currently in one timezone, so this is only realistically checkable
  once/if the app reaches people in others.
- **Real iPad screenshots** - the current 13" iPad set is the iPhone
  shots letterboxed to the iPad frame, since no physical iPad was
  available. Swap in genuine iPad captures if one becomes available.
- **Android accessibility verification** - a TalkBack pass and a check
  against Android's own font/display size settings (the iOS VoiceOver
  pass is done; this is its Android counterpart).
- **Automated Android submission** - set up a Google service-account key
  so `eas submit --platform android --profile store` can replace the
  manual `.aab` upload.
