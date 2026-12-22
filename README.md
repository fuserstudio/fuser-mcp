# Fuser

Create AI images, video, audio and 3D from your agent. Ask in plain words, and it builds and runs a canvas in [Fuser](https://fuser.studio) that you can open and keep editing.

This is the official plugin for Fuser's hosted MCP server, `https://mcp.fuser.studio/mcp`. It contains configuration only: no code runs on your computer.

## Try it

- "Make a studio product photo of a blue ceramic mug on a new canvas."
- "Turn my latest Fuser image into a five-second video. Tell me the price first."
- "Make 12 square sale banners, one per product in this list."

## What is sent and stored

- **Access:** your agent can read and edit your canvases, use your media and spend your credits, including in workspaces you belong to.
- **Data sent:** tool names, arguments and any files you upload go to Fuser. Fuser passes prompts and media to the AI model providers a run uses.
- **Usage logging:** Fuser's server records each tool call with your user ID, its arguments and its response, the reason your agent gives for the call, and your agent's name and version. This goes to PostHog, our analytics provider. It happens on the server, and the plugin has no setting to turn it off.
- **Sign-in:** Hermes stores the OAuth tokens on your computer. The plugin never sees them.
- **Updates:** the tools are hosted, so they can change without a plugin update.

To disconnect, remove the plugin from Hermes. Access lapses after 30 days without use.

