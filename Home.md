# Velocity Workspace Wiki

_Comprehensive Architecture & Technical Documentation for the Velocity Ecosystem_

This wiki provides in-depth technical documentation for all components of the Velocity codebase: a 6-crate Rust workspace (554 Rust source files) forming an AI-native IDE, a native GUI binary, a pure-Rust browser engine, a compiler/indexer runtime with GPU inference, a portable drone agent endpoint, and an end-to-end test harness.

---

## Architecture Guides

| Page | Coverage |
|------|----------|
| [System Overview](System-Overview) | 6-crate dependency graph, thread model, IPC topology, data flow from user prompt to agent response, workspace state directory |
| [velocity-mcp: Agent Loop & Orchestrator](Agent-Loop-and-Orchestrator) | 4-provider reasoning loop, provider failover chain, team routing, DAG task scheduling, worktree isolation, MediatorArena, automation watchers |
| [velocity-mcp: Editor & IDE UI](Editor-and-IDE-UI) | VelocityApp struct (119 files), work modes, docking, code editor, chat panel, graph view, browser panel, orchestrator panel, smart sidebar, 30+ IDE feature modules |
| [velocity-mcp: Tool Registry & Windows Automation](Tool-Registry-and-Windows-Automation) | MCP tool dispatch, system/browser/team/WA tool categories, WA platform architecture (29 files), UIA FFI, execution synthesis, NDA artifact persistence |
| [velocity-browser: Engine & Networking](Browser-Engine-and-Networking) | Slab DOM tree, flexbox/grid layout, JS VM, WASM SIMD, engine capabilities (39 files), CAPTCHA solver (14), TLS 1.3, HTTP/2/3, WebRTC, session management, parser/style subsystems |
| [velocity-ide: Compiler & SiteMap](Compiler-and-SiteMap) | Rust-to-NDA compiler pipeline, RDF triple store, string hash registry, Merkle verification, automated wiki generator, sandbox, JIT, NDA interpreter, tokenizer |

---

## Subsystem Deep-Dives

| Page | Coverage |
|------|----------|
| [Agentic Browser Subsystem](Agentic-Browser) | AOM tree extraction, action predictor engine, outcome scorer, reflection loop, provider scorer, OCR engine, zero-alloc NDA writer, vector memory |
| [Agent Crypto & Peer Networking](Agent-Crypto-and-Peers) | DPAPI-backed AES-256-GCM encryption, HKDF key derivation, peer bridge, coordination bus, peer link/robust/server |
| [Agent Reasoning & Self-Improvement](Agent-Reasoning-and-Planning) | Tree-of-thought reasoning, multi-step planning, persistent memory, self-improvement engine, peer-to-peer system, background agents, checkpointing |
| [Browser Session Management](Browser-Session-Management) | BrowserSession, auth reseeder, cookie store, history, IndexedDB, localStorage, vector memory |
| [CAPTCHA Solver Engine](CAPTCHA-Solver-Engine) | Visual fingerprinting, template replay, provider detection, state machine, spline shape matching, shadow matching, rule engine, temporal monitor |
| [Compiler, JIT & GPU Inference](Compiler-JIT-and-GPU) | Vulkan compute pipeline, SPIR-V shaders (18), NDA JIT compiler (x86-64), BitNet ternary layers, Qwen support, GPU GEMV |
| [Connectors & Security](Connectors-and-Security) | External service connectors, OAuth2, webhooks, sync rules, encrypted secret store, DPAPI-backed credential management |
| [Custom TLS 1.3 & Networking Stack](Custom-TLS-and-Networking) | Crypto primitives (X25519, AES-GCM, ChaCha20), TLS 1.3 handshake, HTTP/2+WebSocket, QUIC, WebRTC, TLS fingerprint rotation, proxy resolver |
| [Drone Subsystem](Drone-Subsystem) | Portable agent endpoint, HTTP server, drone identity, file transfers, task execution, cross-device collaboration |
| [Editor IDE Feature Modules](Editor-IDE-Features) | Workflow automation, plugin system, LSP client, code intelligence, voice commands, multimodal, governance, deploy pipeline |
| [IPC, Protocol & Telemetry](IPC-Protocol-and-Telemetry) | 64KB shared memory IPC, native Windows events, JSON-RPC stdio, NMCP binary protocol, structured telemetry |
| [JavaScript & WASM Engine](JS-and-WASM-Engine) | JS VM (ES6+), DOM bindings, Web APIs, event loop scheduler, WASM SIMD execution, Web Worker pool, event system |
| [JavaScript Interpreter & Runtime](JS-Interpreter-and-Runtime) | Pure-Rust ES6+ interpreter: lexer, parser, AST, evaluator (2420 LOC), DOM bridge (3403 LOC), browser env, agent empowerment layer |
| [MCP Tool Registry](MCP-Tool-Registry) | Tool categories, dispatch flow, system/browser/team/WA tools |
| [Multi-Agent Task Orchestrator](Multi-Agent-Orchestrator) | DAG scheduling, worktree locks, team routing, expert teams, mission control, automation pipeline, instruction registry, task decomposition, model ranking |
| [Registry Browser Tools & Native Bindings](Registry-Browser-Tools) | Browser navigation, session, workflow tools, native engine bindings (DOM, click, type, screenshot, scroll, evaluate) |
| [SiteMap & NDA Binary Compiler](SiteMap-and-NDA-Compiler) | RDF triple store, NDA format, string hash registry, Merkle verification, wiki builder |
| [NDA Format & Security Model](NDA-Format-and-Security) | NDA binary format spec, SHA-256 Merkle integrity chain, at-rest security model, NDA vs JSON boundary, agent authoring rules |

