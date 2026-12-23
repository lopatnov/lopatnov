# O. Lopatnov's Open Source Code

## Welcome to my digital garden

I believe the best way to master a new technology is by building something meaningful. My goal is to create high-quality, free software that solves real problems. As a software developer, I invest my professional experience into personal projects and actively contribute to improving the tools I use. It’s rewarding to see my code making an impact. Open Source is my passion and my proof of expertise.

---

## Open Source Projects

### Applications

#### [translate](https://github.com/lopatnov/translate) — Local-first translation and speech API

A self-hosted gRPC service for end-to-end speech and text translation — all models run locally with no cloud dependencies. Full cascade pipeline: speech-to-text (Whisper) → text translation (M2M-100, NLLB-200) → text-to-speech (Piper TTS). GPU acceleration via DirectML, CUDA, and Vulkan. Multiple translation models configurable by name, selected per request. Supports model warm-up, TTL eviction, and cross-instance gRPC forwarding (Redirect model type).

![.NET](https://img.shields.io/badge/.NET_10-512BD4?style=flat&logo=dotnet&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=flat)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat&logo=onnx&logoColor=white)
![Whisper.net](https://img.shields.io/badge/Whisper.net-412991?style=flat)
![Piper TTS](https://img.shields.io/badge/Piper_TTS-22C55E?style=flat)
![FastText](https://img.shields.io/badge/FastText-0082FB?style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)

---

#### [translate-angular](https://github.com/lopatnov/translate-angular) — Web testing studio for the Translate gRPC service

A standalone Angular 21 web application that exercises every endpoint of the Lopatnov.Translate gRPC service through a clean browser UI — no `grpcurl` commands needed. Seven pages: text translation with auto-detect, language detection, JSON localization file translation, speech-to-text with browser microphone recording, text-to-speech, speech-to-speech end-to-end, and live streaming translation with Voice Activity Detection. Distributable as a Docker image or npm package.

![Angular](https://img.shields.io/badge/Angular_21-DD0031?style=flat&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?style=flat&logo=express&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=flat&logo=bootstrap&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)
[![downloads](https://img.shields.io/npm/dt/@lopatnov/translate-angular?style=flat&label=downloads)](https://www.npmjs.com/package/@lopatnov/translate-angular)

---

#### [translate-mcp](https://github.com/lopatnov/translate-mcp) — MCP server for the Translate gRPC service

MCP server that exposes the [Lopatnov.Translate](https://github.com/lopatnov/translate) service as AI tools — text translation, language detection, speech-to-text, text-to-speech, and speech-to-speech via gRPC, all running locally without cloud dependencies. Integrates with Claude, Claude Code, and any MCP-compatible host.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat)
![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=flat)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)
[![downloads](https://img.shields.io/npm/dt/@lopatnov/translate-mcp?style=flat&label=downloads)](https://www.npmjs.com/package/@lopatnov/translate-mcp)

---

#### [pressmark](https://github.com/lopatnov/pressmark) — Self-hosted RSS reader with a community feed

A full-stack RSS aggregator combining personal subscriptions with a public community layer. Users subscribe to any RSS source, track read/unread state, and upvote articles — top-liked items surface on a shared community page. Includes daily email digests, 18 locales, and an admin panel for site configuration.

![.NET](https://img.shields.io/badge/.NET_10-512BD4?style=flat&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat&logo=dotnet&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=flat)
![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_v4-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat&logoColor=white)
![lucide-react](https://img.shields.io/badge/lucide--react-6B7280?style=flat)
![Zustand](https://img.shields.io/badge/Zustand-orange?style=flat)
![react-hook-form](https://img.shields.io/badge/react--hook--form-EC5990?style=flat&logo=reacthookform&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat)
![react-i18next](https://img.shields.io/badge/react--i18next-26A69A?style=flat)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)
![MSSQL](https://img.shields.io/badge/MSSQL-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core_10-512BD4?style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639?style=flat&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![GPLv3](https://img.shields.io/badge/GPLv3-blue?style=flat)

---

#### [mise](https://github.com/lopatnov/mise) — Self-hosted recipe manager

A self-hosted recipe platform you fully own. Create recipes with ingredients, step-by-step instructions, and per-step photos. Discover recipes by tags and categories, import from any URL, bookmark favorites, and share publicly. Supports multiple users with role management and invite links. 33 languages · dark/light theme · print-optimized layouts.

![NestJS](https://img.shields.io/badge/NestJS_11-E0234E?style=flat&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js_24-339933?style=flat&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB_8-47A248?style=flat&logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=flat&logo=mongoose&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)
![bcrypt](https://img.shields.io/badge/bcrypt-6B7280?style=flat)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat&logo=swagger&logoColor=black)
![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite_8-646CFF?style=flat&logo=vite&logoColor=white)
![React Query](https://img.shields.io/badge/React_Query_5-FF4154?style=flat&logo=reactquery&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand_5-orange?style=flat)
![React Router](https://img.shields.io/badge/React_Router_7-CA4245?style=flat&logo=reactrouter&logoColor=white)
![Pico CSS](https://img.shields.io/badge/Pico_CSS-13C4A1?style=flat)
![react-i18next](https://img.shields.io/badge/react--i18next-26A69A?style=flat)
![Nodemailer](https://img.shields.io/badge/Nodemailer-0F9DCE?style=flat)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat&logo=docker&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639?style=flat&logo=nginx&logoColor=white)
![GPLv3](https://img.shields.io/badge/GPLv3-blue?style=flat)

---

#### [yahtzee](https://github.com/lopatnov/yahtzee) - An atmospheric 3D Yahtzee game for the browser

Yahtzee is the classic dice game of five dice and thirteen scoring categories. Each turn you get up to three rolls: keep the dice you like, re-roll the rest, then commit the result to one of the free rows on the scorecard. Every row can be filled only once, so the whole game is a series of small gambles — chase the big combinations while making sure nothing goes to waste.

![JavaScript](https://img.shields.io/badge/JavaScript_ES2022-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoColor=white)
![cannon-es](https://img.shields.io/badge/cannon--es-4A5568?style=flat)
![WebGL](https://img.shields.io/badge/WebGL-990000?style=flat&logo=webgl&logoColor=white)
![Web Audio API](https://img.shields.io/badge/Web_Audio_API-5B21B6?style=flat)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=flat&logo=sass&logoColor=white)
![Vite](https://img.shields.io/badge/Vite_8-646CFF?style=flat&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![express-reverse-proxy](https://img.shields.io/badge/express--reverse--proxy_5-0F172A?style=flat)
![Vitest](https://img.shields.io/badge/Vitest_5-6E9F18?style=flat&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat)
![Biome](https://img.shields.io/badge/Biome_2-2563EB?style=flat&logo=biome&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![npm](https://img.shields.io/badge/npm-CB3837?style=flat&logo=npm&logoColor=white)
![Apache-2.0](https://img.shields.io/badge/Apache--2.0-blue?style=flat)

---

#### [conduit](https://github.com/lopatnov/conduit) — High-performance reverse proxy and static file server

Production-grade reverse proxy and static file server built on [Cloudflare Pingora](https://github.com/cloudflare/pingora). Serves static files, proxies to backends, terminates TLS, and load-balances across 7 strategies — configured with a single JSON file, packaged as a **single binary with no runtime dependencies**. Features: Auto-TLS (Let's Encrypt), hot config reload without restart, Rhai middleware scripting, Prometheus metrics, browser hot reload, file uploads, proxy caching (memory / Redis / disk), and rate limiting.

![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
![Cloudflare Pingora](https://img.shields.io/badge/Cloudflare_Pingora-F48120?style=flat&logo=cloudflare&logoColor=white)
![Tokio](https://img.shields.io/badge/Tokio-000000?style=flat)
![Axum](https://img.shields.io/badge/Axum-000000?style=flat)
![rustls](https://img.shields.io/badge/rustls-5C5C5C?style=flat)
![instant-acme](https://img.shields.io/badge/Let's_Encrypt_ACME-003A70?style=flat)
![Rhai](https://img.shields.io/badge/Rhai_scripting-5C5C5C?style=flat)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)
[![crates.io](https://img.shields.io/crates/v/lopatnov-conduit.svg?style=flat&label=crates.io)](https://crates.io/crates/lopatnov-conduit)
[![crates.io downloads](https://img.shields.io/crates/d/lopatnov-conduit.svg?style=flat&label=crates.io+downloads)](https://crates.io/crates/lopatnov-conduit)
[![npm downloads](https://img.shields.io/npm/dt/@lopatnov/conduit.svg?style=flat&label=npm+downloads)](https://www.npmjs.com/package/@lopatnov/conduit)

---

### npm Packages

#### [rollup-plugin-uglify](https://github.com/lopatnov/rollup-plugin-uglify)

Rollup plugin for minifying JavaScript bundles with Terser. Zero-config for basic use; fully configurable for compression level, variable name mangling, source maps, and ES target version. Supports both `renderChunk` and `transform` Rollup hooks.

![TypeScript](https://img.shields.io/badge/TypeScript_7-3178C6?style=flat&logo=typescript&logoColor=white)
![Rollup](https://img.shields.io/badge/Rollup_4-EC4A3F?style=flat&logo=rollupdotjs&logoColor=white)
![esbuild](https://img.shields.io/badge/esbuild-FFCF00?style=flat&logo=esbuild&logoColor=black)
![Terser](https://img.shields.io/badge/Terser-3C3C3C?style=flat)
![pluginutils](https://img.shields.io/badge/%40rollup%2Fpluginutils-EC4A3F?style=flat&logo=rollupdotjs&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)
[![downloads](https://img.shields.io/npm/dt/@lopatnov/rollup-plugin-uglify?style=flat&label=downloads)](https://www.npmjs.com/package/@lopatnov/rollup-plugin-uglify)

---

#### [express-reverse-proxy](https://github.com/lopatnov/express-reverse-proxy)

Lightweight Node.js CLI for serving static files and reverse-proxying API requests — zero-config start with a `--init` wizard, virtual hosting, HTTPS/SSL, hot reload, rate limiting, Basic Auth, round-robin load balancing, PM2 cluster mode, and Docker support.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?style=flat&logo=express&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![PM2](https://img.shields.io/badge/PM2-2B037A?style=flat&logo=pm2&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Cypress](https://img.shields.io/badge/Cypress-69D3A7?style=flat&logo=cypress&logoColor=black)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)
[![downloads](https://img.shields.io/npm/dt/@lopatnov/express-reverse-proxy?style=flat&label=downloads)](https://www.npmjs.com/package/@lopatnov/express-reverse-proxy)

---

#### [browser-tab-ipc](https://github.com/lopatnov/browser-tab-ipc)

Cross-tab messaging with automatic transport selection: BroadcastChannel → SharedWorker → SessionStorage fallback. EventEmitter-based API, fully typed, supports ESM, CommonJS, and UMD. Works in all browsers via SessionStorage fallback.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Rollup](https://img.shields.io/badge/Rollup-EC4A3F?style=flat&logo=rollupdotjs&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat&logo=jest&logoColor=white)
![Puppeteer](https://img.shields.io/badge/Puppeteer-40B5A4?style=flat&logo=puppeteer&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat&logo=eslint&logoColor=white)
![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=flat&logo=prettier&logoColor=black)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)
[![downloads](https://img.shields.io/npm/dt/@lopatnov/browser-tab-ipc?style=flat&label=downloads)](https://www.npmjs.com/package/@lopatnov/browser-tab-ipc)

---

#### [worker-from-string](https://github.com/lopatnov/worker-from-string)

Create Web Workers from inline strings at runtime — no separate script files needed. Uses Blob API and URL.createObjectURL under the hood; works in any browser that supports Web Workers.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Rollup](https://img.shields.io/badge/Rollup-EC4A3F?style=flat&logo=rollupdotjs&logoColor=white)
![QUnit](https://img.shields.io/badge/QUnit-9C4CB4?style=flat)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)
[![downloads](https://img.shields.io/npm/dt/@lopatnov/worker-from-string?style=flat&label=downloads)](https://www.npmjs.com/package/@lopatnov/worker-from-string)

---

#### [jsToString](https://github.com/lopatnov/jsToString)

Serialize any JavaScript value — including functions, circular references, cross-references, Maps, Sets, TypedArrays, generators, and Date objects — back to evaluable source code.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Rollup](https://img.shields.io/badge/Rollup-EC4A3F?style=flat&logo=rollupdotjs&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white)
![Biome](https://img.shields.io/badge/Biome-60A5FA?style=flat&logo=biome&logoColor=white)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)
[![downloads](https://img.shields.io/npm/dt/@lopatnov/javascripttostring?style=flat&label=downloads)](https://www.npmjs.com/package/@lopatnov/javascripttostring)

---

#### [make-iterable](https://github.com/lopatnov/make-iterable)

Transform plain objects, functions, and class prototypes into iterable, array-like entities. Implements `Symbol.iterator` and attaches all `Array.prototype` methods — works with `for...of` and spread operators out of the box.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Rollup](https://img.shields.io/badge/Rollup-EC4A3F?style=flat&logo=rollupdotjs&logoColor=white)
![OXLint](https://img.shields.io/badge/OXLint-FF5733?style=flat)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)
[![downloads](https://img.shields.io/npm/dt/@lopatnov/make-iterable?style=flat&label=downloads)](https://www.npmjs.com/package/@lopatnov/make-iterable)

---

#### [join](https://github.com/lopatnov/join)

SQL-style join operations for JavaScript objects: left, right, inner, full, and 5 more — controlled via a 4-bit flag system. Supports deep merging of nested structures and a curried API for composition.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Rollup](https://img.shields.io/badge/Rollup-EC4A3F?style=flat&logo=rollupdotjs&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat&logo=eslint&logoColor=white)
![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=flat&logo=prettier&logoColor=black)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)
[![downloads](https://img.shields.io/npm/dt/@lopatnov/join?style=flat&label=downloads)](https://www.npmjs.com/package/@lopatnov/join)

---

#### [callable](https://github.com/lopatnov/callable)

Abstract base class for creating class instances that are directly callable as functions. Four implementation strategies (`Bind`, `Callee`, `Closure`, `Proxy`) to suit different runtime environments and strict mode requirements.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Rollup](https://img.shields.io/badge/Rollup-EC4A3F?style=flat&logo=rollupdotjs&logoColor=white)
![Ava](https://img.shields.io/badge/Ava-4B4B77?style=flat)
![OXLint](https://img.shields.io/badge/OXLint-FF5733?style=flat)
![dprint](https://img.shields.io/badge/dprint-3DB36C?style=flat)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)
[![downloads](https://img.shields.io/npm/dt/@lopatnov/callable?style=flat&label=downloads)](https://www.npmjs.com/package/@lopatnov/callable)

---

#### [get-internal-type](https://github.com/lopatnov/get-internal-type)

Reliably detect the internal JavaScript `[[Class]]` of any value at runtime — primitives, functions, collections, generators, typed arrays, weak references, and more. Works consistently across browsers and Node.js.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Rollup](https://img.shields.io/badge/Rollup-EC4A3F?style=flat&logo=rollupdotjs&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat&logo=jest&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat&logo=eslint&logoColor=white)
![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=flat&logo=prettier&logoColor=black)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)
[![downloads](https://img.shields.io/npm/dt/@lopatnov/get-internal-type?style=flat&label=downloads)](https://www.npmjs.com/package/@lopatnov/get-internal-type)

---

#### [namespace](https://github.com/lopatnov/namespace)

Modular namespace ecosystem for structured JavaScript applications. Dot-path navigation for nested values, event subscriptions that bubble to root, integrated SPA routing with lazy-loading, and serialization/cloning. Tree-shakeable, zero dependencies.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![tsdown](https://img.shields.io/badge/tsdown-F5A623?style=flat)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white)
![Biome](https://img.shields.io/badge/Biome-60A5FA?style=flat&logo=biome&logoColor=white)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)
[![downloads](https://img.shields.io/npm/dt/@lopatnov/namespace?style=flat&label=downloads)](https://www.npmjs.com/package/@lopatnov/namespace)

---

### Personal Tools

This projects in my profile are simple personal tools created primarily for my own workflows and safe storage. They are shared publicly "as is" in case anyone finds the concepts or code snippets interesting or useful.

#### [pdf-concatenator](https://github.com/lopatnov/pdf-concatenator) — PDF merge tool for Windows

A Windows desktop utility for merging multiple PDF files into a single document. Manage a numbered file list, reorder and remove entries, set the output path and filename, then generate the merged PDF in one click.

![.NET Framework](https://img.shields.io/badge/.NET_Framework_4.0-512BD4?style=flat&logo=dotnet&logoColor=white)
![WinForms](https://img.shields.io/badge/WinForms-512BD4?style=flat&logo=dotnet&logoColor=white)
![iTextSharp](https://img.shields.io/badge/iTextSharp-E01F27?style=flat)
![WiX Toolset](https://img.shields.io/badge/WiX_Toolset-A52A2A?style=flat)
![Apache 2.0](https://img.shields.io/badge/Apache_2.0-D22128?style=flat)

---

#### [doc2html](https://github.com/lopatnov/doc2html)

Python script to convert a document (PDF, EPUB, XPS, MOBI, FB2, CBZ, images, ... - anything PyMuPDF can open) into readable UTF-8 HTML, Markdown, or plain text, extracting embedded images along the way.

![Conda](https://shields.io/badge/Conda-Environment-44A833?style=flat&logo=anaconda&logoColor=white)
![Python](https://shields.io/badge/Python-3.11-3776AB?style=flat&logo=python&logoColor=white)
![RAG](https://shields.io/badge/RAG-🧠_AI-FF6F61?style=flat)
![PyMuPDF](https://shields.io/badge/PyMuPDF-1.24+-FF5722?style=flat&logo=adobe&logoColor=white)
![Transformers](https://shields.io/badge/Hugging_Face-Transformers-FFD21E?style=flat&logo=huggingface&logoColor=black)
![Pillow](https://img.shields.io/badge/Pillow-12.3+-2CCCE4?style=flat&logo=python&logoColor=white)
![PyTorch](https://shields.io/badge/PyTorch-2.13+-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![NumPy](https://shields.io/badge/NumPy-Data_Math-013243?style=flat&logo=numpy&logoColor=white)
![EasyOCR](https://img.shields.io/badge/EasyOCR-1.7-blue?style=flat)
![BLIP](https://shields.io/badge/BLIP-Image_Captioning-8E44AD?style=flat)
![Bionic](https://shields.io/badge/LM_Studio-Bionic-4CAF50?style=flat)
![LFM 2.5](https://shields.io/badge/LFM_2.5-LLM-8E44AD?style=flat&logo=openai&logoColor=white)
![PowerShell](https://shields.io/badge/PowerShell-Scripts-5391FE?style=flat&logo=powershell&logoColor=white)

---

#### [linux-scripts](https://github.com/lopatnov/linux-scripts)

Auxiliary repository for Linux scripts

![Windows](https://shields.io/badge/Windows-0078D4?style=flat&logo=windows&logoColor=white)
![WSL](https://shields.io/badge/WSL-494949?style=flat&logo=linux&logoColor=white)
![Ubuntu](https://shields.io/badge/Ubuntu-E95420?style=flat&logo=ubuntu&logoColor=white)
![Debian](https://shields.io/badge/Debian-A81D33?style=flat&logo=debian&logoColor=white)

---

### Planned / Work in Progress

| Project                                          | Description          | Stack |
| ------------------------------------------------ | -------------------- | ----- |
| [tereveni](https://github.com/lopatnov/tereveni) | Experimental project | .NET  |

---

## AI Tools & Services

A heartfelt thank-you to the researchers and engineers behind these tools — they have fundamentally changed what a solo developer can build. From architecture brainstorming to code review, bug detection, and quality enforcement, these services make open source development faster, safer, and more ambitious. Thank you for investing in tools that give independent developers the leverage of an entire team.

![Claude](https://img.shields.io/badge/Claude-CF5C36?style=flat&logo=claude&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![DeepSeek](https://img.shields.io/badge/DeepSeek-4D6BFE?style=flat)
![Qwen](https://img.shields.io/badge/Qwen-FF6A00?style=flat)
![CodeRabbit](https://img.shields.io/badge/CodeRabbit-FF7A00?style=flat)
![SonarCloud](https://img.shields.io/badge/SonarCloud-F3702A?style=flat&logo=sonarcloud&logoColor=white)
![Snyk](https://img.shields.io/badge/Snyk-4C4A73?style=flat&logo=snyk&logoColor=white)
![CodeQL](https://img.shields.io/badge/CodeQL-2088FF?style=flat&logo=github&logoColor=white)
![Codacy](https://img.shields.io/badge/Codacy-222F29?style=flat&logo=codacy&logoColor=white)
![Qodo](https://img.shields.io/badge/Qodo-003366?style=flat)
![Gitar](https://img.shields.io/badge/Gitar-1A1A2E?style=flat)
![Gordon](https://img.shields.io/badge/Gordon_AI-4A90E2?style=flat)
![Socket](https://img.shields.io/badge/Socket-Supply_Chain_Security-4A2D8B?style=flat)
![Trivy](https://shields.io/badge/Trivy-Security_Scanner-3F51B5?style=flat&logo=aquasecurity&logoColor=white)

---
