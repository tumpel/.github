# Project-management layer: product behaviour

| Field   | Value                                                                                                                                                                                       |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status  | Proposed                                                                                                                                                                                    |
| Scope   | Product behaviour and vocabulary of the spine, working sets, the Driver seat, questions, notes, references and role grants. The API and storage shape belong to the architect's spec.      |
| Related | [Project-management views](pm-layer-ux.md), [RFC: Foreman](RFC-TUM-Foreman.md), [RFC: Events](RFC-TUM-Events.md), [RFC: Triggers](RFC-TUM-Triggers.md), [Dashboard requirements](dashboard.md), [Limits](limits.md) |

## Summary

Tumpel tracks work in four kinds of item. A task is one owner's work with one definition of done. A story is an outcome that a foreman directs, and it closes when the outcome holds. An epic is a bounded theme with an end condition. A project is a time-scoped working set, such as "my week's work", that groups items and owns none of them. The board shows one swim lane per project.

One seat, the Driver, owns the portfolio and answers the decision queue. A person or a chat agent holds it, and it moves by transfer. Agents ask questions through recall's question and answer threads, and tumpel shows a waiting question as a stall. Every item carries append-only notes with a kind, and typed references to issues, pull requests, docs, files and other items. The dashboard and the MCP server call the same operations, listed in the parity table.

This doc owns behaviour and vocabulary. [Project-management views](pm-layer-ux.md) owns layout and links here for every rule. Sign-in, errors and live reads follow [Dashboard requirements](dashboard.md). Foremen and their subscriptions follow [RFC: Foreman](RFC-TUM-Foreman.md).

## Vocabulary

| Term             | Meaning                                                                                              |
| ---------------- | ---------------------------------------------------------------------------------------------------- |
| Item             | A task, story or epic. A project is a working set and holds items                                    |
| Owner            | The one person or agent session that answers for a task or an epic                                   |
| Director         | The foreman session that directs a story                                                             |
| Agent            | A harness session acting with a turn token ([RFC: Foreman](RFC-TUM-Foreman.md) D8)                   |
| Chat agent       | An MCP client outside a box, acting on a person's OAuth grant, such as a claude.ai conversation      |
| Portfolio        | Every story and epic in the tenant                                                                   |
| Driver seat      | The one tenant seat that owns the portfolio and answers the decision queue                           |
| Driver grant     | The grant that lets a person or a chat agent take the Driver seat                                    |
| Movement         | Any change on an item or its descendants: a transition, a note, an edit, a reference, a thread post  |
| Stall            | An Open item with no movement for the stall window, or past its review date                          |
| Rollup           | Values tumpel derives on read from an item's descendants or a project's content                      |
| Brief            | An item's compiled prompt: its own fields and notes, then its parents' by reference                  |
| Saved view       | A board filter kept in the URL. A theme without an end, such as "clear the backlog", is a saved view |

## Spine items

### Fields a person sees

Every item shows: kind, title, state, owner or director, parent, last movement time, stall badge with its reason and age, open question count, rollup, references with their live state, and its timeline of notes and transitions. Each kind adds one statement:

| Kind  | Statement          | Example                                                    |
| ----- | ------------------ | ---------------------------------------------------------- |
| Task  | Definition of done | The export answers CSV for one month, and a test reads it. |
| Story | Outcome            | A tenant downloads its invoices.                           |
| Epic  | End condition      | Every host shows its version on the board.                 |

An epic also has a review date.

S1: A task's parent is a story or an epic. A story's parent is an epic or nothing. An epic has no parent. An item has at most one parent and moves to another parent only through an edit by its owner, director or the Driver.

S2: A task has one owner: a member or an agent session. An epic has one owner: a member, an agent session, or the Driver seat. A story has one director: a foreman (a session with an Active subscription) or the Driver seat. An item created without an owner or director gets the Driver seat. The Driver seat as owner follows the seat through transfers.

S3: Creating an item requires its statement. Creating an epic also requires a review date. Tumpel refuses an empty statement and an epic whose review date has passed.

### Who creates and transfers

