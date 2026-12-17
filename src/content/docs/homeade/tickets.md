---
title: Tickets
description: Start a chat from a Jira ticket in the folder you choose. The ticket, the branch and the notes stay attached to that chat.
---

When a machine is connected to a ticket queue, a **Tickets** section lists that machine's queue, grouped by status, with a refresh button.

## Switching machines

With more than one machine paired, a row of machine names sits at the top of Tickets. Each name says **Jira** or **no Jira**. Tap a name to see that machine's queue; a ticket you start opens its chat on that machine. The phone and HomeADE remember your pick. Until you pick one, Tickets opens on a machine that has Jira.

## Connecting a queue

The machine's configuration names a Jira address and token, a command that prints the queue, or a Jira connector the agent already has. HomeADE itself knows nothing about your workflow or repositories.

## Starting work

Tap a ticket (or **Start a chat**). A folder picker opens on that machine; pick the repository or folder where the work happens. A chat opens there and is sent the ticket's key, summary, type, status and link, in the shape the machine's own start template defines. From then on the machine's own skills take over ("make", "make-bug", whatever that team uses), and the chat can ask you before it creates a branch.

**Open in Jira** opens the ticket's page.

## Back to a ticket's chat

A ticket you have already started shows its chat under the ticket's name. Tap the ticket to open that chat instead of starting a new one. To start another chat on the same ticket, press and hold the ticket on the phone and choose **New chat**, or click **New chat** in HomeADE.

## Epics become Projects

Each ticket row shows its Jira Epic, when it has one, beside its status. Start a chat on a ticket and its Epic is added to your vault's Projects (made the first time, reused after), and the chat is labelled with that Project. A Project you already made with the same name is used as it is. Rename the Project later and new chats on that Epic still find it. A ticket with no Epic starts its chat with no label, as before.

## The ticket on the Agents screen

A chat started from a ticket shows the ticket's key and the column it is in on the Jira board (In Progress, Code Review, and so on) under its name in the chat list. The column is checked again every few minutes while the list is open.

## Filters

Four filters sit above the queue: **Project**, **Swim lanes**, **Developer** and **Fix version**. All are kept per machine.

**Developer** shows your own tickets (Me), everyone's (Everyone), or one person's. The list of names fills in once Everyone has loaded.

**Fix version** lists only versions whose names start with a year, such as 2026.1, newest first. Type any version to add it. Pick several to see tickets in any of them; with none picked, every version shows.

## Choosing boards

Open the **Project** filter and choose **Choose boards…**. Turn on the boards you want to see; tickets from every other board leave the list. The list offers the boards your tickets are on, and you can add any other board by its key (for example, VR). With none turned on, every board shows. The filter then reads **Boards: VR** (or how many you chose).

## Swim lanes

Tap **Swim lanes** and turn on the board columns you want to see: Ready for Grooming, Ready for Dev, In Progress, Ready for Testing, Testing, PO Sign Off, Merge to Stable, ART and Pending Release. You can type a column name the list lacks. With none on, the queue shows Ready for Grooming, Ready for Dev and In Progress. Each lane is a board column, and FieldADE asks Jira for the statuses that column holds; for example, PO Sign Off shows tickets in BU Approval. The list is grouped by lane, not by status.

## Kaizen for Jira

On a machine with Jira, the Kaizen screen has a **Jira · machine name** block. Turn on **Work Jira tickets** and Kaizen picks your Ready for Dev tickets, highest priority first, and works each one in its own chat, one step at a time. It stops at a pull request. A person reviews and merges it.

Which command runs at each step is up to you. Write it in `kaizen-jira.md`, in the machine's data folder, one line per event:

```
- picked: /your-build-command {key}
- picked-bug: /your-bug-command {key}
- done-no-pr: /your-check-command {key}
- pr-opened: /your-review-command {pr}
- pr-changes: /your-build-command {key} address the review on {pr}
- pr-merged: none
```

`none` means the step needs nothing from Kaizen. If an event has no line, Kaizen stops on that ticket and marks it **Needs you**. After each step Kaizen checks that the command really ran; if it did not, the ticket also says **Needs you**, with what it expected. Tap **Resume** once you have looked, or **Drop** to leave the ticket alone.

**Tickets at once** sets how many it builds together. It starts at most six tickets a day, waits while two pull requests are waiting on review, and pauses after three tickets in a row need you.

## Related

- [Agents in HomeADE](/embry-wiki/homeade/agents/)
- [Agents working in parallel](/embry-wiki/concepts/working-in-parallel/)
