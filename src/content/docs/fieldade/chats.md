---
title: Chats
description: The Sessions screen, starting a chat, agents, the dots, Allow and Deny, branches, tags, pictures and files, dictation, the voice call, terminals.
---

The **Sessions** section lists every chat on every paired machine, then its open terminals and an **All sessions** tree of every other session on that machine grouped by folder (tap one to adopt it onto the list). Tap the **Models** button in the top bar to see each machine's available models and its current usage limits, including reset times. Pull down there to refresh. Claude models configured directly on the phone appear in their own group; direct API key limits aren't reported there.

## Starting a chat

Tap **+**. Pick a model (an ⓘ on each row says what it does best; **Terminal** is the last row). Pick a folder; inside a git repo, **Own branch** gives the chat its own branch (see [Agents working in parallel](/embry-wiki/concepts/working-in-parallel/)). For a Claude chat, the **Agent** row above the Start button picks a task-specific agent, or **No agent** for the full assistant; the button then reads **Start as Writer on Opus 5.5**. An agent runs on its own model, whatever model you picked first, and the row under the menu shows that model's price, a benchmark score and how the agent has done for you. The chat names itself after its first reply and guesses its project tag; rename or retag from a right swipe.

## Agents

An agent is a role with a short brief, a few tools and a model: a Filer that only files notes, a Writer with no web search, a Researcher that only writes into the inbox, a Shipper for code. A chat started as one keeps that agent for its life and shows it as a chip in the header beside the branch. Fewer tools means better choices, so each agent lists only what its job needs.

**Settings → the machine → Agents** is where an agent is set up. The top lists Claude, Codex and Grok: installed or not, and **Install** or **Sign in** when one is missing. Under that, **Saved agents** lists the roles on that machine, vault ones first, with each one's description, tools and model. **Make an agent** asks what it should do, then opens a chat that writes the file. Tap a saved agent for its page: what it does, the model it runs on, its tools in three groups (built-in, connectors, other), and its prompt. For an agent in the vault you can change the description, the model and the tools there and tap **Save**; a count past eight tools is flagged, since fewer tools means better choices. The prompt itself is edited in Obsidian (**Open in Obsidian**) or by a chat (**Ask a chat to revise**, which opens a chat with the file in front of it). A chat already running as that agent picks up a change on its next message.

## The dots

- **Red**: waiting for you to allow or deny something.
- **Pulsing …**: working.
- **Yellow**: something is left. The card says what. A ⚠ line names work the chat edited that is **not committed**, **not pushed** or **not shipped** (not in the latest build), with the repo. An italic **Left:** line repeats what the agent's last reply says is still to do. Every reply ends with a one-line *Summary* and a *Left* line, and *Left: nothing.* turns the dot green.
- **Green**: ready to close.

A row's second line shows its tags and folder, and on the right how much of the conversation the agent is holding (its context, in thousands of tokens, such as **142k**). A clock line shows the next follow-up, and a hammer line shows what the agent says it is doing on the board. A chat with a card on its project's board shows the card's ticket ID, its lane and its release, such as **FA-142 · In Progress · R3**. Each board has one current release, and every card that is not done is in it. On the Project page, **Release R3** moves the cards in Pending Release to Done as R3 and makes R4 the current release; cards still open move on to R4 with it. A done card keeps the release it went out in. The button marks the board only and ships nothing. To start a board at another number, set `release` on the project's note. The FieldAde and HomeADE boards use HomeADE's own version instead of a count: open cards show the next version, and a shipped card shows the version it went out in. A chat started on a Jira ticket shows the ticket's key, column and fix version.

When a chat's work has landed and is waiting for a release, a line above the message box says **Ready for release** and what it changes (Mac, Phone or both), with a **Release** button. The button ships that chat's work now, without waiting for **Release all** on the Today screen. Before it ships, it asks you to confirm and lists any other waiting changes that go out in the same build. While the release runs the line says **Releasing…**; once it is out, the line shows the release it went out in.

## Inside a chat

- **Allow / Deny** cards appear before a file edit or a command. The first screen to answer wins; the card disappears everywhere else.
- The header shows the mode (Ask / Auto), effort, model and the branch chip. Tap any to change it. A chat started as an agent also shows that agent's chip; it stays for the chat's life.
- **Swipe left or right** on the chat to turn the page to the next or previous chat.
- Replies are one bubble each, with headings, lists, tables and code blocks. Code blocks have **COPY** and **TERMINAL**, which opens a shell in the chat's folder with the code pasted and waits for Return.
- A picture the agent shows appears above its text; long-press to copy, share or save.
- **Videos.** When a reply links to a YouTube, Vimeo or Internet Archive video, or to a video file on the web (MP4, MOV, M3U8, WebM), a player card appears under the text. Tap it to play in the chat; the player's own button goes full screen. Long-press for **Open link**, **Copy link** or **Stop**. Up to three per reply. Netflix, Max, Disney+, Prime Video and other paid services can't play here; their copy protection allows only their own apps, so those stay ordinary links. HomeADE shows the same cards; there the video plays in a small player in the corner of the window, with **⤢** to make it bigger and **✕** to close it.
- **+** in the input row attaches photos, videos or files. Files upload first and the agent reads them from disk.
- The **mic** is dictation: words land in the box, nothing sends until you tap Send.
- **Send** plays a short swish as your message goes out (HomeADE too). You hear it at the same volume as speech, including in speak mode and when the ringer is muted. A voice call leaves it quiet.
- **Auto-speak** (the speaker in the chat's controls; tap the dot to open them) reads each new reply aloud as a one- to three-sentence summary, never code or file names. It is one switch for the whole device (also under Settings → Auto-speak), off until you turn it on; every chat's speaker flips the same switch, and a green speaker stays beside the dot when it is on. Entering a chat reads its title and then the last summary again, and pulling down to refresh rereads that line. It stops when you type, dictate, send or leave the chat, and stays quiet during a call. While it speaks, the speaker turns into a stop button; tap it to cut the speech off and leave Auto-speak on. For the best voice, download a Premium or Enhanced voice in Settings → Accessibility → Spoken Content → Voices.
- **📞** starts a voice call with Grok, which can ask the chat's agent questions on your behalf. It works on a locked phone and in CarPlay.
- Typing a draft on one device fills the box on the others.
- The screen stays on while the open chat is working, waiting on an Allow card, dictating, reading a reply aloud, or in a call. Auto-lock returns when the turn ends or you leave the chat.

## History and search

A chat opens from its cache at once, then re-reads the transcript on the machine, with an **Earlier…** row to page back. The title filter at the top of the list searches chats, shells and every other session on the machine, including closed ones. Chips under it filter by tag.

Swipe right on a row and tap **Tag** to file the chat under up to three Projects or Areas. Tap a name to tick or untick it, then tap **Done**. The first one you tick is the main one. **No tag** clears them all, and **New project** or **New area** makes one and ticks it. A tag the app guessed for you shows a question mark until you tap it. A chat shows under a tag chip if that tag is any one of its three.

## Closing and deleting

Swipe left on a row: **Close** takes it off the list (the transcript stays; a tagged chat logs a one-line summary under each of its Projects and Areas), **Delete** erases the transcript after a confirm. A branch chat warns first if commits or files would be left behind.

## Terminals

A terminal is a real shell on the machine, listed with the chats. It outlives the screen; eight at most; a machine can switch them off.

## Related

- [Agents and models](/embry-wiki/concepts/agents-and-models/)
- [Follow-ups](/embry-wiki/concepts/follow-ups/)
- [Agents in HomeADE](/embry-wiki/homeade/agents/)
