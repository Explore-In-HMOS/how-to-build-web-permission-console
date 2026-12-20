# How to Build Web Permission Console

HarmonyOS smart watch codelab that hosts a local weather widget (`rawfile/demo/index.html` + `demo.js`) in an ArkWeb `Web` component and handles everything the page asks for: geolocation requests (`onGeolocationShow`, `JsGeolocation.invoke` with allow, deny and retain) and the per-origin store (`GeolocationPermissions` allow, delete, delete all, check, list), microphone requests from `getUserMedia` (`PermissionRequest.grant`/`deny`), `console.*` capture into a native console panel (`onConsole`), JavaScript `alert`/`confirm`/`prompt` resolved in a native overlay (`JsResult`), and main-frame load errors classified with `WebNetErrorList`. The UI is a `Swiper` of six pages: the web view, a controls page that triggers each demo with `runJavaScript`, the console, geolocation, permission/dialog history, and the network error banner. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, state management V2 (`@ComponentV2`, `@Local`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkWeb (`webview`, `GeolocationPermissions`, `@ohos.web.netErrorList`), Ability Kit (`abilityAccessCtrl`), Basic Services Kit |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.APPROXIMATELY_LOCATION`, `ohos.permission.LOCATION`, `ohos.permission.MICROPHONE` (the last three requested at runtime, `inuse`) |
| Third-party packages | None |
| Tests | `entry/src/test/NetErrorClassifier.test.ets` (local unit tests, hypium) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/WebHost.ets` | Only page: `canIUse('SystemCapability.Web.Webview.Core')` guard with fallback, runtime permission request, `Web` callbacks, `Swiper` of panels, dialog and permission overlays |
| `entry/src/main/ets/model/WebHostState.ets` | Pending geolocation, permission and JS dialog requests and their resolution; `GeolocationPermissions` calls; last net error |
| `entry/src/main/ets/model/WebConsoleStore.ets` | Bounded buffer of captured console messages |
| `entry/src/main/ets/model/NetErrorClassifier.ets` | Maps `WebNetErrorList` codes to categories (DNS, connection, timeout, TLS, ok, unknown) and colors |
| `entry/src/main/ets/model/PermissionsHelper.ets` | `requestPermissionsFromUser` for location and microphone |
| `entry/src/main/ets/components/` | `ConsolePanel`, `GeolocationPanel`, `PermissionDialogPanel`, `NetErrorBanner` |
| `entry/src/main/resources/rawfile/demo/` | The web page; `demo.js` has one `trigger*` function per capability, the net error demo navigates to an `.invalid` host |

## Before it runs

- The ArkWeb `Web` component may be missing on wearable devices; the page then shows only the fallback screen. The README suggests a phone or tablet target to exercise the callbacks live, but `deviceTypes` lists only `wearable`.
- No placeholders; the page is local and the net error demo fails deterministically even offline.

## How web requests are handled

- Every JS dialog handler returns `true` and stores the `JsResult`; the overlay must call `handleConfirm`, `handleCancel` or `handlePromptConfirm`, or the page blocks.
- A pending `JsGeolocation` or `PermissionRequest` stays in `WebHostState` until the user answers; keep exactly one pending request of each kind.
- Controls call `runJavaScript('<fn>()')` only after `onPageEnd`; new triggers need a matching function in `demo.js`.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (SDK 6.0.1(21)).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized (the current title still has a lowercase "to").
- Keep `requestPermissions` in `module.json5` and `RUNTIME_PERMISSIONS` in `PermissionsHelper.ets` in sync.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
