# Hayul Patches

**한국어** · [English](README.en.md)

Hayul Patches는 카카오톡(`com.kakao.talk`)과 Termux(`com.termux`)가 같은 사용자 ID(UID)를 공유하도록 설정하는 Morphe 패치 모음입니다.
두 앱만 지원하며, [ye-seola/Hayul](https://github.com/ye-seola/Hayul)의 `patcher.dex`를 사용합니다.

[Morphe에 저장소 추가](https://morphe.software/add-source?github=huni-ee/hayul-patches)

직접 추가하려면 Morphe Manager에 저장소 주소 `https://github.com/huni-ee/hayul-patches`를 입력하세요.

## 필수 패치

두 앱에 아래 세 패치를 모두 적용하세요. 패치 이름은 Morphe Manager에 표시되는 영문 그대로입니다.

| 패치 | 기능 |
|---|---|
| Provide Original app certificate | 앱의 원본 서명 인증서를 패치된 APK에 저장합니다. |
| Spoof app signature | 앱이 자신의 서명을 확인할 때 원본 서명 인증서를 반환합니다. |
| Add shared user ID | 두 앱에 같은 UID를 설정해 서로의 앱 데이터에 접근할 수 있게 합니다. |

## 지원 앱 및 버전

<!-- PATCHES_START EXPANDED -->

| # | 앱 | 패치 수 | 지원 버전 | 패키지 |
|---|---|---|---|---|
| 1 | KakaoTalk | 3 | `26.10.1` | `com.kakao.talk` |
| 2 | Termux | 3 | `googleplay.2026.10.09` | `com.termux` |

<!-- PATCHES_END -->

## 설치 전 확인 사항

**두 앱이 UID를 공유하려면 패치한 APK 두 개를 같은 키로 서명해야 합니다.**

패치하면 앱의 UID와 서명이 바뀌므로 기존 앱 위에 설치되지 않을 수 있습니다. **기존 앱을 삭제하면 앱 데이터도 삭제됩니다.** 먼저 필요한 데이터를 백업하세요.

Termux:API 등 기존 Termux 플러그인은 UID 그룹과 서명 요구 사항이 달라 지원하지 않습니다.

## 원본 Hayul과 다른 점

기기 제조사, 모델, `PRODUCT` 값을 변경하지 않으며 WebView 서비스에 훅을 적용하지 않습니다.
PackageManager 훅은 앱이 자기 패키지를 조회할 때만 원본 서명 인증서를 반환합니다. WebView 제공자를 포함한 다른 패키지의 서명은 그대로 유지됩니다.

## 빌드

빌드 환경을 준비하려면 [Morphe 개발 환경 설정 안내](https://github.com/MorpheApp/morphe-patcher/blob/main/docs/2_1_setup.md#-prepare-the-environment)를 참고하세요.

## 원본 및 참고 도구

- [HayulBasicStub](https://github.com/ye-seola/HayulBasicStub)
- [SigKill](https://github.com/xxxyanchenxxx/SigKill)
- [Morphe Patcher](https://github.com/MorpheApp/morphe-patcher)
