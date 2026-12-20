# How To Build Focus Accessibility

HarmonyOS smart watch codelab for a UI that is fully usable with the Digital Crown, without touch. Four screens, chained in order, each built on an `ArcList` where the centered item gets focus as the crown turns: MainPage (`FocusController` `requestFocus` by id, `clearFocus`, `activate`), FocusControlPage (`focusable`, `defaultFocus`, `tabIndex`, `focusBox`, `focusOnTouch`, one item deliberately unfocusable), EventPage (focus-driven color feedback) and AccessibilityPage (slider plus a toggle that uses `onAccessibilityFocus` and `onAccessibilityActionIntercept` to ask for confirmation before a screen reader click changes state). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `NavPathStack` singleton, state management V2 (`@ObservedV2`, `@Trace`) |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`ArcList`, `ArcListItem`, `FocusController`, `LengthMetrics`, `ColorMetrics`), Ability Kit, Basic Services Kit (`BusinessError`) |
| Permissions | None |
| Bundle | `com.hmosdemos.wearable.how_to_build_focus_accessibility` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host, route builder, pushes `MainPage` on appear; back on `MainPage` calls `terminateSelf` |
| `entry/src/main/ets/pages/MainPage.ets` | Jump focus to a target id, clear focus, link to the next page |
| `entry/src/main/ets/pages/FocusControlPage.ets` | Focus properties demo with a custom `FocusBoxStyle` |
| `entry/src/main/ets/pages/EventPage.ets` | Focus event color feedback |
| `entry/src/main/ets/pages/AccessibilityPage.ets` | Slider and intercepted toggle with an alert dialog |
| `entry/src/main/ets/viewmodels/FocusListViewModel.ets` | Maps the `ArcList` center index to a focus id and calls `requestFocus` |
| `entry/src/main/ets/viewmodels/AccessibilityViewModel.ets` | Same mapping plus toggle, slider and intercept state |
| `entry/src/main/ets/utils/FocusNavigatorUtil.ets` | `requestFocus`/`clearFocus` wrappers that turn errors 150001, 150002, 150003 into messages |
| `entry/src/main/ets/services/NavigationService.ets` | `Page` enum and navigation helpers |
| `entry/src/main/ets/utils/GlobalContext.ets` | Holds the ability context saved in `EntryAbility.onCreate` |

## How focus follows the crown

- Each page calls `getFocusController().activate(true, false)` in `aboutToAppear` and `activate(false)` in `aboutToDisappear`; keep the pair when adding pages.
- The `ArcList` sets `digitalCrownSensitivity(CrownSensitivity.MEDIUM)`; its center index change drives `requestFocus` on the matching component id. An empty id in the view model's list means "no focus target" for that row.
- `requestFocus` fails if the id is not on the tree or has an unfocusable ancestor; check the returned message instead of assuming success.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch (crown input and the screen reader need real hardware for a full test). Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
