# 网页版 ori-studio 功能迁移（wasm）

2027-01-01。静态 GitHub Pages 版（`build:web` → fork gh-pages）现已可运行：
**基础形设计**、**自动预折**、**从图像检测 CP**。

| 功能 | 入口 | wasm / 模型 | 关键文件 |
|---|---|---|---|
| 基础形设计 | workspace tab | `wasm/design-wasm` → `src/wasm/design/`；treemaker-core + oristudio-bp | `designWasm.ts`、`browserApi.ts` 的 `design/compute` |
| 自动预折 | workspace tab | `wasm/precrease-wasm` → `src/wasm/precrease/`；`wasm/rf-wasm`（Emscripten，ReferenceFinder C++ core）→ `src/wasm/rf/` | `precreaseWasm.ts`、`cpDetectWeb…` 无关；`globalThis.__zhezhiRfQuery` |
| 从图像检测 CP | 「我的折痕」`diagram-library-heading` 的按钮 | `vendor/cp-detect/ori-studio` 全套 crate → `src/wasm/cpdetect/`；ONNX 模型 `public/models/cp-detector/pixel-vertex-synthetic-20260916/`（1.55 MB） | `CpDetectDialog.tsx`、`cpDetectWeb.worker.ts`、`cpDetectPixelInference.ts` |

## 从图像检测 CP 流程（对齐 ori-studio）

1. 选图（可拖放）→ **版權確認**（勾選才能继续）→ `cp_detect_auto_rectify_rgba` 自动矫正 1024×1024
2. 「调整裁剪」：4 角可拖，**放大镜**（148px canvas，原像素 + 裁剪边 + 十字準星，自动翻侧避手）→ `cp_detect_manual_rectify_rgba`
3. 「开始检测」：`onnxruntime-web@1.26`（wasm EP 单线程）跑 pixel-vertex 模型（下载流式进度显示）→ `runPixelInference` → `cp_detect_decode_pixel_evidence`
4. 顯示結果預覽（紅 M / 藍 V / 灰邊界）＋ **拓撲 verdict**（`topology_diagnostics`：blockers / repairSites）
   - 乾淨：自動 `cp_detect_solve_exact_to_fold`（25s timeout，polish + recognition_fallback + construction_recovery）
   - 有修復點：不自動解，顯示修復點數，保留「精确求解」手動按鈕
   - timeout：`partial_fold` → 「导入部分求解结果」
   - 可「停止求解」（terminate worker）
5. 「导入为折痕工程」→ 既有的 `openAnyProjectFile(.fold)` → 折痕编辑器
6. 「检查并修复」→ 候選 CP 轉成 workbench Doc，附上 50% 不透明度的矯正圖 **底圖** → 編輯器
   - 底圖名稱「检测底图 · 1024 × 1024 px」

## 构建

- design: `wasm/design-wasm/build.sh`（wasm-bindgen 0.2.121）
- precrease: `wasm/precrease-wasm/build.sh`
- ReferenceFinder: `wasm/rf-wasm/build.sh`（Emscripten；emsdk 在 `/Users/william/Desktop/hns/emsdk`）
- cp-detect：`vendor/cp-detect/ori-studio` cargo → wasm-bindgen → `src/wasm/cpdetect/`
  - `cargo build --release --target wasm32-unknown-unknown -p oristudio-cp-detect-wasm --manifest-path vendor/cp-detect/ori-studio/Cargo.toml`
  - wasm-bindgen `--target web --out-dir src/wasm/cpdetect --out-name oristudio_cp_detect_wasm …wasm`
- 模型：`public/models/cp-detector/pixel-vertex-synthetic-20260916/{manifest.json,model.onnx}`（sha256 32f491d5…）

## 驗證

- `npm run build:web` exit 0
- Playwright（本地 build/web + live fork Pages）：
  - clean-smoke fixture：矫正 → 检测 95 棱边 → 拓撲 6 处修復点 → 不自动 solve
  - 「检查并修复」→ 编辑器中 95 条线 + 「检测底图」底圖
  - 放大鏡拖動時 148×148，放手消失
  - 版權確認：未勾選「继续」disabled
  - 无 pageerror

## 限制

- 鑲嵌設計仍需桌面版（`tessellate` Python 後端）。
- CP detect 未移植 compiler review overlays 等高級 UI；beta 標籤未加。
