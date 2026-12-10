<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/logo-light.svg">
    <img alt="my-wasm-rs-react-vite" src="./docs/assets/logo-dark.svg" width="440">
  </picture>
</p>

<h3 align="center">1,000,000-row AG Grid benchmark: Rust WASM zero-copy shared memory vs. pure JavaScript.</h3>
<p align="center"><code>#[repr(C)]</code> Rust structs in WebAssembly linear memory read directly via <code>DataView</code> with lazy UTF-8 string decoding in React 19 + Vite.</p>

<p align="center">
  <a href="#architecture"><strong>Architecture</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="#wasm-vs-js-mode"><strong>WASM vs. JS</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="#quickstart"><strong>Quickstart</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="#project-layout"><strong>Layout</strong></a>
</p>

<p align="center">
  <a href="https://github.com/tombelieber/my-wasm-rs-react-vite/stargazers"><img alt="GitHub Stars" src="https://img.shields.io/github/stars/tombelieber/my-wasm-rs-react-vite?style=flat-square&color=EA580C&logo=github&logoColor=white&label=Stars"></a>
  <a href="./wasm-shared-memory/Cargo.toml"><img alt="Rust + wasm-bindgen" src="https://img.shields.io/badge/Rust-wasm--bindgen-DEA584?style=flat-square&logo=rust&logoColor=000"></a>
  <a href="./package.json"><img alt="React 19 + Vite 6 + AG Grid" src="https://img.shields.io/badge/React%2019-Vite%206%20%2B%20AG%20Grid-3178C6?style=flat-square&logo=react&logoColor=white"></a>
  <a href="./LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-E3B341?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://x.com/Tangwingho"><img alt="Follow @Tangwingho on X" src="https://img.shields.io/badge/X%20%40Tangwingho-000000?style=for-the-badge&logo=x&logoColor=white"></a>
  <a href="https://www.threads.com/@tomtang3.ai"><img alt="Follow @tomtang3.ai on Threads" src="https://img.shields.io/badge/Threads%20%40tomtang3.ai-101010?style=for-the-badge&logo=threads&logoColor=white"></a>
</p>

<p align="center">
  &#11088; <em>Star this repo if you experiment with zero-copy Rust WASM memory layouts for high-density data grids.</em>
</p>

---

## Architecture

<p align="center">
  <img src="./docs/assets/architecture.svg" alt="1M Rows Rust WASM Linear Memory to DataView Zero-Copy Bridge to React 19 AG Grid" width="100%" />
</p>

---

## WASM vs. JS Mode

`src/App.tsx` defaults to `NUM_OF_ROWS = 1_000_000` (13 fields per row: `id`, `value`, `a`&ndash;`h`, `time_ms`, and a UTF-8 `name`) and lets you switch live between `WasmGrid` and `JSGrid`:

| Aspect | `JSGrid` (`useJSViewportData.ts`) | **`WasmGrid` (`useWasmViewportData.ts`)** |
| --- | --- | --- |
| **Row storage** | 1M JavaScript objects on the V8 heap | Contiguous `Vec<MyObject>` (`#[repr(C)]`) in Rust WASM linear memory |
| **JS/WASM boundary** | N/A | Zero-copy `DataView` over `wasm_bindgen::memory()` for visible viewport rows only |
| **String handling** | Eager JS strings per row | Lazy UTF-8 byte slices (`name_ptr`, `name_len`) decoded only for rendered rows |
| **Batch updates** | JS loop mutating 1M objects | `update_time()` mutating rows inside Rust WASM |

---

## Quickstart

Prerequisites: [Rust](https://rustup.rs/), [`wasm-pack`](https://rustwasm.github.io/wasm-pack/installer/), and Node.js (or Bun).

```bash
git clone https://github.com/tombelieber/my-wasm-rs-react-vite.git
cd my-wasm-rs-react-vite

# 1. Build the Rust WASM crate into wasm-shared-memory/pkg
cd wasm-shared-memory
wasm-pack build --target web
cd ..

# 2. Install frontend dependencies & start Vite
npm install       # or: bun install
npm run dev
```

Open `http://localhost:5173` and toggle between **JS** and **WASM** in the navbar.

---

## Project Layout

- `wasm-shared-memory/src/lib.rs` &mdash; `#[repr(C)] MyObject` layout, `populate_objects`, `update_time`, pointer/memory exports.
- `src/useWasmViewportData.ts` &mdash; AG Grid viewport datasource reading directly from WASM linear memory via `DataView`.
- `src/useJSViewportData.ts` &mdash; Pure JS baseline viewport datasource.
- `src/components/WasmGrid.tsx` &amp; `src/components/JSGrid.tsx` &mdash; Comparable AG Grid Enterprise views.

---

## License

[MIT](./LICENSE) &mdash; Built by Tom Tang ([X `@Tangwingho`](https://x.com/Tangwingho) &middot; [Threads `@tomtang3.ai`](https://www.threads.com/@tomtang3.ai) &middot; [GitHub `@tombelieber`](https://github.com/tombelieber)).
