# Hayul Patches

[Korean](README.md) · **English**

Hayul Patches is a set of Morphe patches that lets KakaoTalk (`com.kakao.talk`) and Termux (`com.termux`) share an Android user ID (UID).
It supports only these two apps and uses `patcher.dex` from [ye-seola/Hayul](https://github.com/ye-seola/Hayul).

[Add this source to Morphe](https://morphe.software/add-source?github=huni-ee/hayul-patches)

To add the source manually, enter `https://github.com/huni-ee/hayul-patches` in Morphe Manager.

## Required patches

Apply all three patches to both apps. The names below match the labels in Morphe Manager.

| Patch | What it does |
|---|---|
| Provide Original app certificate | Saves the app's original signing certificate in the patched APK. |
| Spoof app signature | Returns the original signing certificate when the app checks its own signature. |
| Add shared user ID | Gives both apps the same UID so they can access each other's data. |

## Supported apps and versions

<!-- PATCHES_START EXPANDED -->

| # | App | Patches | Supported version | Package |
|---|---|---|---|---|
| 1 | KakaoTalk | 3 | `26.10.1` | `com.kakao.talk` |
| 2 | Termux | 3 | `googleplay.2026.10.09` | `com.termux` |

<!-- PATCHES_END -->

## Before installing

**Sign both patched APKs with the same key so the apps can share a UID.**

Patching changes each app's UID and signature, so you may be unable to install a patched APK over an existing installation. **Uninstalling an app also deletes its data.** Back up any data you need first.

Existing Termux plugins such as Termux:API are unsupported because they have different UID group and signing requirements.

## Differences from the original Hayul

These patches leave the device manufacturer, model, and `PRODUCT` values unchanged and do not hook the WebView service.
The PackageManager hook returns the original signing certificate only when an app queries its own package. Signatures for other packages, including the WebView provider, stay unchanged.

## Building

See the [Morphe development environment guide](https://github.com/MorpheApp/morphe-patcher/blob/main/docs/2_1_setup.md#-prepare-the-environment) for build prerequisites.

## Sources and related tools

- [HayulBasicStub](https://github.com/ye-seola/HayulBasicStub)
- [SigKill](https://github.com/xxxyanchenxxx/SigKill)
- [Morphe Patcher](https://github.com/MorpheApp/morphe-patcher)