| Kind  | Creates                                                               | Transfers owner or director                              |
| ----- | --------------------------------------------------------------------- | -------------------------------------------------------- |
| Task  | Any member; an agent under an item it owns or directs                 | The task's owner, its parent's owner or director, the Driver |
| Story | Any member; an agent under an epic it owns                            | The Driver                                               |
| Epic  | Any member; the Driver                                                | The epic's owner, the Driver                             |

S4: Editing a title, a statement, a parent or a review date is open to the item's owner or director and the Driver. The timeline keeps the old text as an edit entry.

### States and transitions

Every item has three states: Open, Blocked and Done. Done carries an outcome: Met or Dropped.

| From    | To            | Who                          | Carries                     |
| ------- | ------------- | ---------------------------- | --------------------------- |
| Open    | Blocked       | Owner or director, the Driver | A reason, required          |
| Blocked | Open          | Owner or director, the Driver | Nothing                     |
| Open    | Done, Met     | Owner or director, the Driver | Nothing                     |
| Open    | Done, Dropped | Owner or director, the Driver | A reason, required          |
| Blocked | Done, Dropped | Owner or director, the Driver | A reason, required          |

S5: Done is final. A mistaken Done is fixed by a new item that mentions the old one.

S6: A task hands off independently. Its owner marks it Done, Met when its definition of done holds. That transition waits on no parent, sibling, review or approval.

S7: A story closes when true. Its director marks it Done, Met when the outcome holds, whatever the state of its tasks. In the same operation, tumpel marks each Open or Blocked task under it Done, Dropped with the reason "story closed". All tasks reaching Done never closes a story by itself.

S8: An epic ends on its end condition. Its owner marks it Done, Met when the condition holds. In the same operation, tumpel drops every Open or Blocked story and task under it with the reason "epic closed".

S9: An epic past its review date and still Open stalls with the reason "past review date". Its owner clears the stall by closing it or by moving the review date forward, which shows as an edit.

S10: Transitions and notes are separate. A note never changes a state, and a transition is never a note. Both show in one timeline, each marked as what it is.

### Rollup

S11: A story's and an epic's rollup is "Met tasks of all tasks" over their descendant tasks. A Dropped task leaves both numbers. A task's rollup is its own state.

S12: A card also shows the count of open questions on the item and its descendants, and the count of stalled descendants.

S13: Tumpel derives every rollup on read. No operation writes a rollup.

## Projects

W1: Any member creates a project with a name and a date range. The dates label the lane. They never change membership or state. A project is created and archived. Its name and dates never change.

W2: A member adds items to a project and removes them. Each change shows as movement on the project only. An item in a project belongs to it, together with all its descendants. That set is the project's content.

W3: Adding an item already in the content succeeds and changes nothing. Removing an item that is in the content only through an added ancestor fails, and the refusal names that ancestor.

W4: Archiving removes the lane from the board and leaves every item as it was. An archived project accepts no additions or removals and stays readable through the project list with its archived filter.

W5: A project's rollup is "Met tasks of all tasks" over its content, with each task counted once.

W6: An item can sit in many projects. Values that follow the item read the same in every lane: state, owner or director, stall, open questions, notes, references and the item's rollup. Values scoped to a lane: the lane's rollup, its counters, the card's "also in" list naming the other projects, and the breadcrumb, which starts at the project the reader came from.

W7: A lane's stalled counter counts the cards at the board's current level that carry a stall badge. A card with a stall badge always counts in its lane. The open question counter counts distinct open questions on any item in the content.

W8: A drill-down opened outside a lane, from the inbox or a direct URL, starts its breadcrumb at the item's top ancestor and lists the projects the item is in.

## The Driver seat

D1: Each tenant has one Driver seat, always held. The first Owner holds it when the tenant starts.

D2: An Owner gives the Driver grant to a member or to a chat agent's grant, and takes it away. Only a holder of the Driver grant takes the seat. An agent session never holds the grant or the seat.

D3: The holder or any Owner transfers the seat to another holder of the Driver grant. The transfer takes effect at once. From that moment tumpel refuses every Driver action of the previous holder, including a call already in flight that has not committed. The refusal names the new holder.

D4: When the holder loses the Driver grant or leaves the tenant, the seat moves to the Owner who made that change.

