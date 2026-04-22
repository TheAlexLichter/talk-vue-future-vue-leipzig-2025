---
theme: ./theme
title: "A Vue in the future - What Vue will bring in 2025 and beyond"
website: lichter.io
handle: TheAlexLichter
favicon: https://lichter.io/img/me@2x.jpg
highlighter: shiki
lineNumbers: true
layout: intro
transition: fade
---

---
layout: intro
---

# Vue is <span class="underline text-red-500">boring</span>

---
layout: intro
---

# Vue is <span class="underline">boring</span> tech

---

# Vue is <span class="underline">boring</span> tech

* ~~No~~ drama

---

# Vue is <span class="underline">boring</span> tech

* ~~No~~ Little drama

<VClicks depth="2">

* It just works
* It's stable and reliable
* "One way" to do things, e.g. for:
  * Routing
  * State Management
* One main API to use (Composition API with `<script setup>` if compiler is used)
  * While still supporting Options API
* Steady improvements

</VClicks>

---
layout: intro
---

# Boring is <span class="underline text-green-500">good</span>


---
layout: intro
---


# A <logos-vue/>ue in the future


## What Vue will bring in 2025 and beyond

<br><br>

### Vue Leipzig 2025

---
layout: two-cols
heading: About me
---

<template v-slot:default>
<div class="flex flex-col justify-center items-center h-full">
  <img class="w-75 rounded-full" src="https://lichter.io/img/me@2x.webp" />
  <h2 class="mt-4">Alexander Lichter</h2>
</div>
</template>

<template v-slot:right>
<VClicks class="space-y-2 mt-10 text-xl h-full">

