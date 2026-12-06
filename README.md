<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Dev Goswami: Incoming Software Engineer Intern at JPMorganChase, AI and Full-Stack Engineer, 2x Hackathon Winner" src="./assets/hero-dark.svg" width="100%" />
</picture>

## Selected work

**JPMorganChase Code for Good: Grant Helper** · **1st Place, Sturge-Weber Foundation Challenge** (Nov 2026) · Team Lead & Full-Stack Engineer  
Led a 4-person team to ship a grant-finding and drafting app in 24 hours: wrote the API contract, split work across 35 issues, and authored **42 of 60 PRs**. Deployed the AWS EC2 backend (zero-LLM rule-based lead scoring, leads tracker, source-checked drafting route), CI merge gate that blocked hallucinated grant text, and a held-out chatbot eval harness.  
`Next.js` `TypeScript` `Tailwind CSS` `Supabase` `AWS EC2` `Anthropic SDK`

**[Albie](https://github.com/builtbyd3v/Albie)** · **1st Place Overall + MLH Best Open Source**, Gator Hack V at UF AI Days (Oct 2026) · Team of 5  
Designed the voice architecture for a Meta Quest 3 AI coding assistant (FastAPI streaming to Grok Voice 3.0 + Claude Agent SDK) and authored **53 of 85 merged PRs**. Raised speech accuracy from **10% to ~90%** across 2,339 eval turns on 3 parallel hubs, built a 60-tool MCP + realtime registry with an error and overfitting watcher, and cut editor latency from **0.3-1.1 s to <0.1 s** via a VS Code extension streamed over WebRTC.  
`Python` `C#` `Unity` `FastAPI` `Claude Agent SDK` `Grok Voice 3.0` `WebRTC`

<!-- TODO: Update Burrow bullets and stack before merging -->
**Burrow** · Solo · Always-on cloud for AI coding agents (Nov 2026)  
Built an always-on 2-node home cloud (RTX 4070 Ti, RTX 3060 Ti) running Claude Code, Codex, and Gemini agents in parallel from a MacBook or phone, with one-command sync of 70 agent skills and passwordless reboot recovery. Self-hosted Coolify behind a Cloudflare Tunnel (`*.devgoswami.com` HTTPS, zero open router ports, admin on Tailscale, verified over cellular with a 10-check script).  
`Linux (WSL2)` `Docker` `systemd` `Tailscale` `Cloudflare Tunnel` `Coolify`

**[samehere.dev](https://samehere.dev)** · Solo · Launched Oct 2026  
Hackathon teammate profiles for CS students where every stat is counted from real data (Devpost-verified prizes, shipped projects, GitHub contributions). Cut uncached Vercel card render from **4.5 s to ~1 s** by drawing the heatmap as one SVG; ships as a link preview, an image, and an Apple Wallet pass.  
`Next.js` `React` `TypeScript` `Supabase` `Tailwind CSS` `Apple Wallet`

## Open source

**5 merged PRs** to **[nodeterm](https://github.com/eneskirca/nodeterm)** (`TypeScript` `Electron` `whisper.cpp`):

- [#1284](https://github.com/eneskirca/nodeterm/pull/1284) **9x faster** macOS dictation (`5.97 s` to `0.64 s`) by tracing a silent CPU fallback to Metal shaders inside `app.asar`
- [#1279](https://github.com/eneskirca/nodeterm/pull/1279) Fixed a `4/4` speech-engine crash from uninitialized `whisper.cpp` params by patching the native binding
- [#1285](https://github.com/eneskirca/nodeterm/pull/1285) Raised Liquid Glass text contrast from `~1:1` to `>=3:1` at every transparency level with no frame-time cost
- [#1128](https://github.com/eneskirca/nodeterm/pull/1128) Added Cursor's agent CLI as a built-in agent (live status, usage meters, chat, resume, permission modes)

## Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/stack-light.svg" />
  <img alt="Languages: TypeScript, JavaScript, Python, Swift, SQL, HTML, CSS. Frameworks: React, Next.js, SwiftUI, FastAPI, Tailwind CSS, Node.js. AI: Claude Code, Claude Agent SDK, MCP, Grok Voice 3.0, LLM Evaluation, Agent Tool Design. Engineering: System Design, API Design, REST APIs, CI/CD, Test-Driven Development. Tools: Git, GitHub, PostgreSQL, Supabase, Vercel, Stripe, Xcode." src="./assets/stack-dark.svg" width="100%" />
</picture>

## Connect

[builtbyd3v.com](https://builtbyd3v.com) · [LinkedIn](https://linkedin.com/in/builtbydev) · [contact@builtbyd3v.com](mailto:contact@builtbyd3v.com)
