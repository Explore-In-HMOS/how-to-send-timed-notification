# How to use notification

HarmonyOS smart watch codelab for timed notifications with agent-powered reminders: one switch row with a bell symbol. Turning the switch on publishes an alarm reminder through `reminderAgentManager` for one minute from now ("Keep Calm" / "Do not forget to smile :)", 5 s ring, a Close button); turning it off cancels it. On start the app asks the user to enable notifications if they are off. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`); hvigor model 5.1.0 |
| Kits | Background Tasks Kit (`reminderAgentManager`), Notification Kit (`notificationManager`), Ability Kit, Basic Services Kit |
| Permissions | `ohos.permission.PUBLISH_AGENT_REMINDER` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Switch row (`Toggle`, `SymbolGlyph` bell), notification enable request in `aboutToAppear` |
| `entry/src/main/ets/viewmodel/Reminder.ets` | `@Observed` `Reminder`: `reminderOpen` linked to AppStorage; the setter publishes or cancels the reminder |
| `entry/src/main/ets/entryability/EntryAbility.ets` | `PersistentStorage.persistProp` for `reminderOpen` and `reminderId` (in the `loadContent` callback) so the switch state and reminder ID survive restarts |

## Reminder notes

- The reminder is `REMINDER_TYPE_ALARM` with the hour and minute of "now + 1 minute" and `daysOfWeek: [1..7]`, so after the first alert it repeats daily at that time until cancelled.
- `notificationId: 1` is fixed: a new reminder with the same ID replaces the earlier one. Slot type is `SOCIAL_COMMUNICATION`.
- `wantAgent.pkgName` is `com.sample.timednotification`, not this app's bundle name (`com.hmosdemos.wearable.how_to_send_timed_notification`); set it to the real bundle name if tapping the notification should open the app.
- `Reminder` calls `AppStorage.link('reminderOpen')` when `Index` is created, while the keys are persisted only in the `loadContent` callback; keep the persisted keys in place before the page reads them if you move this code.
- Reminders need notifications enabled for the app; the system also limits how many reminders one app can publish.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch, allow notifications, turn the switch on and wait one minute. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