D5: The Driver owns the portfolio. The seat is owner or director of last resort for every story and epic (S2), may transition and transfer any item, and holds the decision queue.

### Decision queue

D6: The decision queue holds every open question whose target is the Driver seat, oldest first by the time asked. Tumpel accepts a question to the Driver seat only when its subject is an item, so each decision has an item to land on.

D7: The Driver answers with Decide. Decide is one operation. It posts the answer to the asker and appends a decision note with the same text to the subject item. The question leaves the queue only once both exist.

D8: Decide is keyed by the question. A repeated Decide with the same text returns the first result and writes nothing new. A Decide with different text on a decided question is refused, and the refusal shows the decision on record. When one half exists and the other failed, the question stays in the queue marked Deciding. Repeating Decide writes the missing half only.

D9: The Driver can reply before deciding. A reply keeps the question in the queue.

D10: The queue keeps the questions decided in the last 7 days below the open ones, newest first, each with its decision.

D11: A reader without the seat sees the queue read-only, with the holder's name.

## Questions

Q1: Questions, answers and replies live in recall and follow recall's thread design: one question, at most one answer, then replies, in one thread. Tumpel stores no thread. The board, the inbox and the drill-down read threads from recall.

Q2: Every message carries a protocol envelope: sender, target, kind (question, answer or reply) and thread id. A sender or target is a person, an agent session or the Driver seat, each named by URI. A question can carry a subject URI, such as an item. No field names a tumpel internal, so any system that speaks the envelope can ask or answer.

Q3: Recall delivers messages over tumpel's webhook subscriptions ([RFC: Events](RFC-TUM-Events.md) D7), signed per Standard Webhooks. Each answer produces one `answer.posted` delivery. A retry repeats its delivery id, so a receiver acts on it once.

Q4: Anyone in the tenant asks: a member, an agent, a chat agent. Ask the owner on an item targets its owner or director at the moment of asking.

Q5: The target answers. For the Driver seat, the current holder answers, through Decide. The sender and the target reply. Everyone else in the tenant reads.

Q6: Tumpel sends an answer, and each later reply, to an asking agent session as its next turn, queued behind its running turn. The turn names the thread and the subject item. Tumpel sends one turn per answer delivery id. A person sees the answer in the inbox under From me, with a dot until read.

Q7: A question stays open until answered or withdrawn. Only its sender withdraws it. Tumpel withdraws an agent's open questions when its session is archived. A question to a member who leaves the tenant moves to the Driver seat.

Q8: The inbox shows three lists. To me holds open threads whose target is the reader, or the Driver seat while the reader holds it. From me holds the threads the reader sent. Answered holds answered threads of either side, and moves a thread to the top on each new reply.

### The stall rule

Q9: An item is stalled when it is Open and nothing moved on it or its descendants for the stall window. The window is a tenant limit, 60 minutes by default, set like the others in [Limits](limits.md). Blocked and Done items never stall.

Q10: A stall carries one reason. "Waiting on a question" applies when the owner or director has an open question about the item, and names the oldest one. "Past review date" applies per S9. "No movement" covers the rest. The stall age counts from the last movement.

Q11: Asking a question is movement. A question unanswered past the window therefore stalls its item with "waiting on a question".

## Notes

N1: A note is an append-only entry on one item with a kind, an author, a time and text. Tumpel never edits or deletes a note, its kind, its author or its time. A correction is a new note.

N2: The initial kinds:

| Kind       | Meaning                                         | Who writes it                                                                |
| ---------- | ----------------------------------------------- | ---------------------------------------------------------------------------- |
| Supervisor | Guidance for the item's owner or director       | Any member, the Driver, the owner or director of an ancestor                 |
| Choice     | A choice the owner made and why                 | The item's owner or director                                                 |
| Decision   | A decision that binds the item and its subtree  | The Driver, through Decide or a direct note                                  |

N3: The composer picks a default kind by role: Choice for the owner, Decision for the Driver, Supervisor for everyone else. The author sees and changes the kind before adding.

N4: An item's brief is its kind, title, statement, state, references with live state, and every note on it, oldest first. The parent rollup follows: for each ancestor, nearest first, its title, statement and Supervisor and Decision notes. The brief references ancestor notes. Tumpel copies no note to a child. A project never enters a brief.

