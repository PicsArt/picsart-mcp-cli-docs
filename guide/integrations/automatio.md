---
description: "Connect Picsart's hosted MCP server to Automatio by URL with OAuth sign-in to generate images, video, and audio from an Automatio chat."
---

# Automatio

Automatio is one AI agent for automation, coding and research, in one chat. It connects to remote MCP servers by URL. Nothing is installed: you paste the hosted Picsart server URL, sign in with your Picsart account, and the Picsart tools are available in your chats.

Official Automatio docs: [Integrations](https://automatio.ai/docs/integrations)

## Prerequisites

- An Automatio account at [automatio.ai](https://automatio.ai).
- A Picsart account. You sign in when you add the server. Generations spend credits from that account.

## Setup

1. In Automatio, open **Integrations** and select the **MCP** tab.
2. Choose **Add by URL** and fill in the fields:
   - **Name:** `Picsart`
   - **URL:** `https://api.picsart.com/gen-ai/mcp`
3. Choose **Sign in with the provider**, then **Save and continue**.
4. A Picsart sign-in page opens. Sign in and approve access.
5. Start a chat and ask: "List the available Picsart video models."

Do not choose the API key option. The Picsart MCP server uses OAuth sign-in and does not accept API keys.

## Use it

Describe the task in plain language, and name Picsart so that the agent picks its tools.

- "Use Picsart to generate a product image on a white background, 1:1."
- "How many Picsart credits does a 5-second video cost? Check before you generate."
- "Use Picsart to remove the background from this image URL."

For a full list of available tools, see the [MCP Quickstart](/guide/mcp-quickstart).

## Troubleshooting

**The sign-in page does not open.**

Confirm the URL is `https://api.picsart.com/gen-ai/mcp` exactly, including the protocol, and that **Sign in with the provider** is selected.

**The agent does not use Picsart.**

Check that the Picsart server is switched on in **Integrations > MCP**, then name Picsart in your request.

**"Insufficient credits."**

Ask the agent "What's my Picsart credit balance?" (the `picsart_credits` tool). Top up at [picsart.com](https://picsart.com).
