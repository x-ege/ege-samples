## Easy Graphics Engine Samples

这 18 个入门示例是独立的 C++ 源文件，最初基于 EGE 20.08 编写。这里补充 EGE 26.12 原生 SDK 的 CMake 构建方式；历史环境仍可按原版本的安装说明使用对应版本的头文件和静态库。26.12 候选未正式发布时，请使用已验证的候选 SDK，不要把本教程当作正式下载公告。

### 26.12 原生构建

1. 下载并解压与你目标平台、工具链匹配的 [EGE SDK](https://github.com/x-ege/xege-sdk/releases)。旧 VS2010、VS2017、Dev-C++、32 位 MinGW 使用独立 [25.11 历史 SDK](https://github.com/x-ege/xege-sdk/releases/tag/v25.11.0)，不要把不同版本头文件和库混装。
2. Windows 使用 MSVC v142 14.29.30133+ 或与 SDK toolchain.json 确认匹配的 64 位 MinGW-w64。macOS 11+ 使用 AppleClang；Linux x86_64 使用 GCC/Clang、CMake、pkg-config、Cairo/X11 开发依赖，运行于 X11 或 XWayland。
3. 从本仓库根目录运行（替换绝对路径）：

```sh
cmake -S . -B build -DEGE_SDK_ROOT=/absolute/path/to/ege-26.12.0 -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel
```

从 build/bin/Release 目录运行对应程序，例如 macOS/Linux 下运行 ./ege__00_Configuration_Testing；Windows 程序带 .exe 后缀。通过该目录运行可正确加载图片。Lessons 16 和 17 的 res/ 会由 CMake 复制到程序输出目录。不同配置对应 bin/<配置名>，未指定构建配置的单配置生成器则为 bin/。

不要在 macOS/Linux 安装 Wine 或 Windows MinGW 来运行原生版本。需要使用对应系统字体替代不可用的 Windows 字体（如微软雅黑或 SimHei）。12 号示例的 DPI API 只在 Windows 执行；15 号使用 EGE 定义的数字字体字重范围（700 为加粗），不依赖 Win32 宏。

### 旧版与单文件开发

历史教程和单文件源仍可在配套旧工具链/SDK 中使用。新 CMake 构建专用于提供 EGE::EGE 目标的 26.12 SDK。VS Code 和 CLion 请使用确实支持原生 SDK 的插件版本，未更新时也可直接按以上 CMake 步骤编译。

- [小熊猫 C++](https://royqh.net/redpandacpp/)
- [Visual Studio Code](https://code.visualstudio.com/)（可搭配 EGE 扩展）
- [CLion 插件](https://github.com/x-ege/ege-clion-plugin)
- [VS Code 插件](https://github.com/x-ege/ege-vscode-plugin)

### 相关链接

* Easy Graphics Engine 源码：[https://github.com/x-ege/xege](https://github.com/x-ege/xege)
* Easy Graphics Engine 官网：[https://xege.org](https://xege.org)
* Easy Graphics Engine 社区：[https://club.xege.org](https://club.xege.org)
* Easy Graphics Engine 文档主页：[https://xege.org/manual/index.htm](https://xege.org/manual/index.htm)
* Easy Graphics Engine 库函数文档：[https://xege.org/manual/api/index.htm](https://xege.org/manual/api/index.htm)