* <VoidzeroIconsVoidzeroLogo class="text-white" width="4rem" height="auto" /> DevRel
* <mdi-account-check class="dark:text-green-100 text-green-700" /> **Web Engineering Consultant**
* <mdi-microphone /> Speaker & Instructor
* <logos-nuxt-icon /> Nuxt.js Team
* <mdi-github /><logos-bluesky class="text-sm mb-1 text-blue-400" /><mdi-youtube class="text-red-500" /><mdi-twitch class="text-purple-700" /> @TheAlexLichter
* <mdi-web /> [https://lichter.io](https://lichter.io)

</VClicks>
</template>

---

# Which features shipped since the Vue 3.0 release?
FYI - that was in 2020

---

# Which features shipped since the Vue 3.0 release?

<VClicks depth="2">

* Migration Build (v3.1)
* `<script setup>` was stabilized (v3.2)
* `v-bind` in `<style>` was stabilized (v3.2)
* `v-memo` was introduced (v3.2)
* Introduction of Reactivity Transform (v3.2)
* Generic components (v3.3)
* Reactivity Transform was dropped (v3.3)
  * But reactive destructured props were kept (experimental)
* Experimental `defineModel` macro (v3.3)
* Stable `defineModel` (v3.4)
* `:abc="abc"` shorthand `:abc` (v3.4)

</VClicks>

---

# Which features shipped since the Vue 3.0 release? (II)

* Reactive Prop Destructure (v3.5)

<VClicks depth="2">

* `useTemplateRef` (v3.5)
* Deferred Teleports (v3.5)
* Lazy hydration (v3.5)

</VClicks>

---
layout: intro
---

# All from `vuejs/core`
Not considering Router, Pinia, Nuxt or similar

---
layout: intro
---

# What's next?

---
layout: intro
---

# Vue 3.6

---
layout: intro
---

# Alien Signals port to Vue

---

# Alien Signals

<VClicks>

* Project from Johnson Chu (known for e.g. Volar)
* Needed a faster signal library
* "Accidentally" created the fastest Signal library on the planet
* **-14% memory usage** and up to **30x perf boost** compared to current implementation
* Was ported to other languages (dart, lua, ...)
* Improvements can also benefit other frameworks ([not only Vue](https://github.com/vuejs/core/pull/12349))
* [Experimental PR to improve the official Polyfill](https://github.com/proposal-signals/signal-polyfill/pull/44)

</VClicks>

---

# Signal Lib Performance Comparison

<img src="/signal-perf.png" alt="Signal Performance chart" class="filter dark:filter-invert mx-auto h-85">
<div class="mx-auto text-center"><a class="text-xs" href="https://github.com/transitive-bullshit/js-reactivity-benchmark">Source</a>
</div>

---
layout: intro
---

# Vapor Mode

---

# Vapor Mode (experimental)

<VClicks>

* Opt-in
* No VDOM anymore
* `<script vapor>`
* Vapor-only possible too!
* No feature-parity yet (Suspense, KeepAlive, SSR Hydration, Transition Support, etc.)

</VClicks>

---

# Vapor as Compile Target?

<VClicks>

* kazupon working on [`inclusion-vapor`](https://github.com/kazupon/inclusion-vapor)
* What if Vapor would be a compile target? ([Daniel Roe, DejaVue #E044](https://share.transistor.fm/s/3c5bc972))
* Could bring real framework interoperability and move them closer together

</VClicks>

---
layout: intro
---

# Vue Vine

---

# Vue Vine

* "Finally" a way to solve a pet peeve of many Vue developers

<VClicks>

* Multiple components in one file, while keeping the Vue Template syntax
* Extra library and opt-in (not part of Vue core)
* Will continue to evolve

</VClicks>

<Code v-click file="test.vine.ts">

````md magic-move {at: 5}
```ts
function MyComponent() {
  return vine`<div>Hello World</div>`
}

// This is also valid
const AnotherComponent = () => vine`<div>Hello World</div>`
```
```ts

function MyComponent() {
  return vine`<div>Hello World</div>`
}

// This is also valid
const AnotherComponent = () => vine`<MyComponent />`
```
````

</Code>

---
layout: intro
---

# Nuxt 4

Why isn't it out yet?

---

# Nuxt 4

<VClicks>

* Was planned for last year (1 major per year)
* Didn't happen last year!
* Waiting for Nitro v3 - we simply didn't expect it to take that long
* Otherwise, it would have been out already without Nitro v3
* Major Nuxt Core breaking changes are already done and can be tested

</VClicks>

---
layout: intro
---

# Why does Nitro take long?

[Well](https://unjs.io/relations?u[]=automd&u[]=bundle-runner&u[]=c12&u[]=changelogen&u[]=citty&u[]=confbox&u[]=consola&u[]=cookie-es&u[]=crossws&u[]=db0&u[]=defu&u[]=destr&u[]=fontaine&u[]=fs-memo&u[]=get-port-please&u[]=giget&u[]=h3&u[]=hookable&u[]=httpxy&u[]=image-meta&u[]=ipx&u[]=jimp-compact&u[]=jiti&u[]=knitwork&u[]=listhen&u[]=magic-regexp&u[]=magicast&u[]=mdbox&u[]=mkdist&u[]=mlly&u[]=mongoz&u[]=nanotar&u[]=nitropack&u[]=node-fetch-native&u[]=nypm&u[]=ofetch&u[]=ohash&u[]=pathe&u[]=perfect-debounce&u[]=pkg-types&u[]=radix3&u[]=rc9&u[]=scule&u[]=serve-placeholder&u[]=std-env&u[]=theme-colors&u[]=ufo&u[]=unbuild&u[]=uncrypto&u[]=unctx&u[]=undocs&u[]=unenv&u[]=unhead&u[]=unimport&u[]=unpdf&u[]=unplugin&u[]=unstorage&u[]=untun&u[]=untyped&u[]=unwasm&u[]=uqr&u[]=webpackbar&showDependencies=true&showDevDependencies=false&showChildren=false)

---

# Why does Nitro take long?

* A lot of work to reshape it

<VClicks>

* Major version of the "express-level" web framework h3
* Work on the router (previously radix3, now rou3)
* Unenv to support different runtimes and targets
* Unstorage v2
* Caching layer improvements
* Adapting to the ecosystem
* Vite 6 integration
* [and more...](https://github.com/nitrojs/nitro/pull/2521#issuecomment-2551288443)

</VClicks>

---
layout: intro
---

# 2025 is the Year of Nuxt 4 
No surprise here, right?

---

# The Meta Framework

<div class="space-y-8">
<VClicks>

> It's easier than ever to learn a new framework, and there's [...] less reason than ever to learn a new framework if you're really good at one.

> **The biggest reason to change is the meta framework**. The meta framework is where [...] all of the new important stuff is happening.

> So it's more **important to pick a meta framework you like** than [...] which front end framework you want. 

</VClicks>
</div>

<div v-click class="flex flex-col mt-8 items-center">
<img src="https://avatars.githubusercontent.com/u/1950463?v=4" alt="Justin Schroeder" class="h-20 w-20 rounded-full mx-auto">
<a class="text-xs mt-2" href="https://share.transistor.fm/s/39e69889#t=13m13s">Justin Schroeder in DejaVue #E045</a>
</div>

---
layout: intro
---

# So, what will come to Nuxt in the future?

Here are some ideas... (NOT "officially" confirmed)

---

# Future Features

<VClicks>

* SSR Streaming
* Better E2E typesafety (typed query params and body)
* Improved route groups features
* CLI improvements (comeback of the wizard?)
* Runtime Config and Env validation
* Service Worker layers
* Devtools supporting a11y and perf hints + **fixes**
* Better AI support (hey llms.txt)
* Security improvements (e.g. including [CSP generation](https://github.com/nuxt/nuxt/discussions/30404))
* And many more improvements (perf, DX, and so on)

</VClicks>

---
layout: intro
---

# <logos-nuxt-icon /> is <noto-fire />

---
layout: intro
---

# Rustification

---

# Rustification - Rolldown

<VClicks depth="2">

* Rust-based rollup-compatible bundler combining the best of the previous tools
  * Speed of esbuild
  * Simple & Flexible Rollup Plugin API & Ecosystem
  * Advanced features for optimization that webpack offers
* Drop-in package for `vite` called `rolldown-vite`
* [Beta already available](https://vite.dev/rolldown)
* Phases
  * (1) Official Announcement of `rolldown-vite`
  * (2) Merge of `rolldown-vite` and `vite` - Optional Full Bundle mode (can happen earlier)
  * (3) Full Bundle Mode by Default 

</VClicks>

---

# Why Full Bundle Mode?

---

# Why Full Bundle Mode?

<VClicks>

* Vite's unbundled dev server is fast but not free of problems
  * Dev/Prod inconsistency causing hard-to-debug issues
  * Performance hits in large apps due to many network requests

* Full Bundle Mode benefits
  * Faster startup for large apps
  * Consistent dev/prod behavior
  * Fewer network requests during dev
  * Efficient HMR with ESM

</VClicks>

---

# Rustification - OXC

<VClicks>

* Rust-based compiler for JavaScript and TypeScript
* Parser, Linter, Formatter, Transformer, and way more
* Is [adopted](https://github.com/vitest-dev/vitest/pull/7472) [more](https://github.com/unjs/unenv/pull/417) [and](https://github.com/react-querybuilder/react-querybuilder/pull/778) [more](https://github.com/intlify/vue-i18n/pull/2067) [throughout](https://github.com/tamagui/tamagui/commit/33376ecb50b9f23eab175925dd8b79983a667ba9) the ecosystem
* Powers Rolldown but can be used standalone too

</VClicks>

---

# Oxlint

<VClicks>

* In Beta
* Can be used to replace ESLint (fully and partially)
* >500 rules included at the moment
* Migration script to migrate away from ESLint
* ESLint plugin to disable all rules that are enabled in Oxlint
* We need [your input on JavaScript Lint Plugins](https://github.com/oxc-project/oxc/discussions/10342)

</VClicks>

---

# `oxc-minify`

<VClicks>

* Alpha release
* Outperforms esbuild
* [Benchmark](https://github.com/privatenumber/minification-benchmarks#%EF%B8%8F-minifier-showdown)

</VClicks>

---
layout: intro
---

# The future of Vue and Nuxt is **exciting**!

And of the whole ecosystem too

---

## Ready for more? Then <span class="inline-block bg-gradient-to-r from-blue-600 via-red-500 to-green-400 bg-clip-text text-transparent">follow</span> along!

<div class="flex mx-32 gap-8 my-auto justify-around items-center">
  <Qrcode v-click class="max-w-xl" url="https://www.youtube.com/@TheAlexLichter/" note="My YouTube Channel @TheAlexLichter" />
  <Qrcode v-click class="max-w-xl" url="https://dejavue.fm/?ref=vuejsde2024" note="The DejaVue Podcast &nbsp; dejavue.fm" />
</div>

---
layout: intro
---

# Thanks a lot to my sponsors!
<img src="https://raw.githubusercontent.com/TheAlexLichter/static/main/sponsors.svg" class="h-80 mx-auto" alt="My GitHub sponsors">

---
layout: two-cols
heading: Thank you for your attention!
---

<template v-slot:default>
<div class="flex flex-col justify-center items-center h-full">
<img
  class="w-75 rounded-full"
  src="https://lichter.io/img/me@2x.webp"
  />
  <h2 class="mt-4">Alexander Lichter</h2>
</div>
</template>

<template v-slot:right>

* <VoidzeroIconsVoidzeroLogo class="text-white" width="4rem" height="auto" /> DevRel
* <mdi-account-check class="dark:text-green-100 text-green-700" /> **Web Engineering Consultant**
* <mdi-microphone /> Speaker & Instructor
* <logos-nuxt-icon /> Nuxt.js Team
* <mdi-github /><logos-bluesky class="text-sm mb-1 text-blue-400" /><mdi-youtube class="text-red-500" /><mdi-twitch class="text-purple-700" /> @TheAlexLichter
* <mdi-web /> [https://lichter.io](https://lichter.io)

</template>

<style>
  ul {
    @apply space-y-2 mt-10 text-xl h-full;
  }
</style>