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

Three actions run the window with one hand: **Previous chat** (Ctrl+Shift+←), **Talk** (Ctrl+Shift+D) and **Next chat** (Ctrl+Shift+→). A three-key macro pad can send them. Change the keys in Settings → Shortcuts.

- **Previous chat / Next chat:** each tap moves one chat at once, so quick taps scroll the list.
- **Talk:** hold to speak. The words show dimmed in the box as you talk, and the final text lands unsent when you let go. With Whisper only a hold listens; a quick tap does nothing. With system dictation, tap Talk to start and tap it again to stop (macOS takes no sound while a key is held). Double-tap it to send.
- **Two keys together:** Talk + Previous chat = Clear prompt (empties the box). Talk + Next chat = Esc (with dictation, it throws away what you just said). Previous chat + Next chat = Refresh: the window reloads, as ⌘R does. A recording in progress is thrown away, and text in the box is not kept.
- **All three keys together** opens the **New chat** picker. It lists **No agent** on each model, then each agent with the model it runs on. The highlight starts on the model or agent picked above the chat list. Previous chat and Next chat move the highlight; double-tap Talk (or press Enter, or click a row) to start the chat; press Talk + Previous chat (or Esc) to cancel. The **+ New chat** button still starts a chat at once.
- **All three twice** = close the open chat. To confirm, double-tap Talk or press Enter; to keep the chat, press Talk + Previous chat, Talk + Next chat, or Esc.
- Settings → Shortcuts can give Previous chat and Next chat a double-tap too. A key with a double-tap waits a moment before its single press acts; **None** (the default for both) acts at once.
- Every other action can have a key of its own too: **Close the chat**, **Clear the box**, **Esc**, **Reload HomeADE**, **Send** and **New chat**. They start with no key. Click the row, then press the keys you want. One press acts at once; the key combinations above still work.
- **Two keys as one shortcut:** any row except Talk can take two keys pressed together, for example two macro buttons that each send their own key. Click the row, then press both. The row shows them as `⌃⌥1 & ⌃⌥2`. Either key alone keeps doing what it did before.

### Whisper or system dictation

Settings → Dictation picks what the microphone button and Talk use, for this window only.

- **Whisper (HomeADE)**, the default: as above. Whisper adds punctuation, and the final words land when you stop.
- **System dictation**: the button and Talk put the cursor at the end of the box and start the computer's own dictation (macOS Dictation on a Mac, Windows voice typing on Windows). The words appear as you talk, with no wait afterward. Tap Talk (or the button) to start and tap it again to stop; the words stay in the box. Double-tap Talk stops dictation and sends the box. Talk + Previous chat stops it and clears the box; Talk + Next chat throws away what you just said. In a plain browser the box is focused and a note says which key to press (Control twice on a Mac, Win+H on Windows).
