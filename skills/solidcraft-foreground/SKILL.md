---
name: solidcraft-foreground
description: Build or edit a SolidCraft design in the visible desktop app when the user asks to watch the model take shape, work live, or keep SolidCraft in the foreground.
---

# SolidCraft in the foreground

## Connect before editing

1. Bring the installed SolidCraft desktop app forward. On macOS, use `open -a SolidCraft`. Keep the window visible on the current desktop or Space. If the agent cannot show the window, ask the user to bring it forward.
2. Use the existing SolidCraft MCP connection. Probe it with `inspect_design` using `{"measure":false,"sketches":false}`. Check the latest reply for a headless notice. If the `version` tool is exposed, `version {}` explicitly reports `mode: "app"` when connected to the desktop. The tool descriptions can still say headless after the server has connected. An empty design or a model render can come from either mode.
3. If the probe is still headless, have the user check **Preferences → Assistant → Agents through MCP → Let AI agents connect** in SolidCraft and probe again. Auto mode can switch to the app while its headless session has no design work. If modeling already began headlessly, preserve any work the user needs, then reconnect with a fresh MCP session and verify the desktop connection before resuming. For a client that must wait for a specific window, the [SolidCraft MCP guide](https://docs.solidcraft.io/guide/mcp.html#choosing-a-mode) documents `solidcraft --control PORT` and `solidcraft-cli mcp --connect 127.0.0.1:PORT`. Pause before editing if the live connection is unavailable.

## Make each stage visible

- Confirm the target tab before editing. `call_command` with `id: "document.list"` lists the desktop tabs and flags `start_page: true` when the Start page covers them. Use `document.activate` with the target `document_id` to show it, including when it is already active behind Start. For a new design, use `file.new` with `new_tab: true` to preserve open work. Run tab changes outside rollback batches.
- Use SolidCraft's bundled `skill_reference` for the CAD workflow. Use `solidcraft-modeling` for a new part and `solidcraft-editing` for changes to an existing design.
- Build in short batches that leave something recognizable on screen, such as the base solid, the cuts, then the finishing details. Tell the user what they are about to see before each meaningful stage. Wait for the batch result and check the geometry before sending the next stage. If a call returns `still running:`, use `pending` to retrieve its result.
- Frame the design with `view.fit` when it is out of view. Keep the user's camera when it already shows the work. If visibility is uncertain and `screenshot` is exposed, use `{"source":"window"}` to check the actual app frame. A minimized window or a window on another macOS Space may provide no frame.
- If the user asks to see the agent pointer, use `agent_cursor {"show":true}` when exposed. It changes the desktop preference. The same tool can read the current settings and set pointer speed or camera follow.
