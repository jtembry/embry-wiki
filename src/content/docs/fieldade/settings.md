---
title: Settings
description: Google sign-in, machines, sources, inboxes, calendars, chats defaults, follow-ups, models for tasks, look, phone only.
---

## Google

One row at the top: who is signed in and what the sign-in covers, for example **Google: you@gmail.com · Calendar ✓ · Gmail ✓**. The button beside it says what a tap does next:

- **Sign in with Google**: nobody is signed in yet. One sign-in covers your Google calendar and Gmail.
- **Allow Gmail**: you signed in before Gmail joined. Google asks once more; the calendar stays signed in.
- **Sign in again**: Google ended the sign-in (you revoked it, or changed your password).
- **Signed in**: nothing to do.

Under it, each machine that reads that Gmail says whether it has the sign-in too. The phone hands it over by itself, over the same sealed connection it uses for everything else, so the Mac stops needing a Gmail app password. Archive and delete from the phone then work with no app password either; **Settings → Phone alone** keeps **Use an app password instead** for anyone who wants one. iCloud still uses app-specific passwords: Apple has no sign-in button for apps.

## Machines

Every paired machine, with its live route ("Relay · end-to-end" or "Direct · address") and the HomeADE version it runs. Open one for its connection section (prefer Direct or Relay, fall back to the other), its vault pointer, and **Relay setup guide**, the steps for a new Mac, Linux box or Windows PC. Pair a new machine with **Scan a pairing code** or by pasting the link.

## Choose sources

- **Vault**: which machine's notes feed Today, or **This phone**. Each machine row opens a page to choose the folder on that machine, make it the home vault, and show or hide it on Today.
- **Email** and **Texts**: which machine's feeds you see, or off.
- **Calendars**: Google (sign in on the phone), iCloud (Apple Account and an app-specific password), or the calendars on the device, with a switch per calendar. Birthdays and subscribed feeds are left out.
- **Inboxes**: the mail accounts on the Email machine. Add with address and app password; remove with a swipe. A Gmail inbox stops needing its app password once you sign in under **Google**.

## Chats

- **Default auto mode**: new chats start in Auto instead of Ask.
- **Summary only**: each reply shows only its *Summary* and *Left* lines; tap **Show more** for the rest. A reply without those lines shows in full. It changes what you see, not what the agent writes. Set on each device.
- **Kept loaded** (HomeADE only): how many chats stay mounted behind the open one.

## Sage

Sage has its own group in Settings, between Chats and Voice and keys. It shows only when a paired machine runs Sage.

- **Chat model**: the Claude model that answers in the Sage tab. Automatic is Haiku. A new pick applies from the next message.
- **Call model**: the Grok Voice model used when you tap **Call** in the Sage chat. Automatic is the latest Grok Voice.
- **Call voice**: the voice Sage uses on a call: Eve, Ara, Rex, Sal or Leo. Automatic is Eve.
- **Speaks and voice**: Sage's own read-aloud switch, Apple or ElevenLabs voice, speed, tone and quality. These are separate from Auto-speak for chats.

The three models are saved on the machine that runs Sage, so the phone and HomeADE show the same choices. The speaking settings are kept separately on each device. Sage no longer appears in the **Models** list.

## Follow-ups

**Also add to Apple Reminders** mirrors every pending check into a FieldADE list. See [Follow-ups](/embry-wiki/concepts/follow-ups/).

## Models

Which model does each small job (naming chats, planning triage, drafting replies) on each machine, or Automatic. Phone-only chats pick their naming model here too.

**All models · compare** lists every model on that machine by provider, with published price, context size, speed and benchmark scores (each score links its source). Tick two or three and tap Compare to see them side by side; the best value in each row is marked.

**Your runs** under each machine lists every model you used there in the last 30 days: replies, the share that finished the job (the green dot), median reply time, tokens per reply and errors.

**Roles · night swarm** at the bottom of a machine's model list shows which model the overnight router would give each role right now (planner, coder, reviewer, writer, tester, finder) and why, then the record so far: tasks, merged, reverted, win rate, median time, and tokens and an estimated cost per merged task. Until the swarm has run, the picks come from the starting table.

## Kaizen

Shown only on the Mac that builds FieldADE. With **Kaizen** on, the Mac looks for small fixes all day. It builds and reviews each one on its own branch and lists it on Ready for Release, at the bottom of Today. Nothing ships until you release it.

**Builds at once** (1 to 6) sets how many fixes it works on together. A build waiting for you to release or discard it holds one of those places. When every place is held, Kaizen waits for you.

At the bottom of Today, under Ready for Release, the **Kaizen** block shows what it is doing:

- how many runners are working, out of how many you allow;
- each ticket it is working on, with its step (coding, reviewing, fixing, running checks, merging), the model, how long it has run and which project it is in;
- when it is reading the boards and Ingest for new tickets;
- when it found nothing, the time it will look again;
- today's tally: tried, built, not kept, released, discarded;
- when the last run ended and why.

While Kaizen works, the block updates every 30 seconds. Its worker chats stay out of your chat list.

## Look

**Professional** or **DOS**. Also the link browser (Edge or Safari) and a few per-device toggles.

## Shortcuts and the macro pad

**Settings → Shortcuts** sets up a three-button macro pad, or any keyboard, plugged into the phone.

- **Pad keys:** the key each button sends. The defaults are **Left = F22**, **Center = Control twice** and **Right = F24**. To change one, tap it, then press that button on the pad. F22, F23 and F24 always work as Left, Center and Right too.
- **What each press does:** every press made from the three buttons, each with its own action: Left, Center and Right, each of them twice, Center + Left, Center + Right, Left + Right, and all three. The defaults are Center = mic on or off, Center twice = Send, Center + Left = scroll up, Center + Right = scroll down, Left + Right = Refresh and all three = New chat. All three twice closes the chat.
- **Control twice** is also the iPhone's dictation key, so a center button that sends it still starts dictation in other apps. In FieldADE, one Control-Control click counts as one press of the center button.
- A scroll moves one step per press and keeps going while a button is held. **Scroll speed** sets how fast.
- **Other keyboard shortcuts** gives actions keys of their own on a regular keyboard: up to three keys pressed together, or Control twice.

## Phone only

**Settings → Phone alone → Phone only** makes the app act as if no machine were paired: Today reads the phone's folder, chats run on the phone with your Anthropic API key, and the share sheet writes to the phone. The paired machines stay saved. Pairing a machine turns it off.

## Security notes

- Every connection to a machine needs that machine's token, and a relay connection is sealed end to end.
- A pairing link asks before it applies and says when it replaces a saved key.
- A machine with **signed approvals** on needs Face ID, Touch ID or a passcode for Auto, for opening a terminal, and signs each Allow silently.
- The phone's own secrets (tokens, keys) live in the Keychain and sync between your devices through iCloud Keychain; nothing is in the notes folder.
