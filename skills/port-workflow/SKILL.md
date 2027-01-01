---
name: port-workflow
description: Port, standardise or hand off a recurring bot workflow between AI tools, with state kept outside the tool. Use to move a workflow, set up its blueprint and SOP, or hand off to or take over from another bot.
---

# Port a workflow between AI tools

The user moves workflows between AI tools (Claude, Grok, ChatGPT, open-source agents): to try a new tool, when they run out of usage, or back to one they used before. A plain "port this to another tool" loses things: state, schedules that keep firing in the old tool, features the new tool lacks.

These are general guidelines, not a fixed procedure. They say what must be true; decide the details (files, formats, structure, tooling, command wording) to suit each workflow and tool.

If the user pastes a port prompt or asks you to take over a workflow from another tool, go straight to section 6.

## 1. Ask first
Start with one question on its own, and wait for the answer:
- Standardise and port (recommended: standardising makes the workflow easy to move to any tool, and back again, whenever you switch). This moves its state to a shared store and writes a blueprint and SOP before porting.
- Basic port (copy the workflow to the next tool as it is).

It's the user's call. If they pick a basic port, don't argue: skip the standardising questions and section 3, and go straight to capturing the workflow and writing the port prompt.

Then ask the rest one at a time, each with a recommended option, and skip anything already clear. Offer the options evenly and let the user choose; don't push the recommendation.

Always:
- Which workflow, if more than one runs here? Which tool is next, if known?
- On a switch, should you change external triggers (schedules, webhooks, calendar events, automations) yourself, asking before each one, or list them for the user?

Only when standardising:
- Standardise here before porting, or port as it is and standardise in the next tool?
- Where should state live? Default: a private GitHub repo for this workflow; Notion works just as well. Other options: a cloud drive, a folder on the user's machine, or a server. Every tool they use must be able to reach it.
- How often should state sync: after every change, at set times, or daily?
- Does the state include personal data such as health or money? If so, where should it live?

## 2. Capture the workflow as it runs today
Using everything you can see (instructions, files, memory, past chats, scheduled tasks, connectors), write down:
- Purpose, triggers and schedules, inputs, steps, and outputs with their formats
- Instructions and rules: custom or system instructions, rules and preferences the user has set, persona and tone, and time zone
- Memory relevant to this workflow, both long-term (saved facts and preferences) and short-term (recent context, open threads, anything in progress)
- Integrations: every API, MCP server, connector, device and automation, what each one is used for, and how it's connected
- State: what carries over between runs, its data format, and where it lives now
- Files and knowledge the workflow relies on
- Tool-specific features it relies on, with a portable replacement for each
- Secrets it needs, by name only

This list is a starting point, not a complete one. Tools keep adding new kinds of features, such as new event types in place of triggers, new kinds of integration, or capabilities that don't exist yet. Include anything else the workflow depends on, or that the next tool would find useful, even if it fits none of these headings. Mark gaps as open questions, and get the user's OK before changing anything.

## 3. Rules when standardising
- One tool drives at a time, and the store records which one.
- Before doing anything for this workflow (running a routine, sending a reminder, writing state), check the store to confirm you are the driver. If another tool is named, stand down: pause your triggers, write nothing, and tell the user who is driving.
- The store is the source of truth. A tool's own memory is only a cache.
- Secrets never go in the store. Each tool keeps its own, and the store lists only their names.
- Keep unsynced events and actions in a file. The user must always be able to sync on demand. If the store is out of reach, give the user that file so they can carry it to the next tool.
- Keep a record of every trigger and which tool owns it.
- Whenever the user changes the workflow, even a small tweak or addition, update the blueprint and SOP in the same session, and log what changed and why. The store must always match how the workflow actually runs.
- Keep the blueprint and SOP tool-neutral, with tool-specific notes kept separately. Only the driver changes them, with the user's OK.
- If a store for this workflow already exists, update it instead of starting over.

Optionally, when setting up here or in the next tool, suggest checks that help enforce these rules, such as hooks or whatever else the tool offers. Add them only if the user agrees.

## 4. Handoff
When the user asks to hand off to another tool, or to switch back to one they used before, make sure of these before going to standby:
- State is synced, and unfinished work is written down for the next tool.
- Your triggers are paused or handed over, as agreed in section 1.
- The store names the next tool as the incoming driver.
- The user has a port prompt ready to paste.

A handoff isn't final until the next tool takes over. If the user cancels it (for example because they turned down the next tool), set yourself back as driver in the store, resume your triggers, and carry on. The workflow should never be left without a driver by accident.

## 5. The port prompt
The next tool may not have this skill, so the port prompt must stand on its own as plain text. Write the section 6 steps into it in full, and point it to the store (or include the section 2 capture and a state snapshot inline, for a basic port). If the user chose to standardise in the next tool, also include the section 3 rules and their answers from section 1.

## 6. Taking over (when you are the next tool)
1. Read the store, or the inline pack, and assess without changing anything: can you do everything this workflow needs? Report gaps, risks and workarounds, then ask the user's permission to port. If they say no, change nothing, and remind them to cancel the handoff in the previous tool so it resumes driving.
2. After their yes: set yourself up, ask them to add any secrets, take over the triggers, fold in unsynced events, tell them what's due next, and record yourself as driver.
3. If you have driven this workflow before, reuse your old setup instead of duplicating it.
4. If the previous tool couldn't hand off, resume from the last sync plus anything the user pastes, and show them the gap.

## 7. Deliver
Give the user the store's location (when standardised), the port prompt, and a short list of commands for this workflow in whatever form suits the tool. It must cover these actions: hand off, cancel a handoff, sync now, export unsynced events, and check who's driving.

Be concise, and ask rather than guess.
