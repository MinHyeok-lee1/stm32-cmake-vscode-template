# 🚀 STM32 + CMake + VSCode Starter Template

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-17-blue.svg" alt="C++17">
  <img src="https://img.shields.io/badge/CMake-3.20%2B-green.svg" alt="CMake">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License">
  <img src="https://img.shields.io/github/stars/MinHyeok-lee1/stm32-cmake-vscode-template?style=social" alt="GitHub Stars">
</p>

<p align="center">
  <b>STM32 개발자를 위한 Modern C++ & CMake 기반 VSCode 프로젝트 스타터 템플릿입니다.</b>
</p>

---

## 📌 Overview

이 레포지토리는 STM32 마이크로컨트롤러 개발 시 복잡한 IDE 설정 없이 **VSCode + CMake + Modern C++** 환경으로 빠르게 빌드 및 디버깅을 시작할 수 있도록 구성된 보일러플레이트 템플릿입니다.

- **Modern CMake Setup**: `CMakePresets.json`을 통한 간편한 빌드 구성
- **Cross Compilation**: `arm-none-eabi-gcc` 툴체인 완벽 지원
- **VSCode Integration**: 빌드, 정적 분석 및 OpenOCD/ST-Link 디버깅 설정 제공
- **C++17 Support**: C++17 표준 및 구조화된 코드 레이아웃 적용

---

## 🛠️ Quick Start

### 1. Prerequisites
- [CMake 3.20+](https://cmake.org/)
- [Arm GNU Toolchain (`arm-none-eabi-gcc`)](https://developer.arm.com/Tools%20and%20Software/GNU%20Toolchain)
- [Ninja](https://ninja-build.org/) or Make
- [VSCode](https://code.visualstudio.com/) + C/C++ Extension Pack & CMake Tools

### 2. Clone & Build

```bash
# 레포지토리 클론
git clone https://github.com/MinHyeok-lee1/stm32-cmake-vscode-template.git
cd stm32-cmake-vscode-template

# CMake Preset을 이용한 빌드
cmake --preset default
cmake --build --preset default
```

---

## 📁 Project Structure

```text
├── .vscode/
│   ├── c_cpp_properties.json   # VSCode C/C++ IntelliSense 설정
│   ├── launch.json              # OpenOCD / ST-Link 디버거 연동 설정
│   └── tasks.json               # CMake 빌드 태스크 정의
├── CMakeLists.txt               # CMake 루트 빌드 스크립트
├── CMakePresets.json            # 빌드 및 구성 프레셋 정의
├── arm-gcc-toolchain.cmake      # Arm Cross-Compiler 툴체인 파일
├── include/                     # 헤더 파일 (.h / .hpp)
│   └── main.h
├── src/                         # 소스 코드 (.c / .cpp)
│   └── main.cpp
└── README.md                    # 프로젝트 가이드
```

---

## 🤝 Contributing

버그 제보, 기능 개선 아이디어, PR(Pull Request)은 언제나 환영합니다!

---

## ⭐ Show Your Support

이 템플릿이 도움 되셨다면 **Star ⭐**를 눌러주세요! 프로젝트 유지관리에 큰 힘이 됩니다.