---

## References & Developer Guides

| Page | Coverage |
|------|----------|
| [API Reference](API-Reference) | Code-verified public types and function signatures for all 6 crates: AiProvider, UiToAgentMessage, VelocityApp, SiteMap, browser re-exports |
| [Build & Development Workflow](Build-and-Development-Workflow) | Cargo workspace config, Justfile commands, pre-commit hooks, testing strategy, developer onboarding, file organization rules |

---

## Codebase Crate Map

Counts are every `.rs` file in the crate directory, excluding `target/`.

| Crate | Directory | Files | Key Modules |
|-------|-----------|-------|-------------|
| **velocity_mcp** | `velocity-mcp/` | 268 | `editor/` (119), `registry/` (32), `wa/` (29), `agent/` (28), `automation/` (14), `orchestrator/` (12), `connectors/` (8), `compiler/` (4), `ipc/` (4), `protocol/` (3), `security/` (2), src root (9), `tests/` (3), `build.rs` |
| **velocity-browser** | `velocity-browser/` | 175 | `js/` (56 incl. interpreter/27+tests/16), `engine/` (39 incl. captcha/14), `net/` (19), `agentic/` (10), `dom/` (9), `layout/` (7), `parser/` (6), `style/` (5), src root (20 incl. 10 `session*.rs`), `tests/` (4) |
| **velocity-ide** | `velocity-ide/` | 81 | `compiler/` (43: driver/12, nda_jit/9, shaders/18), src root (12), `site_map/` (7), `model/` (5), `nda_int/` (5), `wiki/` (4), `sandbox/` (3), `tests/` (1), `build.rs` |
| **velocity-ide-gui** | `velocity-ide-gui/` | 3 | Native egui/eframe binary entry point: `src/main.rs`, `src/lib.rs`, `build.rs` |
| **velocity-drone** | `drone/` | 6 | `src/`: `core.rs`, `server.rs`, `safety.rs`, `lib.rs`, `main.rs`; plus `tests/integration_test.rs` |
| **velocity-e2e** | `e2e/` | 4 | `src/lib.rs`; `tests/`: browser engine, load benchmarks, MCP stdio |
| | | **537** | **workspace members** |

Two further `.rs` trees are not workspace members: `shared/` (13 files, has no
`Cargo.toml` of its own) and `fuzz/` (4 files, explicitly excluded from the
workspace). Repo total 554.

`velocity-workflow-daemon/` has a `Cargo.toml` but **zero `.rs` files** and is
not a workspace member — it is empty scaffolding for the workflow engine, not
yet a crate.

> **Note on package names vs directories:** three crates declare a package
> name that differs from their directory. `velocity-mcp/` builds **`velocity_mcp`**
> (underscore), `drone/` builds **`velocity-drone`**, and `e2e/` builds
> **`velocity-e2e`** (`publish = false`). The remaining three match their
> directory: `velocity-browser`, `velocity-ide`, `velocity-ide-gui`.
> Build target names are separate again: lib/bin `velocity_ide`, bin
> `velocity_ide_gui`, bin `velocity-drone`.

---

## Key Design Decisions

- **Sub-1,000 LOC rule**: All files strictly under 1,000 lines for clean isolation
- **NDA over JSON**: Binary format is canonical; JSON is import/export adapter only
- **SHA-256 Merkle integrity**: NDA security is integrity-based, not encryption-based
- **4-provider failover**: Cloudflare → OpenRouter → Azure → LocalOllama (circular)
- **rustls for TLS trust boundary**: From-scratch TLS 1.3 is an engineering artifact
- **crossbeam channels**: All inter-thread communication uses explicit channels, no shared mutable state
- **egui 0.35**: Native immediate-mode GUI, no web tech stack

---

_Generated for the Velocity Project Workspace — 2026-08-23._
_Structural figures (crate list, file and module counts) re-verified against `main` @ `e41a397` on 2026-09-02._
_Deep-dive prose on the subsystem pages reflects the 2026-08-23 generation and has not been line-by-line re-verified._
