# Focus Timer

HarmonyOS smart watch Pomodoro timer: start, stop, reset or skip focus and break sessions on a progress ring, with four programs (Pomodoro, Deep Work, Sprint, Study), intensity levels, session tags, a daily goal gauge, streaks, 15 achievements, a 4-7-8 breathing exercise, break activity suggestions, motivational quotes, six color themes, an onboarding flow and statistics drawn on Canvas (bar and pie charts, 14-week heatmap, cycle diagram). Sessions are stored in a relational database. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; `Navigation` with a `navDestination` builder in `NavigationContainer.ets` (no route map file) |
| SDK | HarmonyOS 5.0.2(14), target and compatible (`build-profile.json5`) |
| Kits | ArkData (`relationalStore`), ArkUI (Canvas, Gauge, DataPanel, Marquee, `@ohos.arkui.advanced.Counter`), Crypto Framework (random quotes), Ability Kit, Core File Kit (backup extension) |
| Permissions | None declared |
| Bundle | `com.hmosdemos.wearable.focus_timer` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/NavigationContainer.ets` | Only routed page; opens `Onboarding` until `onboardingComplete`, then `Index`; maps names to pages |
| `entry/src/main/ets/pages/Index.ets` | Timer ring and controls, links to Settings and Stats |
| `entry/src/main/ets/pages/OnboardingPage.ets`, `SettingsPage.ets`, `StatsPage.ets`, `AchievementsPage.ets`, `ProgramListPage.ets` | Feature pages |
| `entry/src/main/ets/model/Timer.ets` | 1-second `setInterval` countdown with an end callback |
| `entry/src/main/ets/model/ProgramTemplate.ets`, `Program.ets`, `IntensityModel.ets`, `TagModel.ets`, `ThemeModel.ets`, `Achievement.ets` | Presets and definitions |
| `entry/src/main/ets/service/DbService.ets` | RDB `FocusTimer.db`: `sessions` and `daily_stats` tables |
| `entry/src/main/ets/service/AchievementService.ets`, `StreakTracker.ets` | Badge unlocks and streaks |
| `entry/src/main/ets/components/` | Rings, charts, heatmap, dialogs, breathing, break suggestions, pickers |
| `entry/src/main/ets/entryability/EntryAbility.ets` | `PersistentStorage.persistProp` for every setting (theme, intensity, goals, streaks, achievement progress ...) |

## State

- Settings, goals, streaks and achievement progress are AppStorage keys persisted with `PersistentStorage` in `EntryAbility`; add new persistent keys there.
- Session history and daily totals go to the RDB tables through `DbService.getInstance()`.
- The timer runs only while the app is in the foreground; there is no background task or reminder.

## Build and run

1. Open the repository root in DevEco Studio 5.0.2 or later; the first sync runs `ohpm install` (no third-party packages).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use automatic signing or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- New pages: add a branch in `NavigationContainer.routerMap` and push with `pageInfos.pushPathByName`.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS". The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
