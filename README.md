# Bones Turnip Driver

[English](#english) · [한국어](#한국어)

---

## English

Bones Driver is a build of **Mesa Turnip**, the open source Vulkan driver for Qualcomm Adreno GPUs, made for emulation on Android handhelds and phones.

Download it from [Releases](../../releases).

### Versions

| Version | What it is |
|---|---|
| **Stable** | Mesa Turnip with no source changes, compiled with `-O3` and tuned for Snapdragon CPUs. Start with this one. |
| **Nightly** | Stable plus one change: images created with a list of view formats keep UBWC (Adreno's framebuffer compression) instead of turning it off. This can give more performance in emulators. If a game shows broken graphics or wrong colors, go back to Stable. |

Both are based on Mesa 26.3.0-devel (commit `b9a2bf372bf`). The Nightly change is in [`ubwc_list.patch`](ubwc_list.patch).

### Supported devices

- **GPU:** Qualcomm Adreno 6xx and 7xx
  - Snapdragon 8 Gen 3 (Adreno 750)
  - Snapdragon 8 Gen 2 (Adreno 740)
  - Snapdragon 8 Gen 1 / 8+ Gen 1 (Adreno 730)
  - Snapdragon 888 / 888+ (Adreno 660)
  - Snapdragon 865 / 865+ / 870 (Adreno 650)
  - Snapdragon 855 / 855+ / 860 (Adreno 640)
  - Other Adreno 6xx chips supported by Turnip
- **Android:** 13 or newer
- **Not supported:** Exynos, MediaTek Dimensity and other phones with Mali or Xclipse GPUs

### How to use

The zip is in the standard Adrenotools format (`meta.json` + driver `.so`). In any emulator that has a custom GPU driver option, pick the zip without unpacking it. Then select the driver for the whole emulator or for one game.

Examples of emulators with this option: Cemu Bones, Dolphin, and Eden, Citron, Sudachi and other Switch emulators.

### License

Mesa is under the MIT license, see [LICENSE](LICENSE). Mesa source: <https://gitlab.freedesktop.org/mesa/mesa>

---

## 한국어

Bones Driver는 퀄컴 Adreno GPU용 오픈소스 Vulkan 드라이버인 **Mesa Turnip**을 안드로이드 휴대용 게임기와 폰의 에뮬레이션용으로 빌드한 드라이버입니다.

[Releases](../../releases)에서 받을 수 있습니다.

### 버전

| 버전 | 설명 |
|---|---|
| **Stable** | 소스 수정 없는 Mesa Turnip입니다. `-O3`로 컴파일했고 스냅드래곤 CPU에 맞춰 튜닝했습니다. 먼저 이 버전을 쓰세요. |
| **Nightly** | Stable에 수정 하나를 더했습니다. 여러 뷰 포맷 목록을 가진 이미지도 UBWC(Adreno의 프레임버퍼 압축)를 끄지 않고 유지합니다. 에뮬레이터에서 성능이 더 나올 수 있습니다. 게임 화면이 깨지거나 색이 이상하면 Stable로 돌아가세요. |

두 버전 모두 Mesa 26.3.0-devel(커밋 `b9a2bf372bf`) 기반입니다. Nightly의 수정 내용은 [`ubwc_list.patch`](ubwc_list.patch)에 있습니다.

### 지원 기기

- **GPU:** 퀄컴 Adreno 6xx, 7xx
  - 스냅드래곤 8 Gen 3 (Adreno 750)
  - 스냅드래곤 8 Gen 2 (Adreno 740)
  - 스냅드래곤 8 Gen 1 / 8+ Gen 1 (Adreno 730)
  - 스냅드래곤 888 / 888+ (Adreno 660)
  - 스냅드래곤 865 / 865+ / 870 (Adreno 650)
  - 스냅드래곤 855 / 855+ / 860 (Adreno 640)
  - Turnip이 지원하는 그 밖의 Adreno 6xx 칩
- **안드로이드:** 13 이상
- **지원 안 함:** 엑시노스, 미디어텍 디멘시티 등 Mali·Xclipse GPU를 쓰는 기기

### 사용법

zip 파일은 표준 Adrenotools 형식(`meta.json` + 드라이버 `.so`)입니다. 커스텀 GPU 드라이버 기능이 있는 에뮬레이터에서 압축을 풀지 말고 zip 파일 그대로 고르세요. 그다음 에뮬레이터 전체나 게임별로 드라이버를 선택하면 됩니다.

이 기능이 있는 에뮬레이터 예: Cemu Bones, Dolphin, 그리고 Eden, Citron, Sudachi 같은 스위치 에뮬레이터.

### 라이선스

Mesa는 MIT 라이선스입니다. [LICENSE](LICENSE)를 보세요. Mesa 소스: <https://gitlab.freedesktop.org/mesa/mesa>
