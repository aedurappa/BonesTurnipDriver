# Bones Turnip Driver

[English](#english) · [한국어](#한국어)

---

## English

Bones Driver is a build of **Mesa Turnip**, the open source Vulkan driver for Qualcomm Adreno GPUs, made for emulation on Android handhelds and phones.

Download it from [Releases](../../releases).

### Versions

| Version | What it is |
|---|---|
| **Stable** | Built from the current Mesa development code (27.0-devel), with the newest Turnip fixes and support for Adreno 8xx (Snapdragon 8 Elite and newer). The whole driver is compiled with `-O3` and tuned for the Cortex-X3 class cores of recent Snapdragon chips, to cut the CPU time the driver spends recording and submitting work. Best compatibility, recommended for most games. |
| **Nightly** | Everything in Stable, plus an emulator-focused change: textures that list several view formats keep UBWC, the Adreno bandwidth compression that the stock driver turns off for them. Emulators create most textures this way, so this saves memory bandwidth in many games. If a game shows broken graphics or wrong colors, use Stable for it. |

Both are based on Mesa 27.0-devel (main `dbfb907`, MIT) and use optimization and compatibility patches from Turnip Duo (MIT). They also have the Adreno 8xx support in [`a8xx_support.patch`](a8xx_support.patch), adapted from [Banners-Turnip](https://github.com/The412Banner/Banners-Turnip), and the shader crash fix in [`no_distribute_src_mods.patch`](no_distribute_src_mods.patch). The Nightly change is in [`ubwc_list.patch`](ubwc_list.patch).

### Changes

**1.4**
- Compatibility: updated to the latest Mesa development code (27.0-devel), with recent fixes for broken graphics
- Compatibility: more fixes for Adreno 710 to 730 (including the 722)
- Optimization: less CPU work in the driver, better shader cache
- Nightly: fixed dark graphics in Xbox 360 emulators (Xenia based)

**1.3**
- Fixed gray noise and smeared lines on Adreno 8xx GPUs (Snapdragon 8 Elite and newer)
- Now based on the Mesa development code (27.0-devel), so Adreno 8xx works
- New supported chip: Snapdragon 8s Gen 4 (Adreno 825)

**1.2**
- Fixed a crash while loading shaders in some games, for example The Legend of Zelda: Breath of the Wild in Cemu. It came from a shader compiler change in Mesa 26.3, which is turned off again ([`no_distribute_src_mods.patch`](no_distribute_src_mods.patch))

**1.1**
- Fixed white screen / gray noise graphics on Snapdragon 865 / 865+ / 870 (Adreno 650)
- Now based on Mesa 26.3.1, the latest stable Mesa release
- New supported chips: Snapdragon 7 Gen 3 (Adreno 720), 7s Gen 3 / 7s Gen 2 / 6 Gen 1 (Adreno 710)

**1.0**
- First release

### Supported devices

Android 13 or newer, with one of these Snapdragon chips:

| Snapdragon | GPU | |
|---|---|---|
| 8 Elite Gen 5 | Adreno 840 | ✅ |
| 8 Elite | Adreno 830 | ✅ |
| 8s Gen 4 | Adreno 825 | ✅ |
| 8 Gen 3 | Adreno 750 | ✅ |
| 8s Gen 3 | Adreno 735 | ✅ |
| 8 Gen 2 | Adreno 740 | ✅ |
| 8 Gen 1 / 8+ Gen 1 | Adreno 730 | ✅ |
| 7+ Gen 2 | Adreno 725 | ✅ |
| 7 Gen 4 | Adreno 722 | ✅ |
| 7 Gen 3 | Adreno 720 | ✅ |
| 7s Gen 3 / 7s Gen 2 / 6 Gen 1 | Adreno 710 | ✅ |
| 7 Gen 1 | Adreno 644 | ✅ |
| 888 / 888+ | Adreno 660 | ✅ |
| 865 / 865+ / 870 | Adreno 650 | ✅ |
| 855 / 855+ / 860 | Adreno 640 | ✅ |
| 845 | Adreno 630 | ✅ |
| 765G / 768G | Adreno 620 | ✅ |
| 730 / 730G / 732G | Adreno 618 | ✅ |
| 750G / 695 | Adreno 619 | ✅ |
| 7+ Gen 3 | Adreno 732 | ❌ |

❌ = this Mesa version does not know the GPU, so the driver will not load.
Exynos, MediaTek Dimensity and other chips with Mali or Xclipse GPUs are not supported.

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
| **Stable** | Mesa의 최신 개발 코드(27.0-devel)로 빌드해 가장 새로운 Turnip 수정 사항과 Adreno 8xx(스냅드래곤 8 Elite 이후) 지원이 들어 있습니다. 드라이버 전체를 `-O3`로 최적화하고 최신 스냅드래곤의 Cortex-X3 계열 코어에 맞춰 튜닝해, 드라이버가 작업을 기록하고 제출하는 데 쓰는 CPU 시간을 줄였습니다. 호환성이 가장 좋아 대부분의 게임에 권장합니다. |
| **Nightly** | Stable의 모든 내용에 에뮬레이터용 수정을 더했습니다. 여러 뷰 포맷을 가진 텍스처도 UBWC(Adreno의 대역폭 압축)를 유지합니다. 기본 드라이버는 이런 텍스처에서 UBWC를 끄는데, 에뮬레이터는 대부분의 텍스처를 이렇게 만들기 때문에 많은 게임에서 메모리 대역폭을 아낄 수 있습니다. 화면이 깨지거나 색이 이상한 게임은 Stable을 쓰세요. |

두 버전 모두 Mesa 27.0-devel(main `dbfb907`, MIT) 기반이며, Turnip Duo(MIT)의 최적화·호환성 패치를 사용했습니다. Adreno 8xx 지원은 [Banners-Turnip](https://github.com/The412Banner/Banners-Turnip)의 패치를 가져와 다듬은 [`a8xx_support.patch`](a8xx_support.patch)에, 셰이더 크래시 수정은 [`no_distribute_src_mods.patch`](no_distribute_src_mods.patch)에 있습니다. Nightly의 수정 내용은 [`ubwc_list.patch`](ubwc_list.patch)에 있습니다.

### 변경 사항

**1.4**
- 호환성: Mesa 최신 개발 코드(27.0-devel)로 업데이트, 화면 깨짐 등 최신 수정 사항 포함
- 호환성: Adreno 710~730 계열 수정 추가 (722 포함)
- 최적화: 드라이버의 CPU 작업 감소, 셰이더 캐시 개선
- Nightly: Xbox 360 에뮬레이터(Xenia 계열)에서 화면이 어둡게 나오던 문제 수정

**1.3**
- Adreno 8xx GPU(스냅드래곤 8 Elite 이후)에서 회색 노이즈와 줄이 번지던 화면 문제 수정
- Mesa 개발 코드(27.0-devel) 기반으로 바꿔 Adreno 8xx가 동작합니다
- 지원 칩 추가: 스냅드래곤 8s Gen 4(Adreno 825)

**1.2**
- 일부 게임에서 셰이더를 불러오다 꺼지던 문제 수정 (예: Cemu에서 젤다의 전설 브레스 오브 더 와일드). Mesa 26.3의 셰이더 컴파일러 변경 때문에 생긴 문제로, 그 변경을 다시 껐습니다([`no_distribute_src_mods.patch`](no_distribute_src_mods.patch))

**1.1**
- 스냅드래곤 865 / 865+ / 870(Adreno 650)에서 화면이 하얗게 나오거나 회색 노이즈가 생기던 문제 수정
- Mesa 최신 정식 릴리스 26.3.1 기반으로 변경
- 지원 칩 추가: 스냅드래곤 7 Gen 3(Adreno 720), 7s Gen 3 / 7s Gen 2 / 6 Gen 1(Adreno 710)

**1.0**
- 첫 릴리스

### 지원 기기

안드로이드 13 이상, 아래 스냅드래곤 칩이 필요합니다.

| 스냅드래곤 | GPU | |
|---|---|---|
| 8 Elite Gen 5 | Adreno 840 | ✅ |
| 8 Elite | Adreno 830 | ✅ |
| 8s Gen 4 | Adreno 825 | ✅ |
| 8 Gen 3 | Adreno 750 | ✅ |
| 8s Gen 3 | Adreno 735 | ✅ |
| 8 Gen 2 | Adreno 740 | ✅ |
| 8 Gen 1 / 8+ Gen 1 | Adreno 730 | ✅ |
| 7+ Gen 2 | Adreno 725 | ✅ |
| 7 Gen 4 | Adreno 722 | ✅ |
| 7 Gen 3 | Adreno 720 | ✅ |
| 7s Gen 3 / 7s Gen 2 / 6 Gen 1 | Adreno 710 | ✅ |
| 7 Gen 1 | Adreno 644 | ✅ |
| 888 / 888+ | Adreno 660 | ✅ |
| 865 / 865+ / 870 | Adreno 650 | ✅ |
| 855 / 855+ / 860 | Adreno 640 | ✅ |
| 845 | Adreno 630 | ✅ |
| 765G / 768G | Adreno 620 | ✅ |
| 730 / 730G / 732G | Adreno 618 | ✅ |
| 750G / 695 | Adreno 619 | ✅ |
| 7+ Gen 3 | Adreno 732 | ❌ |

❌ = 이 Mesa 버전이 모르는 GPU라서 드라이버가 로드되지 않습니다.
엑시노스, 미디어텍 디멘시티 등 Mali·Xclipse GPU를 쓰는 칩은 지원하지 않습니다.

### 사용법

zip 파일은 표준 Adrenotools 형식(`meta.json` + 드라이버 `.so`)입니다. 커스텀 GPU 드라이버 기능이 있는 에뮬레이터에서 압축을 풀지 말고 zip 파일 그대로 고르세요. 그다음 에뮬레이터 전체나 게임별로 드라이버를 선택하면 됩니다.

이 기능이 있는 에뮬레이터 예: Cemu Bones, Dolphin, 그리고 Eden, Citron, Sudachi 같은 스위치 에뮬레이터.

### 라이선스

Mesa는 MIT 라이선스입니다. [LICENSE](LICENSE)를 보세요. Mesa 소스: <https://gitlab.freedesktop.org/mesa/mesa>
