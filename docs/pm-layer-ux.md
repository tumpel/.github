# Project-management views

## Summary

The board is the main view of the dashboard's project-management layer. It shows one swim lane per project. Each lane holds cards for the epics, stories or tasks in that project, sorted by state. A card names its owner and shows a badge when the item stalls or waits on a question. Tapping a card opens the item. That view shows its notes, its references with their live state, and its transitions. Two more views sit beside the board. The question inbox holds the threads that wait on the reader. The decision queue holds the questions that wait on the Driver. Every control in these views calls an API operation that an MCP client can call too.

## Scope

This doc owns layout and interaction. [pm-layer-product.md](pm-layer-product.md) owns behaviour and vocabulary. That covers the spine, the states and the stall rule. It also covers the note kinds, the reference types and the operation names. Each Actions table names its operation by intent, and the product doc gives the name. Sign-in, errors, URLs and live reads follow [Dashboard requirements](dashboard.md). Live updates arrive on the dashboard event stream ([RFC: Events](RFC-TUM-Events.md)).

The design takes these points as given:

1. A task has one owner and one definition of done. Each story has a foreman. A project is a time-scoped working set that owns nothing, and its rollup is derived. An epic can sit in more than one project.
2. Questions, answers and replies live in Recall. Tumpel shows them.
3. Notes append only, and every note carries a kind. Transitions are separate from notes.
4. A reference has a type and shows the state of its target.
5. The Driver seat moves between people and chat agents. Driver actions need a role grant.

## Layout

A screen under 640 px gets the phone layout, as in [Repository picker](repository-picker.md). The phone puts Board, Inbox and Decisions in a bottom tab bar. A wide screen puts them in the top bar. Each tab shows its open count. The header chip names the Driver.

## Board

![Board, wide screen](product/pm-board-desktop.svg)

![Board, phone](product/pm-board-phone.svg)

A lane shows the project's name, its dates, a rollup bar and counts of stalled items and open questions. A count works as a filter. The level control picks the card kind: epics, stories or tasks. Each card shows its kind, title, parent, owner and its own rollup. An epic in two projects shows a card in both lanes. Each card names the other project. On a phone the lanes stack, the lane header sticks while its cards scroll, and Done folds into one row.

| Action                         | Operation (intent)               |
| ------------------------------ | -------------------------------- |
| Open the board                 | List projects with their rollups |
| Filter by stalled or questions | The same list, with a filter     |
| New project                    | Create a project                 |
| Archive a project              | Archive a project                |
| Open a card                    | Get an item                      |

## Drill-down

![Drill-down, wide screen](product/pm-drill-desktop.svg)

![Drill-down, phone](product/pm-drill-phone.svg)

The breadcrumb runs project, epic, story, task. A wide screen adds a tree of the epic, with the rollup or state on each row. The header shows kind, state, the stall badge, owner and the definition of done. Transitions are buttons above the notes. Mark blocked asks for a reason. The timeline lists notes and transitions, newest first, each with its kind, and chips filter it by kind. The References column groups links by type, and each link shows its target's state. On a phone, Notes, References and Questions are tabs, and the note composer sits above the tab bar.

| Action                      | Operation (intent) |
| --------------------------- | ------------------ |
| Mark done, Mark blocked     | Transition an item |
| Add a note, with its kind   | Append a note      |
| Add a reference             | Add a reference    |
| Remove a reference          | Remove a reference |
| Ask a question on this item | Ask a question     |
| Open a parent or child      | Get an item        |

## Question inbox

![Question inbox, wide screen](product/pm-inbox-desktop.svg)

![Answering a question, phone](product/pm-inbox-phone.svg)

To me lists open threads whose target is the reader. From me lists the threads the reader sent. Each row names the sender, the item and the age. A thread shows the question, the answer, then replies, oldest first. While the thread has no answer, the composer reads Answer and takes focus. After the answer, it reads Reply. On a phone a thread fills the screen.

| Action         | Operation (intent)          |
| -------------- | --------------------------- |
| Open the inbox | List questions for a target |
| Answer         | Answer a question           |
| Reply          | Reply in a thread           |
| Open item      | Get an item                 |

## Decision queue

![Decision queue, wide screen](product/pm-decisions-desktop.svg)

![Deciding, phone](product/pm-decisions-phone.svg)

The queue holds the questions addressed to the Driver seat, oldest first. The oldest one opens expanded, with its asker, its item and its references. The Driver types a decision and picks Decide. Decide answers the asker and appends a decision note to the item. Reply asks back and keeps the question in the queue. A reader without the Driver grant sees the same queue read-only, with the Driver's name.

| Action         | Operation (intent)                             |
| -------------- | ---------------------------------------------- |
| Open the queue | List questions for the Driver seat             |
| Decide         | Answer a question, then append a decision note |
| Reply          | Reply in a thread                              |
| Transfer seat  | Transfer the Driver seat                       |

## States

![Board states, wide screen](product/pm-states-desktop.svg)

![Board states, phone](product/pm-states-phone.svg)

1. Empty: the board says what a project is and shows New project. An empty inbox reads "No open questions".
2. Loading: skeleton lanes hold the layout with `aria-busy`. The filters and New project work at once.
3. Error: the view shows the Problem's title, detail and fix, with Try again and Report an issue, as [Dashboard requirements](dashboard.md) states.
4. Stalled: Stalled only sorts the oldest stall first. Each card names when it last moved. It carries Ask the owner and Add a supervisor note.

## URL

The board sits at `/t/<tenantId>/board`, with `?level=` and `?filter=` in the query. An item sits at `/t/<tenantId>/items/<itemId>`. The inbox sits at `/t/<tenantId>/inbox/<questionId>`, and the queue at `/t/<tenantId>/decisions`.

## Open questions

1. Is a decision a question sent to the Driver seat? The queue layout assumes so.
2. Which grant lets a person or chat agent take the Driver seat?

## FAQ

**Why are states the columns and projects the rows?** A row per project keeps each working set together. State columns put stalled and blocked work in one place across projects.

**Can an agent do what the board does?** Yes. Every action above is an API operation and an MCP tool.

**Can someone fix a wrong note?** Yes, with a new note that corrects it. Notes append only.

## Appendix of terms

| Term        | Meaning                                                 |
| ----------- | ------------------------------------------------------- |
| Swim lane   | One row of the board, holding one project's cards       |
| Rollup      | Done tasks out of all tasks under an item               |
| Stall badge | The mark a card gets when the stall rule fires          |
| Driver seat | The role that owns the portfolio and the decision queue |
