# ISSUE-20270102-01 · macOS GitHub Actions 打包失败链

## 概况与发生记录

| 字段 | 内容 |
|---|---|
| 首次反馈／建档／最后更新日期 | 2027-01-02 / 2027-01-02 / 2027-01-02 |
| 模块、关键词、完整错误文本 | `.github/workflows/macos-app.yml`；macOS runner、tauri-codegen icon、key_t、tsc OOM、hdiutil Resource busy、runner 15 分钟取消 |
| 当前状态 | 已验证（run 53248240125 attempt 2 success，artifact macos-app-arm64） |
| 修复版本与交付状态 | 仅 fork main（commit e3b8fd2）；未进 PR #2 |

| 发生日期与版本 | 输入／前置状态 | 用户动作与触发结果 | 本次结论及证据 |
|---|---|---|---|
| 2027-01-02，fork main e7a99ea→e3b8fd2 | GitHub Actions workflow_dispatch, arch=arm64 | 本地 cargo/tauri 构建与 dispatch 运行 | 见下 |

## 触发方式和结果

1. 本地 `cargo build --release` on macOS arm64：`reference-finder/core/global/global.h:28 using key_t = unsigned int;` 与 macOS SDK 的 key_t(int32) typedef 重定义 → 编译失败。
   修：workflow 里把 core 目录的 `key_t` 全局改名 `rfkey_t`（17 处）。
2. tauri-codegen：`failed to open icon src-tauri/icons/icon.png`（bundle.icon 只有 Windows .ico）→ 修：copy public/favicon.png → src-tauri/icons/icon.png。
3. `desktop::run()` 启动检查 `engine_executable.is_file()`（zhezhi-tess 是 Windows-only 引擎）→ 修：workflow patch 为 `(cfg!(windows) && !config.engine_executable.is_file())`。
4. GitHub arm64 runner capacity：queued 15 分钟没被领 → 自动 cancel（run 53242375869 等）。修：rerun（最终成功前发生 3 次取消）。
5. attempt 2：`npm run build` → `tsc --noEmit` → `FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory`（runner 7GB）。修：job env `NODE_OPTIONS: --max-old-space-size=4096`。
6. attempt 1：`hdiutil create failed - Resource busy`（ditto zip 已成功）。修：sync + 5 次 retry，全失败则只上传 zip（fallback）。

## 验证

- run 53248240125 attempt 2 = success（12:49 in_progress → 12:59 success）。
- artifact `macos-app-arm64` 200540301 bytes：`折纸工坊迁移版-0.13.53-macOS-arm64.dmg` (112312105) + `.zip` (92873494)。
- 下载 artifact 解压 → Mach-O 64-bit arm64，codesign adhoc，Info.plist OK；启动 `折纸工坊已启动 http://127.0.0.1:49529`，`/api/health` ok 0.13.53-tauri.137。
- 默认写入包内 `Contents/MacOS/user-data`；启动两轮正常。

## 限制

- 镶嵌设计 engine (zhezhi-tess) 是 Windows-only，macOS 版不可用。
- ad-hoc 签名（未公证），首次打开需右键或者 `xattr -dr com.apple.quarantine`。
- 若 runner 又被取消：Actions → Run workflow 重新触发即可（不需改代码）。
