# rconfig

> Remote config, A/B experiments and server-driven UI for any app.

rconfig changes what your app does **without a release**: typed parameters with defaults, conditions that target
a platform, version, country or custom signal, staged rollouts, A/B and bandit experiments, and 14 ready-made in-app
UI templates (announcements, update prompts, paywalls, surveys…). A publish reaches running apps in seconds over
realtime; usage comes back as analytics.

It is one Kotlin Multiplatform SDK with an idiomatic surface for every kind of app:

| You build | Start here |
|---|---|
| Kotlin Multiplatform (Android · iOS · desktop · web) | [KMP quickstart](https://github.com/MobileByteLabs/kmp-remote-config/wiki/quickstart-kmp) |
| Android only — Kotlin (Hilt · Koin · Dagger · no DI, Compose or Views) or Java | [Android quickstart](https://github.com/MobileByteLabs/kmp-remote-config/wiki/quickstart-android) |
| iOS only — Swift / SwiftUI | [iOS quickstart](https://github.com/MobileByteLabs/kmp-remote-config/wiki/quickstart-ios) |
| Desktop only — Compose Desktop, Swing or Java | [Desktop quickstart](https://github.com/MobileByteLabs/kmp-remote-config/wiki/quickstart-desktop) |
| Web only — TypeScript / JavaScript | [Web quickstart](https://github.com/MobileByteLabs/kmp-remote-config/wiki/quickstart-web) |
| A backend — Node, Deno or Bun | [Server-side config](https://github.com/MobileByteLabs/kmp-remote-config/wiki/server) |
| Using an AI agent | [One prompt to integrate](https://github.com/MobileByteLabs/kmp-remote-config/wiki/agents) |

**One instance, your DI.** Initialise the SDK once — Koin, Hilt, Dagger or by hand — and inject `RemoteConfig`
into ViewModels and composables or reach it as `RemoteConfig.instance`; values are `Flow`s, `suspend` calls and Compose
state. See [Initialise once, use anywhere](https://github.com/MobileByteLabs/kmp-remote-config/wiki/dependency-injection).

**How it fits together.** You author drafts in the [dashboard](https://rconfig.mobilebytesensei.com), the
[CLI](https://github.com/MobileByteLabs/kmp-remote-config/wiki/cli), the [admin API](https://github.com/MobileByteLabs/kmp-remote-config/wiki/rest-api) or an [AI agent via MCP](https://github.com/MobileByteLabs/kmp-remote-config/wiki/mcp). Nothing reaches devices until
you **publish**; every publish is a numbered version you can roll back. Apps fetch with a publishable key
(`rck_…`) that is bound to your [registered platforms](https://github.com/MobileByteLabs/kmp-remote-config/wiki/security).