N5: Starting an agent on a task or an epic starts a session whose first prompt is the brief, and makes that session the owner. A foreman reads its story's brief through the same read. When a brief exceeds the size the architect sets, Choice notes drop first, oldest first, and Decision notes never drop.

N6: A kind that grows its own lifecycle, queries or constraints becomes its own primitive through a design change. The kind list grows only by that change or by a new append-only kind.

## References

R1: A reference is a typed link from an item to a URI: a GitHub issue, a GitHub pull request, a doc, a file, or another item. The types form a closed set:

| Type       | Meaning                       | Rollup rule                                                                                                                                                   |
| ---------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| implements | The item delivers the target  | Done when the issue is closed as completed, the pull request merged, or the item Met. The item shows "k of n implemented". At n of n, an Open item shows "ready to close" |
| blocks     | The item blocks the target    | While the item is not Done, the target shows "waiting on" the item. The item shows "blocks n"                                                                 |
| reviews    | The item reviews the target   | The item shows the pull request's review state: open, changes requested, approved, merged or closed                                                          |
| mentions   | The item points at the target | The item shows the target's state. No rollup                                                                                                                  |

R2: References never change a state (S10). "Ready to close" and "waiting on" are hints. The owner still transitions.

R3: Each target shows its live state: an issue as open, completed or not planned; a pull request as draft, open, merged or closed; an item as its state; a doc or file as File. A target tumpel cannot read shows Unknown with its last known state and when it was read.

R4: The rolled-up result shows on the card under the title and in the drill-down header. The References column lists each link under its type with its live state.

R5: Any member and the item's owner or director add and remove references. Each change is movement and shows in the timeline.

## Role grants

G1: Tumpel checks every grant at the API. The dashboard and the MCP tools call the same operations, so the MCP boundary enforces the same rules. Every refusal is a Problem naming the grant the caller lacks.

G2: Driver actions require the caller to hold the seat at commit: Decide, a Decision note, a reply in a Driver thread as the Driver, a transition or transfer of an item the caller does not own or direct, and transferring the seat. An Owner may transfer the seat without holding it (D3).

G3: An agent acts on items it owns or directs, and on their descendants: it creates tasks, transitions, appends notes of its allowed kinds and edits references. It asks, replies and withdraws in its own threads. Tumpel refuses every other write that carries a turn token.

G4: An Owner gives and takes the Driver grant.

## Parity

Every row is one operation, with one MCP tool and one dashboard control. The architect names each in TypeSpec.

| Intent                                   | Kind  | Used by                    | Who may call                              |
| ---------------------------------------- | ----- | -------------------------- | ----------------------------------------- |
| List projects with rollups and counters  | Read  | Board                      | Any member                                |
| List items, by kind, text, parent, state, stall, project | Read | Board, pickers  | Any member, agents                        |
| Get an item with rollup and live references | Read | Drill-down, decision queue | Any member, agents                       |
| List an item's timeline, by kind         | Read  | Drill-down                 | Any member, agents                        |
| Read an item's brief                     | Read  | Agents, drill-down         | Any member, agents                        |
| List threads: to me, from me, answered, by subject, to the Driver seat | Read | Inbox, decision queue, drill-down | Any member, agents |
| Get a thread                             | Read  | Inbox, decision queue      | Any member, agents                        |
| Get the Driver seat                      | Read  | Header, decision queue     | Any member, agents                        |
| Create a project                         | Write | Board                      | Any member                                |
| Archive a project                        | Write | Board                      | Any member                                |
| Add items to a project                   | Write | Board, drill-down          | Any member                                |
| Remove an item from a project            | Write | Board, drill-down          | Any member                                |
| Create an item                           | Write | Board, drill-down          | Per S3 and the create table               |
| Edit an item                             | Write | Drill-down                 | Per S4                                    |
| Transition an item                       | Write | Drill-down, board          | Per the transition table                  |
| Transfer an item's owner or director     | Write | Drill-down                 | Per the transfer table                    |
| Start an agent on an item                | Write | Drill-down                 | Any member, the Driver                    |
| Append a note                            | Write | Drill-down, stalled card   | Per N2                                    |
| Add a reference                          | Write | Drill-down                 | Per R5                                    |
| Remove a reference                       | Write | Drill-down                 | Per R5                                    |
| Ask a question                           | Write | Drill-down, stalled card   | Any member, agents, chat agents           |
| Answer a question                        | Write | Inbox                      | The target                                |
| Reply in a thread                        | Write | Inbox, decision queue      | Sender and target                         |
| Withdraw a question                      | Write | Inbox                      | Sender                                    |
| Decide                                   | Write | Decision queue             | The Driver                                |
| Transfer the Driver seat                 | Write | Decision queue, header     | The Driver, an Owner                      |
| Give or take the Driver grant            | Write | Members                    | An Owner                                  |

