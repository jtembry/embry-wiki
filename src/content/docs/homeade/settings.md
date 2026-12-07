---
title: HomeADE settings
description: Vault, Google sign-in, inboxes, agents on this machine, machines, models for tasks, sidebar.
---

## Vault

The notes folder on this machine, with **Change folder…** (a picker that starts one level above the current vault and lists recent vaults and drives). Changing it restarts the service. A machine can lock this so the folder is set only in its configuration.

## Google

One line says what this machine reads with Google: **Google: you@gmail.com · Calendar ✓ · Gmail ✓**. Under it is one button, named for the next step:

- **Sign in with Google** opens Google's page in this computer's browser. Pick the account, tick Calendar and Gmail, and the browser says **Signed in to HomeADE**. Close that tab; the line updates by itself. If no Gmail inbox was set up yet, HomeADE adds one for that address, with no app password.
- **Sign in again** shows when Google ended the sign-in (**Google sign-in expired. Sign in again**) or when Calendar or Gmail was left unticked.
- **Sign out** forgets the sign-in on this machine and tells Google to end it.

The same line and button sit at the top of **Connectors**, under **Google**. Each computer signs in for itself: the button only opens a browser on the machine that runs HomeADE. A machine that already reads the same Gmail as your phone can also get the phone's sign-in (FieldADE → Settings → Google).

If the button says Sign in with Google is not set up yet, this copy of HomeADE has no Google sign-in client. Update HomeADE when a new version is out.

## Inboxes

The mail accounts this machine reads, with **Remove**, and an add form with the server's presets and the help line for each provider's app password. The password goes straight into the machine's secret store.

## Agents on this machine

Which of Claude, Codex and Grok are installed, with their models, or the install line for one that is missing. On Windows, **Run the assistants inside WSL** when WSL exists.

## Machines

Other HomeADE machines paired as **peers**: show one in this window, remove it, or add one by pasting its pairing link or an address on the LAN or Tailscale with its token. One machine shows at a time; the sidebar's **on \<name\>** menu switches.

## Models for tasks

Which model does each small job on this machine: naming chats first. Automatic uses a small model matched to the chat's agent.

## Models on this machine

Every model on this machine in one table: published price, context size, speed and benchmark scores (each score links its source), plus your own runs. Tick two or three and press Compare to see them side by side; the best value in each row is marked.

## Your runs

Every model you used on this machine in the last 30 days: replies, the share that finished the job (the green dot), median reply time, tokens per reply and errors.

## Roles

Below the compare table, **Roles** shows which model the overnight router would give each role right now (planner, coder, reviewer, writer, tester, finder) and why, then the record so far: tasks, merged, reverted, win rate, median time, and tokens and an estimated cost per merged task. Until the swarm has run, the picks come from the starting table.

## Auto-kaizen

Shown only on the Mac that builds FieldADE. **Auto-kaizen** on: the night swarm works all day, not only at night. It finds one small fix, builds and reviews it on its own branch, and lists it on Ready for Release. It then waits until you release or discard that build before it starts the next. There is no daily limit. Nothing ships until you release it.

**Night-swarm mode** works from midnight to 6:00 only: several fixes at once, up to 12 a night, without waiting for you. It stops after it has used a quarter of the week's Claude allowance, or when the 5-hour window runs out. Turn Auto-kaizen off and the night run keeps the same rules.

## Sidebar

Order and hide the sidebar rows. Per browser; the Mac classic window and the phone keep their own order.

## Dictation

Pick what the microphone button and Talk use: **Whisper (HomeADE)**, the default, or **System dictation** (macOS Dictation on a Mac, Windows voice typing on Windows). With Whisper, hold Talk to talk and let go to stop. With system dictation, tap Talk to start and tap it again to stop. Per window, like the shortcuts. See [The window](/embry-wiki/homeade/the-window/#whisper-or-system-dictation).

## First run

Today shows a banner pointing here when the machine has no vault or no inbox yet.

## Related

- [Set up HomeADE](/embry-wiki/homeade/setup/)
- [FieldADE settings](/embry-wiki/fieldade/settings/)
