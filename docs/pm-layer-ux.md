# Project-management views

## Summary

The board is the main view of the dashboard's project-management layer. It shows one swim lane per project. Each lane holds cards for the epics, stories or tasks in that project, sorted by state. A card names its owner and shows a badge when the item stalls or waits on a question. Opening a card shows the item with its timeline, its references and its transitions. Two more views sit beside the board. The question inbox holds the reader's threads. The decision queue holds the entries that wait on the Driver. Each control's intent is listed in the appendix.

## Phone first

The Driver runs the project from a phone. Every view and every Driver action is designed at phone width first, then widened for a desktop. The two reference screens are 390 x 844 and 360 x 800 CSS pixels. Each phone mockup draws every screen at both sizes, at full height. A keyboard takes 336 px at 390 x 844 and 300 px at 360 x 800.

A reviewer checks these rules on a screenshot at both sizes:

- P1. The page never scrolls sideways. No element is wider than the screen.
- P2. Every tap target draws a cell of 44 x 44 px or more, with its label inside. Back, each tab bar cell, each list row and each form's x are such cells. A chip that opens details and also removes draws its remove cell (x) apart from its label cell.
- P3. With the keyboard open, the focused field and the primary action both sit in view above the keyboard, without scrolling. This holds for New project, Add work, Add to project, Add reference, the note composer, Ask, the Blocked and Drop reasons, Answer, Reply, and the Driver's Decide and Reply. Withdraw stays beside Reply while the sender writes.
- P4. Every Driver action on a desktop also works on a phone. Transfer on the owner or foreman row transfers a task, a story or an epic. Open again reopens a Blocked item. After taking the seat, the holder sees Finish deciding on a bound decision.
- P5. The author of every dashboard pull request for this layer must attach screenshots at 360 x 800 and 390 x 844 for the screens and states the change affects.

Each screen adds its own checks:

| Screen                             | Phone checks at 360 and 390 wide                                                                                                                                                                                                                                              |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Board                              | The level control, both filters, New project and the lane menu are 44 px cells. Each lane counter is its own 44 px cell, also on a collapsed lane. A long press on a card opens the card menu with Remove from this project.                                                  |
| Drill-down at task, story and epic | Transitions, Ask, the tabs, Transfer, + Add and the child rows are 44 px cells. Each project chip and +1 is a separate cell. The task composer and its kind picker sit above the tab bar.                                                                                     |
| Project membership and edit forms  | Each form passes P3. Add, Remove, Open item and each chip's x are 44 px cells.                                                                                                                                                                                                |
| Inbox list                         | The three list tabs and each 80 px thread row are cells.                                                                                                                                                                                                                      |
| Inbox thread                       | Answer, Reply, Withdraw and Open item are 44 px cells and pass P3.                                                                                                                                                                                                            |
| Decision queue and Decide          | The Driver chip, Decide, Reply, Assign, Finish deciding, History and each linked reference row are 44 px cells. The chip opens the seat sheet, also on an empty queue. Its candidate rows and Transfer seat are 44 px cells for the holder and for an Owner without the seat. |
| Empty, loading, error and stalled  | Try again, Report an issue, New project, the filters, Ask the owner and Add a supervisor note are 44 px cells. The empty timeline shows the kind picker and Add. Each placeholder keeps the bounds of the element it stands for.                                              |

## Scope

This doc owns layout, navigation, breadcrumbs, URLs and the mapping of each control to an intent. [Product behaviour](pm-layer-product.md) owns every rule and every term. The views link these sections of it:

