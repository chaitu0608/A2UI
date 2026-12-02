# A2UI in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [google/A2UI](https://github.com/google/A2UI) by Google · License: Apache-2.0 (see LICENSE).

**Layer:** Faces — How you see what agents are doing, and how agents show results as real UI.

## What it is

A protocol plus renderers (web, Flutter, others) and agent SDKs. The agent streams a declarative JSON description of components and data; the client renders them natively from a trusted catalogue, so generated UI stays safe.

## Its job in a swarm

The output face. Agents return forms, cards, tables and charts that the user can act on.

## Install

```bash
git clone https://github.com/google/A2UI  # then see samples/
```

## Quick start

```json
{
  "version": "1.0",
  "updateComponents": {
    "surfaceId": "main",
    "components": [
      { "id": "root", "component": "Column", "children": ["title", "deploy"] },
      { "id": "title", "component": "Text", "text": "Deploy to production?" },
      { "id": "deploy", "component": "Button", "child": "deploy_label",
        "action": { "event": { "name": "deploy" } } },
      { "id": "deploy_label", "component": "Text", "text": "Deploy" }
    ]
  }
}
```

## Wiring it in, step by step

1. Pick a renderer for your client (Lit/web, Angular, Flutter…).
2. Give your agent the A2UI v1.0 schema and component catalogue (specification/v1_0).
3. Stream surface updates from the agent.
4. Handle user actions back in the agent.

## Works well with

- **A2A Inspector** — Inspect, debug and validate A2A agents in your browser. ([mirror](https://github.com/chaitu0608/a2a-inspector))
- **ADK Web** — The Agent Development Kit developer UI: watch every agent, tool call and event live. ([mirror](https://github.com/chaitu0608/adk-web))
- **Genkit (AI Flow Kit)** — Open-source framework for AI apps and agents in TypeScript, Go and Python. ([mirror](https://github.com/chaitu0608/ai-flow-kit))

## Check it is connected

This is a library/protocol used inside your app; there is no machine-level check. The dashboard shows the mirror and upstream activity.

## Official documentation

https://a2ui.org
