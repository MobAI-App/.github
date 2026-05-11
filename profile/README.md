# MobAI

AI tools for mobile apps.

MobAI helps AI agents work with real iOS and Android apps. Agents can see the screen, read the UI tree, tap, type, swipe, run flows, debug apps, and verify changes on real devices, emulators, and simulators.

The goal is simple: bring the AI coding loop to mobile development.

## Main project

### [MobAI](https://mobai.run)

Desktop app that connects AI coding agents to mobile devices.

MobAI works with:

- iOS and Android
- physical devices
- Android emulators
- iOS simulators on macOS
- Claude Code, Cursor, Windsurf, Codex, and other AI tools
- MCP, HTTP API, local agent workflows, and Claude Code plugins

Use it to:

- test mobile apps with natural language
- let agents inspect and fix UI issues
- automate repetitive mobile workflows
- generate screenshots
- debug native iOS apps
- build reusable app skills

## Open source projects

### [mobai-mcp](https://github.com/MobAI-App/mobai-mcp)

MCP server for MobAI.

Use MobAI from MCP-compatible tools like Claude Code, Cursor, Windsurf, Cline, and others.

### [mobile-harness](https://github.com/MobAI-App/mobile-harness)

A mobile harness inspired by browser-use/browser-harness.

It lets agents learn a workflow inside a mobile app, save it as a reusable skill, and run it again later.

In practice, it helps create a skill layer for mobile apps, even when the app does not provide a real API.

### [ios-builder](https://github.com/MobAI-App/ios-builder)

Build and debug iOS apps from Windows or Linux using GitHub Actions and a real iPhone.

Useful for Flutter and other mobile developers who do not want to switch machines just to build and install an iOS app.

### [iosbox](https://github.com/MobAI-App/iosbox)

Experimental Docker-based iOS build pipeline.

It uses your own Xcode.xip to extract the needed toolchain and SDK files. No Apple SDK redistribution.

### [aibridge](https://github.com/MobAI-App/aibridge)

A small bridge for sending context to terminal-based AI coding agents.

Works with tools like Claude Code, Codex, and Gemini CLI.

### [context-box](https://github.com/MobAI-App/context-box)

Chrome extension for selecting UI elements and sending rich context to AI tools.

It captures screenshots, bounds, HTML, CSS, and accessibility metadata.

### [chatgpt-auth-kit](https://github.com/MobAI-App/chatgpt-auth-kit)

Swift package for using a ChatGPT account to make API-style calls from iOS apps.

Includes OAuth flow, token storage, refresh logic, and a small client.

## Why MobAI exists

AI coding agents can write code, but mobile apps are still hard for them because they usually cannot see or use the app.

MobAI closes that loop.

The agent can:

1. launch the app
2. inspect the current screen
3. interact with the UI
4. reproduce bugs
5. change the code
6. verify the result on a real device or simulator

That makes agents much more useful for mobile development.

## Links

- Website: [mobai.run](https://mobai.run)
- GitHub: [github.com/MobAI-App](https://github.com/MobAI-App)
- Contact: contact@mobai.run
