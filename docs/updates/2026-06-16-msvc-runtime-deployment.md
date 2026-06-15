# 2026-06-16：MSVC 运行库部署兼容性

## 变更范围

本次更新提高 `build.bat` 在不同 MSVC 工具链版本下部署 x64 CRT 运行库的兼容性和失败检测可靠性。

## 主要更新

- 支持从 VC145、VC143 和 VC142 的再发行 CRT 目录部署运行库。
- 找不到再发行目录时，从编译器目录仅复制已知 CRT DLL，避免打包无关编译器组件。
- 部署前清理构建目录中已知的旧 CRT DLL，避免遗留文件掩盖缺失依赖。
- 复制失败或 `package.bat` 要求的关键 CRT DLL 缺失时，立即使构建失败。

## 验证

- `build.bat` 使用 Visual Studio 2026 与 Qt 6.8.3 MSVC 2022 x64 套件构建通过。
- `ctest --test-dir build-nmake --output-on-failure` 通过，1/1 测试通过。
- `package.bat` 通过。
