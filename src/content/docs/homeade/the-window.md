---
title: The HomeADE window
description: The sidebar, the sections, search, row actions, the two looks, and what is the same as the phone.
---

The window is a sidebar of sections on the left and the open section beside it. An open chat stays on the right while you move between sections. On the Mac it opens from the antenna menu or the Dock; on Windows from the tray.

## Sidebar

- **Search** at the top (⌘K or Ctrl-K) finds projects, areas and chats by name, with every other note folded under Other notes and an **Ask Claude about "…"** button that opens a chat with the matching notes in front of it.
- Sections: Today, Sessions, Email, Messages, Calendar, Ingest, Outbox, Projects, Areas, Tickets (when a machine has a queue), Harness, Settings. Drag a row to reorder it, right-click to hide it; Settings → Sidebar does the same with buttons. Today and Settings never hide. Saved agents are under Harness (open the Claude card, then Agents), not a row of their own.
- The foot shows Claude, Grok and OpenAI Codex limits as meters, the live dot, Look and Sign out, and the version. Hover over the meters for each window's reset time; click them to check again.
- When other machines are paired as peers, an **on \<name\>** menu switches the whole window to show that machine.

## Sections

**Today, Email, Messages, Calendar, Ingest, Projects, Areas** are the phone's sections with the same rows. Row buttons appear under a row on hover (always, on a touch screen): archive, delete, unsubscribe, Triage with the exact-plan dialog, add to calendar, Open (the reader, with the email's HTML in a frame), Respond with AI (the draft sheet with From, attachments and Send), Send to AI. Ingest rows have Triage (a scan's opens its folder and name first) and File private for scans, Transcribe for a recording, Send to AI and Delete. Cards have Rename and Archive and open the note reader. The Work Log lists archived roll-ups and ticked to-dos with Restore.

**Auto-speak**: the speaker button in a chat's header reads each new reply aloud as a one- to three-sentence summary. Green with the word Speak means on. It is one switch for this computer, not per chat: every chat's button flips it, and so does Settings → Auto-speak. Opening or reloading a chat reads its title and the last summary. Esc, typing, the MIC, Send or leaving the chat stops it; Esc leaves Auto-speak on. On a Mac it uses the best installed Apple voice (download a Premium or Enhanced one in System Settings → Accessibility → Spoken Content); on Windows it uses the Windows voices, Natural ones first.

**Outbox** lists the drafts in the vault's `Outbox` folder, each with a big **COPY** button. Click a row to read the whole draft, with COPY and **Done** (asks first, then moves the note to the Mac's Trash). Today shows a row when drafts are waiting.

**Sessions** is covered on [its own page](/embry-wiki/homeade/agents/).

**Harness** is one screen per machine, in three parts. **Services** lists the mail, messages and connectors the machine can reach, with the ones that need a sign-in first; **+ Connect a service** adds one. **Programs** has a card each for Claude, Codex and Grok: signed in or not, and how much of its limit is left. A program that is missing shows Install; one that is signed out shows Sign in. **Jobs** lists the scheduled runs and opens Compare models for that machine. Click a line to open its page, and **‹ Harness** to come back. A program card opens to Models, Skills and Agents, then Hooks, Rules and Commands under Advanced. The Agents tab lists the saved roles, and a click opens one so you can change its description, model and tools. The phone has the same screen. See [Skills, rules, hooks, connectors](/embry-wiki/concepts/skills-rules-hooks-connectors/).

**Settings** is covered on [its own page](/embry-wiki/homeade/settings/).

## Back and reopening

Every section but Today shows **‹** and the name of the screen before it, above the title. Click it, or use the browser's or mouse's Back, to step back one screen at a time; Today is the start. That Back leaves the open chat where it is. In a narrow window the chat covers the section and has **Close** to put the section back.

On the phone, leaving a chat leaves a line above the section bar with the title and, when it has one, the last sentence. Tap the line to return to the chat. The × hides the line. The chat keeps running.

The window reopens where you left it: the same section, the same chat, the search you typed, and the note or agent page you had open. A chat that was closed since opens the Sessions list instead.

## Looks

**DOS** (green phosphor on black) or **Professional**, from the sidebar foot. The choice is per browser or per Mac.

## Keyboard

⌘N new chat, ⌘1 to ⌘9 the sidebar rows, ⌘K search, ⌘, Settings, ⌘R reload. In a chat, Return sends and Shift-Return breaks a line. Esc stops the reply and puts your message back in the box. The up and down arrows recall what you sent. ⌘⇧D (Ctrl+Shift+D on Windows) starts and stops dictation. While you speak, the words appear dimmed at the cursor and fill in every second or two. When you stop, the final text replaces them, and nothing is sent. Esc throws the recording away and leaves the box as it was. Speech is turned into text on this computer; it never goes to the cloud.

### Three-key shortcuts and a macro pad

A three-button macro pad runs the window with one hand. **Settings → Shortcuts** shows the pad's three buttons first, then what every press of them does.

- **Pad keys:** the key each button sends. The defaults are **Left = F22**, **Center = Control twice** and **Right = F24**. To change one, click it, then press that button on the pad. F22, F23 and F24 always work as Left, Center and Right too.
- **Control twice** is the dictation key on the iPhone and the Mac, so a center button that sends it still starts dictation in other apps. In HomeADE, one Control-Control click counts as one press of the center button. On a Mac with system dictation, macOS turns dictation on and off itself, and HomeADE leaves it alone.
- **What each press does:** each press made from the three buttons has its own action: Left, Center and Right, each of them twice, Center + Left, Center + Right, Left + Right, and all three. The defaults:
  - **Left / Right:** previous / next chat. Each tap moves one chat at once.
  - **Center:** mic on or off. With Whisper, a press starts a recording and the next press stops it; a Center key that can be held (F23) also holds to talk.
  - **Center twice:** send.
  - **Center + Left / Center + Right:** scroll up / down, one step per press, and it keeps going while a button is held.
  - **Left + Right:** reload HomeADE. A recording in progress is thrown away, and text in the box is not kept.
  - **All three:** the **New chat** picker. It lists **No agent** on each model, then each agent with its model. Left and Right move the highlight; press Center twice (or Enter, or click a row) to start; Center + Left (or Esc) cancels.
- **All three twice** closes the open chat. To confirm, press Center twice or Enter; to keep it, press Center + Left, Center + Right or Esc.
- A key with something on **twice** waits a moment before its single press acts; **None** acts at once.
- **More: other keyboard shortcuts** gives actions keys of their own on any keyboard: **Close the chat**, **Clear the box**, **Esc**, **Reload HomeADE**, **Send**, **New chat**, **Scroll up** and **Scroll down**. A row takes up to three keys pressed together, or Control twice. A key set on one row comes off the row that had it.

### Whisper or system dictation

Settings → Dictation picks what the microphone button and Talk use, for this window only.

- **Whisper (HomeADE)**, the default: as above. Whisper adds punctuation, and the final words land when you stop.
- **System dictation**: the button and Talk put the cursor at the end of the box and start the computer's own dictation (macOS Dictation on a Mac, Windows voice typing on Windows). The words appear as you talk, with no wait afterward. Tap Talk (or the button) to start and tap it again to stop; the words stay in the box. Double-tap Talk stops dictation and sends the box. Talk + Previous chat stops it and clears the box; Talk + Next chat throws away what you just said. In a plain browser the box is focused and a note says which key to press (Control twice on a Mac, Win+H on Windows).