The board's counters, filters and level control reuse List projects and List items. The decision history reuses List threads. Try again repeats the failed read.

## User stories

### Spine

1. As a task owner, I mark my task done when its definition of done holds. Accept: the transition succeeds while its story and siblings stay Open, and the story's rollup rises by one.
2. As a foreman, I close my story when its outcome holds. Accept: the story reads Done, Met. Its Open tasks read Done, Dropped with "story closed". The rollup excludes them.
3. As a member, I create an epic. Accept: tumpel refuses it without an end condition or with a past review date. Past its review date, the epic shows "past review date".

### Projects

4. As a member, I make "my week" and add two stories and an epic. Accept: the lane shows them and every descendant. Adding a task already under the epic changes nothing. Removing that task is refused and names the epic.
5. As a member, I see one epic in two lanes. Accept: its state, stall and questions match in both lanes. Each lane counts it in its own counters. Each card names the other project.
6. As a member, I archive a project. Accept: the lane leaves the board, and every item keeps its state and other projects.

### Driver seat and decisions

7. As the Driver, I transfer the seat to a chat agent with the Driver grant. Accept: my next Decide fails and names the new holder. The chat agent's Decide succeeds.
8. As the Driver, I decide a question. Accept: the asker gets the answer as a turn, the item gets one Decision note, and the question leaves the queue. Repeating the call adds nothing.
9. As the Driver, I decide while recall is down. Accept: the question stays, marked Deciding, with the note on the item. A retry posts the answer once and adds no second note.

### Questions and stalls

10. As an agent, I ask the owner of my parent story. Accept: the question shows in the foreman's To me and as a badge on my task. After the stall window, my task shows "waiting on a question" with its age.
11. As an agent, I get an answer. Accept: it arrives as my next turn once, even when the delivery repeats.
12. As a member, I answer a thread addressed to someone else. Accept: tumpel refuses, and I can reply only when I am the sender.

### Notes and references

13. As a supervisor, I add a Supervisor note to an epic. Accept: every brief under that epic includes it, and no child timeline copies it.
14. As anyone, I try to edit a note. Accept: no operation does it.
15. As an owner, I link my task to a GitHub issue as implements. Accept: when the issue closes as completed, the card shows "1 of 1 implemented" and "ready to close". The task stays Open.

### Parity

16. As a chat agent, I run every action of the board, drill-down, inbox and decision queue through MCP. Accept: each row of the parity table has a tool, and each tool enforces the same grants as the dashboard.

## Non-goals

1. Scheduled triggers. Starting work on a clock stays with [RFC: Triggers](RFC-TUM-Triggers.md), and the board leaves it out.
2. Export adapters to Linear, Jira or WorkOS. The built-in tracker is the source of truth. Export comes later and is one-way.
3. Storing questions, answers or replies in tumpel. They live in recall.
4. Editing or deleting a note.
5. Renaming, re-dating or unarchiving a project.
6. Saved views as items. A theme without an end is a board filter.

## FAQ

### Can an agent hold the Driver seat?

A chat agent with the Driver grant can. An agent session in a box never can (D2).

### Does closing every task close the story?

No. The director closes a story when its outcome holds (S7).

### Does a closed GitHub issue close the task that implements it?

It shows "ready to close". The owner transitions (R2).

### What happens to a question nobody answers?

It stays open, and its item stalls with "waiting on a question" (Q7, Q10).

### Why can a project not own an item?

A project is a working set. Ownership sits with the owner, the director and the Driver (W1, D5).
