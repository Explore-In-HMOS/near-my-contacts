# NearMyContacts

HarmonyOS smart watch app with a login page, a list of random people fetched from `https://randomuser.me` and a favorites page stored in a relational database. The user enters how many people to load; swiping a row shows a heart button that saves or removes the favorite. The sample shows Remote Communication Kit sessions with interceptors, `ArcList` and an RDB helper. It does not read the watch's contacts or location. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`); model version 5.1.0 |
| Kits | Remote Communication Kit (`rcp`), Network Kit (`http`), ArkData (`relationalStore`, `preferences`), ArkTS (`taskpool`, `url`), ArkUI (`ArcList`) |
| Permissions | `ohos.permission.INTERNET` |
| Tested on | Huawei Watch 5 (README) |
| Bundle name | `com.hmosdemos.wearable.near_my_contacts` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Login form, `http` POST to `/auth/login`, hosts `Navigation` |
| `entry/src/main/ets/pages/Listing.ets` | People list, `rcp` session with interceptors, favorite toggle, refresh, logout |
| `entry/src/main/ets/pages/Detail.ets` | Favorites list; tapping a row deletes it |
| `entry/src/main/ets/service/DBHelper.ets`, `DBService.ets` | Singleton over `relationalStore`: insert, delete by name, query all |
| `entry/src/main/ets/common/DBConstants.ets` | `user.db`, table `UserInfo` (column is spelled `adress`) |
| `entry/src/main/ets/common/utils/Preferences.ets` | Login token store |
| `entry/src/main/ets/model/` | `UserRDB` (stored row) and `RandomUserResponse` (API response) |
| `entry/src/main/resources/base/element/string.json` | API base URLs: `dummyjson`, `freeapi` |

## Before it runs

- The watch needs internet access; the app depends on the public services `dummyjson.com` (login) and `randomuser.me` (people).
- The login form is prefilled with the public DummyJSON demo account.
- Both request URLs are built as `$r('app.string...') + '/path'`. `$r` returns a `Resource` object, not text; resolve it with `resourceManager.getStringSync` before relying on the requests.

## Data flow

- `EntryAbility.onCreate` calls `DBHelper.init(context)`; `getInstance()` throws before that.
- `ResponseCachingInterceptor` caches by URL for the life of the process, so Refresh with the same count returns the same people.
- `RequestUrlChangeInterceptor` cuts the count to 2 on a slow network; the network state is simulated with `NetworkQualityProvider(true)`.
- Favorites are deleted by first name, so people who share a first name are removed together.
- The login result only checks for a transport error and the token is never saved, so the user logs in on every start.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
