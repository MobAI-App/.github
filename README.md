# MobAI

AI tools for building, testing, and automating mobile apps.

MobAI gives AI agents access to real iOS and Android devices, emulators, and simulators. Agents can see the screen, read the UI tree, tap, type, swipe, run flows, debug apps, and verify changes against a running mobile app.

The goal is simple: make mobile apps easier to build, test, and understand with AI.

## Main project

### [MobAI](https://mobai.run)

Desktop app for AI-powered mobile automation.

It works with:

- iOS and Android
- real devices
- Android emulators
- iOS simulators on macOS
- Claude Code, Cursor, Windsurf, Codex, and other AI tools
- MCP, HTTP API, Claude Code plugins, and local agent workflows

Use it to:

- test mobile app flows with natural language
- let coding agents inspect and fix UI issues
- automate repetitive mobile tasks
- generate screenshots
- debug native iOS apps
- build higher-level app skills and workflows

## Open source projects

### [mobile-harness](https://github.com/MobAI-App/mobile-harness)

A thin mobile harness inspired by browser-use/browser-harness.

It lets agents create reusable skills for mobile apps. The agent can learn a workflow inside an app, save it as a skill, and run it again later with self-healing behavior.

Think of it as a way to create a skill layer for mobile apps, even when the app does not provide a real API.

### [mobai-mcp](https://github.com/MobAI-App/mobai-mcp)

MCP server for MobAI.

It lets MCP-compatible AI tools control mobile devices through MobAI. Useful when you want Claude Code, Cursor, Windsurf, Cline, or another MCP client to interact with a real app instead of only reading code.

### [ios-builder](https://github.com/MobAI-App/ios-builder)

Build and develop iOS apps from Windows, Linux, or any platform.

It uses GitHub Actions for remote iOS builds and MobAI for on-device development.

### [iosbox](https://github.com/MobAI-App/iosbox)

Experimental Docker-based iOS build pipeline.

Build iOS apps in Docker by extracting the iOS SDK from your own Xcode.xip. Focused on research, prototyping, and build portability.

### [aibridge](https://github.com/MobAI-App/aibridge)

A CLI bridge for AI coding tools.

It wraps terminal-based assistants like Claude Code, Codex, and Gemini CLI, then exposes a local HTTP API so other tools can inject context into them.

### [context-box](https://github.com/MobAI-App/context-box)

Chrome extension for selecting UI elements on webpages and sending rich context to AI tools.

It captures HTML, CSS, accessibility data, screenshots, and bounding boxes. Works well together with AiBridge.

### [chatgpt-auth-kit](https://github.com/MobAI-App/chatgpt-auth-kit)

Swift package for signing in with a ChatGPT account and calling the Codex Responses API from an iOS app.

Includes auth flow, Keychain storage, token refresh, and a small built-in client.

## Why this exists

AI coding agents are getting better at writing code, but mobile development still has a big missing piece: the agent usually cannot see or use the app it is changing.

MobAI closes that loop.

Instead of only editing files, the agent can:

1. launch the app
2. inspect the current screen
3. interact with the UI
4. reproduce bugs
5. make code changes
6. verify the result on a real device or simulator

That makes AI much more useful for mobile apps.

## Links

- Website: https://mobai.run
- Contact: contact@mobai.run
- GitHub: https://github.com/MobAI-App