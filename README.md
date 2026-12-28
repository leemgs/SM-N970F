<p align="center">
  <img src="assets/repo-logo.svg" alt="SM-N970F logo" width="100%">
</p>

# SM-N970F

Galaxy Note 10 (SM-N970F), 2019 — Samsung 오픈소스 공개 커널 소스

## 개요

Samsung Galaxy Note 10(**SM-N970F**, 2019)의 공개 Android 커널 소스 트리입니다.
[Samsung Open Source Release Center](https://opensource.samsung.com/uploadList)에서 배포하는 원본을 기준으로 하며,
Exynos 9820/9825(`universal9820`, `universal9825`) 계열 빌드 설정과 `exynos9820-d1_defconfig` 를 포함합니다.
이 저장소에는 커널만 있고 플랫폼(`Platform/`) 모듈은 없습니다. 빌드 방법 원문은 `README_Kernel.txt` 에 보관되어 있습니다.

- **주요 언어**: C
- **주제**: `android-kernel`, `galaxy-note10`, `kernel-source`, `samsung`

## 디렉터리 구조

```
sm-n970f/
├── Kernel/                         # Android 커널 소스
│   ├── Makefile, Kconfig, Kbuild
│   ├── arch/arm64/configs/exynos9820-d1_defconfig
│   ├── build.config.universal9820, build.config.universal9820_5g, build.config.universal9825, ...
│   ├── toolchain/                  # 동봉된 툴체인
│   │   ├── gcc-cfp/gcc-cfp-jopp-only/aarch64-linux-android-4.9/
│   │   └── clang/host/linux-x86/clang-4639204-cfp-jopp/
│   ├── drivers/, fs/, mm/, ...
│   └── COPYING, README, verity_dev_keys.x509
├── README_Kernel.txt               # 커널 빌드 방법 (Samsung 원문)
└── test.txt                        # 빈 파일
```

## 커널 빌드

요구 사항: Linux x86_64 호스트, `make`. 툴체인은 `Kernel/toolchain/` 에 동봉되어 있습니다.

1. `Kernel/Makefile` 의 툴체인 경로를 실제 위치로 수정합니다 (`README_Kernel.txt` 참고).
   - `CROSS_COMPILE` → `.../gcc-cfp/gcc-cfp-jopp-only/aarch64-linux-android-4.9/bin/aarch64-linux-android-`
   - `CC` → `.../clang/host/linux-x86/clang-4639204-cfp-jopp/bin/clang`
   - `CLANG_TRIPLE` → `.../clang/host/linux-x86/clang-4639204-cfp-jopp/bin/aarch64-linux-gnu-`

2. 빌드:

   ```bash
   cd Kernel
   export ANDROID_MAJOR_VERSION=q
   export ARCH=arm64
   make exynos9820-d1_defconfig
   make
   ```

3. 결과물
   - 커널: `Kernel/arch/arm64/boot/Image`
   - 모듈: `Kernel/drivers/*/*.ko`

4. 정리: `make clean`

## 설정

- 환경 변수: `ANDROID_MAJOR_VERSION`, `ARCH`
- `Kernel/Makefile` 변수: `CROSS_COMPILE`, `CC`, `CLANG_TRIPLE`

## 테스트

별도의 테스트는 없습니다. 커널 표준 도구(`Kernel/tools/testing/`)를 참고하세요.

## 라이선스

커널은 GPL-2.0 (`Kernel/COPYING`). 동봉된 툴체인은 각 디렉터리의 라이선스 파일을 따릅니다.
