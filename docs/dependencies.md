# 依赖与来源记录

本次仅使用 Node.js 内置模块作为运行时依赖（SQLite、文件系统、crypto）；下列 npm 包用于开发和测试。准确下载地址与 integrity 哈希见 package-lock.json。未复制 See Now / Evolution / Continual Harness 的源码。IMe 自身以 Unlicense 发布，见根目录 [LICENSE](../LICENSE)。开发包保持 private。

上游接口参考：DeepSeek Harness，MIT，commit `8bd073392eef6f54e921a093b95076248eb08cbb`。仅独立实现结构接口及 manifest，不打包上游源码。

| 包（含平台可选依赖） | 锁定版本 | 许可 |
| --- | --- | --- |
| @esbuild/aix-ppc64 | 0.28.2 | MIT |
| @esbuild/android-arm | 0.28.2 | MIT |
| @esbuild/android-arm64 | 0.28.2 | MIT |
| @esbuild/android-x64 | 0.28.2 | MIT |
| @esbuild/darwin-arm64 | 0.28.2 | MIT |
| @esbuild/darwin-x64 | 0.28.2 | MIT |
| @esbuild/freebsd-arm64 | 0.28.2 | MIT |
| @esbuild/freebsd-x64 | 0.28.2 | MIT |
| @esbuild/linux-arm | 0.28.2 | MIT |
| @esbuild/linux-arm64 | 0.28.2 | MIT |
| @esbuild/linux-ia32 | 0.28.2 | MIT |
| @esbuild/linux-loong64 | 0.28.2 | MIT |
| @esbuild/linux-mips64el | 0.28.2 | MIT |
| @esbuild/linux-ppc64 | 0.28.2 | MIT |
| @esbuild/linux-riscv64 | 0.28.2 | MIT |
| @esbuild/linux-s390x | 0.28.2 | MIT |
| @esbuild/linux-x64 | 0.28.2 | MIT |
| @esbuild/netbsd-arm64 | 0.28.2 | MIT |
| @esbuild/netbsd-x64 | 0.28.2 | MIT |
| @esbuild/openbsd-arm64 | 0.28.2 | MIT |
| @esbuild/openbsd-x64 | 0.28.2 | MIT |
| @esbuild/openharmony-arm64 | 0.28.2 | MIT |
| @esbuild/sunos-x64 | 0.28.2 | MIT |
| @esbuild/win32-arm64 | 0.28.2 | MIT |
| @esbuild/win32-ia32 | 0.28.2 | MIT |
| @esbuild/win32-x64 | 0.28.2 | MIT |
| @types/node | 24.19.2 | MIT |
| esbuild | 0.28.2 | MIT |
| fsevents | 2.3.3 | MIT |
| tsx | 4.23.15 | MIT |
| typescript | 5.9.3 | Apache-2.0 |
| undici-types | 7.24.6 | MIT |