1. [States and transitions](pm-layer-product.md#states-and-transitions) and [rollup](pm-layer-product.md#rollup).
2. [Stall rule](pm-layer-product.md#stall-rule).
3. [Projects](pm-layer-product.md#projects): membership, inherited membership and the values that follow a shared item.
4. [The Driver seat](pm-layer-product.md#the-driver-seat), the [decision queue](pm-layer-product.md#decision-queue) and [role grants](pm-layer-product.md#role-grants).
5. [Questions](pm-layer-product.md#questions): who answers, who replies, and the inbox lists.
6. [Notes](pm-layer-product.md#notes) and [references](pm-layer-product.md#references).
7. [Operations by intent](pm-layer-product.md#operations-by-intent).

Sign-in, the error pattern and live reads follow [Dashboard requirements](dashboard.md). Live updates arrive on the dashboard event stream ([RFC: Events](RFC-TUM-Events.md)).

## Layout

A screen under 640 px gets the phone layout, as in [Repository picker](repository-picker.md). Board, Inbox and Decisions sit in a bottom tab bar on a phone and in the top bar on a wide screen. Inbox counts the To me list. Decisions counts the open queue entries. A chip in the header names the seat holder.

## Board

![Board, wide screen](product/pm-board-desktop.svg)

![Board, phone](product/pm-board-phone.svg)

A level control picks the card kind: epics, stories or tasks. Stalled only and Open questions filter every lane. A lane shows the project's name, dates, rollup and counters, and each counter sets the same filter. Each card shows kind, stall badge, title, parent, the other projects that hold it, the reference rollup, owner, open questions and rollup. On a phone the lanes stack, each lane header sticks while its cards scroll, and Blocked and Done fold into one row. New project sits in the header at both widths.

## Project membership

![Add work and references, wide screen](product/pm-edit-desktop.svg)

![New project, Add work and references, phone](product/pm-edit-phone.svg)

![Picking a destination project, wide screen](product/pm-membership-desktop.svg)

![Add to project and the inherited membership refusal, phone](product/pm-membership-phone.svg)

The lane menu holds Add work and Archive. Add work searches items for that lane. Add to project on the drill-down fixes the item and asks for the destination among the open projects. A project that already holds the item reads In and names the ancestor. A chip names the ancestor that brings the item in. Its x, and Remove from this project on a card menu, can hit the W3 refusal. That refusal names the ancestor and links to it, and the chip stays.

## Drill-down

![Task, wide screen](product/pm-drill-desktop.svg)

![Task, phone](product/pm-drill-phone.svg)

![Story on a desktop](product/pm-drill-story-desktop.svg)

![Story, phone](product/pm-drill-story-phone.svg)

![Epic at full width](product/pm-drill-epic-desktop.svg)

![Epic, phone](product/pm-drill-epic-phone.svg)

![Forms with the keyboard open, phone](product/pm-drill-forms-phone.svg)

![Driver routes, phone](product/pm-driver-phone.svg)

Every level uses one layout. The header shows kind, state, stall badge, title, reference rollup, owner or foreman, project chips and the kind's statement. Transition buttons sit under it. A story lists its tasks and an epic its stories, and a row opens that child. On a phone, story and epic open on that list, and a task opens on its timeline.

From a lane, the first breadcrumb is that project, kept in `?project=`, and it lists the others. Opened from Inbox or a link, the trail starts at the top ancestor. Back on a phone climbs one level, then returns to the lane or to Inbox.

The timeline lists notes and transitions, newest first, with kind chips. Each composer opens on the author's default kind and shows it beside Add (N3). Under References, each link sits below its type, with its live state and Remove. Add reference asks for the type, then the target.

## Question inbox

![Question inbox, wide screen](product/pm-inbox-desktop.svg)

![Inbox list, phone](product/pm-inbox-list-phone.svg)

![Answering, phone](product/pm-inbox-phone.svg)

![Sender and outside reader, phone](product/pm-inbox-waiting-phone.svg)

To me, From me and Answered hold the threads as Q9 assigns them. A dot marks an unread thread, and New reply marks an answered thread with an unread reply. Driver seat marks a question to the seat. A thread shows the question, the answer, then replies, oldest first. On a phone the list and each thread are full screens. The composer follows Q6 and G2:

| Reader                                 | Composer                       |
| -------------------------------------- | ------------------------------ |
| Target of an open question             | Answer, Reply                  |
| Seat holder, open question to the seat | Decide, Reply, as in the queue |
| Sender of an open question             | Waiting line, Reply, Withdraw  |
| Sender or target, after the answer     | Reply                          |
| Anyone else                            | Read-only line, no composer    |

## Decision queue

![Decision queue, wide screen](product/pm-decisions-desktop.svg)

![Queue, Decide and Reply, phone](product/pm-decisions-phone.svg)

The queue lists its entries in the order of D7, with the oldest open entry expanded. A question entry shows the asker, the item and the linked references with live state, at both widths. Assign entries carry Assign. Decide reads Deciding while it runs. A bound decision keeps its place and its Deciding mark on every later read, with its bound text and Finish deciding (D10, D11). The entry leaves when the read shows both halves. History, last 7 days lists the recent decisions.

Seat controls follow D3 and G2:

| Reader                         | Driver chip | Transfer seat | Decide, Reply as the Driver, Assign |
| ------------------------------ | ----------- | ------------- | ----------------------------------- |
| Seat holder                    | Driver: you | Shown         | Shown                               |
| Owner without the seat         | Holder      | Shown         | Read-only                           |
| Any other member or chat agent | Holder      | Hidden        | Read-only                           |

Until the seat read returns, the chip and Transfer seat show as skeletons.

## States

![Board states, wide screen](product/pm-states-desktop.svg)

![Board states, phone](product/pm-states-phone.svg)

![Other views, wide screen](product/pm-view-states-desktop.svg)

![Other views, phone](product/pm-view-states-phone.svg)

Every view follows [the dashboard error pattern](dashboard.md#errors-and-signed-out-state).

| View         | Empty                                 | Works while loading                      | Try again reads                  |
| ------------ | ------------------------------------- | ---------------------------------------- | -------------------------------- |
| Board        | What a project is, and New project    | Level control, both filters, New project | The board, same level and filter |
| Drill-down   | No notes yet; the composer works      | Breadcrumb, Back, tab bar                | The same item                    |
| Inbox list   | No open questions for you             | The list control, tab bar                | The same list                    |
| Inbox thread | Not reachable                         | Back, tab bar                            | The same thread                  |
| Decisions    | No decisions waiting, and the history | Tab bar                                  | The queue                        |

Stalled only keeps the level and the lanes, oldest stall first. Every card names its last movement and carries Ask the owner and Add a supervisor note, which open the composers with the item and the target or kind set.

## URL

The board sits at `/t/<tenantId>/board`, with `?level=` and `?filter=`. An item sits at `/t/<tenantId>/items/<itemId>`, with `?project=` when opened from a lane. The inbox list sits at `/t/<tenantId>/inbox?box=to-me`, `from-me` or `answered`, and a thread at `/t/<tenantId>/inbox/<questionId>`. The queue sits at `/t/<tenantId>/decisions`.

## FAQ

**Why are states the columns and projects the rows?** A row per project keeps each working set together. State columns put stalled and blocked work side by side across projects.

**Why does Stalled only keep the lanes?** The reader keeps the project context and the level while acting on a stall.

## Appendix of controls and operations

Each intent is a row of the product doc's Operations by intent. Controls grouped in one row use the same intent, each with its own inputs and its own call.

| Controls                                                                          | Intent                                                                |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Lanes, lane rollups, lane counters                                                | List projects with rollups and counters                               |
| Cards at a level, Stalled only, Open questions, Add work search, child rows, tree | List items, by kind, text, parent, state, badge, project              |
| Drill-down header, reference rollup, References column, Open item                 | Get an item with rollup and live references                           |
| Membership chips, Projects crumb                                                  | List the projects that hold an item                                   |
| Add to project picker                                                             | List projects with rollups and counters                               |
| Add work, Add to project                                                          | Add items to a project                                                |
| Remove from this project, chip x                                                  | Remove an item from a project                                         |
| New project                                                                       | Create a project                                                      |
| Archive                                                                           | Archive a project                                                     |
| Timeline, kind chips                                                              | List an item's timeline, by kind                                      |
| Done, met; Blocked; Drop; Open again                                              | Transition an item                                                    |
| Add a note, Add a supervisor note                                                 | Append a note                                                         |
| Reference target search                                                           | Search reference targets                                              |
| Add reference                                                                     | Add a reference                                                       |
| Remove on a reference                                                             | Remove a reference                                                    |
| Ask a question, Ask the owner                                                     | Ask a question                                                        |
| Inbox lists, Inbox tab count, Questions tab                                       | List threads, by inbox list, subject or target                        |
| Opening a thread                                                                  | Get a thread; for its sender or target, then Mark a thread read       |
| Answer                                                                            | Answer a question                                                     |
| Reply                                                                             | Reply in a thread                                                     |
| Withdraw                                                                          | Withdraw a question                                                   |
| Queue, History last 7 days, Decisions tab count                                   | Get the decision queue                                                |
| Decide, Finish deciding                                                           | Decide                                                                |
| Assign, Transfer                                                                  | Assign or transfer an owner or foreman                                |
| Driver chip                                                                       | Get the Driver seat                                                   |
| Transfer seat candidate list                                                      | List Driver seat candidates                                           |
| Transfer seat                                                                     | Transfer the Driver seat                                              |
| Try again                                                                         | The read that failed, per the States table                            |
| Report an issue                                                                   | [The dashboard report link](dashboard.md#errors-and-signed-out-state) |

## Appendix of terms

| Term        | Meaning                                                 |
| ----------- | ------------------------------------------------------- |
| Swim lane   | One row of the board, holding one project's cards       |
| Driver chip | The header control that names the seat holder           |
| Composer    | The text field and buttons under a thread or a timeline |
