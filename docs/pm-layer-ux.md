# Project-management views

## Summary

The board is the main view of the dashboard's project-management layer. It shows one swim lane per project. Each lane holds cards for the epics, stories or tasks in that project, sorted by state. A card names its owner and shows a badge when the item stalls or waits on a question. Opening a card shows the item with its notes, its references and its transitions. Two more views sit beside the board. The question inbox holds the threads that wait on the reader. The decision queue holds the questions that wait on the Driver. Each control's operation is listed in the appendix.

## Scope

This doc owns layout and interaction. The [product doc](pm-layer-product.md) owns behaviour and vocabulary. Each rule below lives there:

1. Spine kinds, their states and the transitions each kind takes.
2. When an item counts as stalled.
3. Who can answer a question, and who can reply.
4. Decide as one operation, its role gate and its retry.
5. Driver grants and seat transfer.
6. Note kinds, reference types and the reference rollup.
7. Which values a shared item carries into every project.
8. The operation names behind each intent.

Sign-in, URLs, the error pattern and live reads follow [Dashboard requirements](dashboard.md). Live updates arrive on the dashboard event stream ([RFC: Events](RFC-TUM-Events.md)).

## Layout

A screen under 640 px gets the phone layout, as in [Repository picker](repository-picker.md). Board, Inbox and Decisions sit in a bottom tab bar on a phone and in the top bar on a wide screen. Each tab shows its open count. The header chip names the Driver.

## Board

![Board, wide screen](product/pm-board-desktop.svg)

![Board, phone](product/pm-board-phone.svg)

The level control picks the card kind: epics, stories or tasks. Stalled only and Open questions filter every lane. A lane shows the project's name, dates, rollup bar and counts, and each count sets the same filter. Each card shows kind, title, parent, owner, rollup, stall badge and open questions. A shared item shows the same values in each lane and names the other project. On a phone the lanes stack, each lane header sticks while its cards scroll, and Done folds into one row. New project sits in the header at both widths.

## Project membership

![Add work and references, wide screen](product/pm-edit-desktop.svg)

![Add work and references, phone](product/pm-edit-phone.svg)

The lane menu holds Add work and Archive. Add work opens a picker that searches epics, stories and tasks. Each result names the projects that already hold it. A card menu, or a long press on a phone, holds Remove from this project. The drill-down shows the same membership as chips: x removes the item and Add to project opens the picker.

## Drill-down

![Task, wide screen](product/pm-drill-desktop.svg)

![Task, phone](product/pm-drill-phone.svg)

![Story on a desktop](product/pm-drill-story-desktop.svg)

![Story, phone](product/pm-drill-story-phone.svg)

![Epic at full width](product/pm-drill-epic-desktop.svg)

![Epic, phone](product/pm-drill-epic-phone.svg)

Every level uses one layout. The header shows kind, state, stall badge, owner or foreman, project chips and the level's own text: the definition of done, the outcome the story closes on, or the epic's end condition. Transition buttons sit under it. A story lists its tasks, and an epic lists its stories, each row with owner, state and stall badge. A row opens that child. On a phone, story and epic open on that list, and a task opens on Notes.

The first breadcrumb is the lane the reader came from, kept in `?project=`. From Inbox or a link without `?project=`, it reads Projects and lists each project that holds the item. Back on a phone returns to the lane, or to the board.

The timeline lists notes and transitions, newest first, each with its kind. The note composer shows its kind picker beside Add at both widths. References group by type, each with its target's live state and Remove. Add reference asks for the type, then the target. The reference rollup shows as one line at the top of the References column.

## Question inbox

![Question inbox, wide screen](product/pm-inbox-desktop.svg)

![Inbox list, phone](product/pm-inbox-list-phone.svg)

![Answering, phone](product/pm-inbox-phone.svg)

![Waiting as the sender, phone](product/pm-inbox-waiting-phone.svg)

To me, From me and Answered split the list, newest first, with a dot on unread threads. A thread shows the question, the answer, then replies, oldest first. The target of an unanswered question sees the Answer composer, with focus. Everyone else sees Reply, or a waiting line naming the target. A fresh reply on an answered thread returns it to To me with New reply, and a rule marks the first unread message. On a phone the list and each thread are full screens.

## Decision queue

![Decision queue, wide screen](product/pm-decisions-desktop.svg)

![Deciding, phone](product/pm-decisions-phone.svg)

The queue lists the questions sent to the Driver seat, oldest first, with the oldest expanded. It shows the asker, the item and the linked references with their live state, at both widths. Decide sends one call and reads Deciding while it runs. On success the next decision opens. On a Problem the text stays, the Problem shows above Decide, and Decide sends it again. Reply keeps the question in the queue. The history sits in a fold under the queue. A reader without the grant sees the queue read-only, with the Driver's name.

