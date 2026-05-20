# Comet Browser Agent

A Comet-browser-inspired autonomous browsing agent for Gastown.

## What it does

Replicates the behaviour of the Comet browser assistant:
- Reads and interacts with web pages multi-step
- Summarises content
- Executes workflows via an LLM-driven perception→plan→action→verify loop
- Supports Gmail + Calendar stubs via OAuth-like connectors
- Multi-tab Coordinator
- Session memory and shortcuts/background task engine

## Architecture

```
comet-agent/
  src/
    index.ts              CLI entry point
    types/index.ts          shared types
    browser/
      engine.ts             Playwright BrowserEngine
      dom.ts                DOM snapshot helpers
    agent/
      loop.ts               AgentLoop (perception→action)
      memory.ts             SessionMemory (ring buffer)
      planner.ts            AgentPlanner (LLM planner)
    tools/
      index.ts              ToolRegistry
      browser.ts            navigate, click, type, scroll, screenshot
      text.ts               summarize, extract, compare
      email.ts              draft inbox read
      calendar.ts           events + booking
      shopping.ts           product compare and add to cart
      shortcuts.ts          background task engine
    integrations/
      oauth.ts             OAuthConnector base
      gmail.ts             GmailConnector
      calendar.ts          CalendarConnector
    config/
      index.ts             env / config file loader
  tests/
    engine.test.ts
  README.md
  Dockerfile
  package.json
  tsconfig.json
  vite.config.ts
```