## States

![Board states, wide screen](product/pm-states-desktop.svg)

![Board states, phone](product/pm-states-phone.svg)

![Other views, wide screen](product/pm-view-states-desktop.svg)

![Other views, phone](product/pm-view-states-phone.svg)

Every view follows the error pattern in [Dashboard requirements](dashboard.md), Errors and signed-out state.

| View       | Empty                                 | Loading: what works                 | Try again reads                  |
| ---------- | ------------------------------------- | ----------------------------------- | -------------------------------- |
| Board      | What a project is, and New project    | Level control, filters, New project | The board, same level and filter |
| Drill-down | No notes yet, the composer works      | Breadcrumb, Back, tab bar           | The item                         |
| Inbox      | No open questions for you             | The box control, tab bar            | The list for that box            |
| Decisions  | No decisions waiting, and the history | Transfer seat, tab bar              | The queue                        |

Stalled only keeps the level and the lanes, and sorts the oldest stall first. Each card names when it last moved. Each card carries Ask its owner and Add a supervisor note, which open the composers with the item and the target or kind filled in.

## URL

The board sits at `/t/<tenantId>/board`, with `?level=` and `?filter=`. An item sits at `/t/<tenantId>/items/<itemId>`, with `?project=` when opened from a lane. The inbox list sits at `/t/<tenantId>/inbox?box=to-me`, `from-me` or `answered`, and a thread at `/t/<tenantId>/inbox/<questionId>`. The queue sits at `/t/<tenantId>/decisions`.

## FAQ

**Why are states the columns and projects the rows?** A row per project keeps each working set together. State columns put stalled and blocked work side by side across projects.

**Why does Stalled only keep the lanes?** The reader keeps the project context and the level while acting on a stall.

## Appendix of controls and operations

Each intent is one API operation and one MCP tool, named in the product doc.

| View       | Control                                    | Operation (intent)                         |
| ---------- | ------------------------------------------ | ------------------------------------------ |
| Board      | Open the board, level control              | List projects with cards at a level        |
| Board      | Lane counts, Stalled only, Open questions  | The same list, with a filter               |
| Board      | New project                                | Create a project                           |
| Board      | Archive                                    | Archive a project                          |
| Board      | Add work, Add to project                   | Search items; add an item to a project     |
| Board      | Remove from this project, chip x           | Remove an item from a project              |
| Board      | Ask its owner                              | Ask a question, with item and owner set    |
| Board      | Add a supervisor note                      | Append a note, with item and kind set      |
| Drill-down | Open an item, breadcrumb, tree, child rows | Get an item with its children              |
| Drill-down | Projects crumb                             | List projects that hold an item            |
| Drill-down | Mark done, Mark blocked                    | Transition an item                         |
| Drill-down | Timeline and kind chips                    | List notes and transitions of an item      |
| Drill-down | Add a note                                 | Append a note                              |
| Drill-down | References column                          | List references with target state          |
| Drill-down | Add reference, target search               | Search targets; add a reference            |
| Drill-down | Remove                                     | Remove a reference                         |
| Drill-down | Questions tab, Ask a question              | List questions on an item; ask a question  |
| Inbox      | To me, From me, Answered                   | List questions for a box                   |
| Inbox      | Open a thread                              | Get a thread                               |
| Inbox      | Answer                                     | Answer a question                          |
| Inbox      | Reply                                      | Reply in a thread                          |
| Inbox      | Opening an unread thread                   | Mark a thread read                         |
| Decisions  | Open the queue                             | List questions for the Driver seat         |
| Decisions  | Decide                                     | Decide                                     |
| Decisions  | Reply                                      | Reply in a thread                          |
| Decisions  | History fold                               | List decisions                             |
| Decisions  | Transfer seat                              | List seat candidates; transfer the seat    |
| Every view | Try again                                  | The read that failed, per the States table |
| Every view | Report an issue                            | The dashboard's report link                |
| Every view | Tab counts, live badges                    | The dashboard event stream                 |

## Appendix of terms

| Term        | Meaning                                                                                      |
| ----------- | -------------------------------------------------------------------------------------------- |
| Swim lane   | One row of the board, holding one project's cards                                            |
| Rollup bar  | The derived progress of an item or a project                                                 |
| Stall badge | The mark a card gets when the stall rule fires                                               |
| Driver seat | The seat that owns the portfolio and the decision queue ([product doc](pm-layer-product.md)) |
