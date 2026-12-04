# Project-management layer: product behaviour

| Field   | Value                                                                                                                                                                                       |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status  | Proposed                                                                                                                                                                                    |
| Scope   | Product behaviour and vocabulary of the spine, working sets, the Driver seat, questions, notes, references and role grants. The API and storage shape belong to the architect's spec.      |
| Related | [Project-management views](pm-layer-ux.md), [RFC: Foreman](RFC-TUM-Foreman.md), [RFC: Events](RFC-TUM-Events.md), [RFC: Triggers](RFC-TUM-Triggers.md), [Dashboard requirements](dashboard.md) |

## Summary

Tumpel tracks work in four kinds of item. A task is one owner's work with one definition of done. A story is an outcome that a foreman directs, and it closes when the outcome holds. An epic is a bounded theme with an end condition. A project is a time-scoped working set, such as "my week's work", that groups items and owns none of them. The board shows one swim lane per project.

One seat, the Driver, owns the portfolio and answers the decision queue. A person or a chat agent holds it, and it moves by transfer. Agents ask questions through recall's question and answer threads, and tumpel shows a waiting question as a stall. Every item carries append-only notes with a kind, and typed references to issues, pull requests, docs, files and other items. The dashboard and the MCP server call the same operations.

This doc owns behaviour and vocabulary. [Project-management views](pm-layer-ux.md) owns layout, navigation, breadcrumbs, URLs and the mapping of each control to an intent listed here. Sign-in and errors follow [Dashboard requirements](dashboard.md). Foremen and their subscriptions follow [RFC: Foreman](RFC-TUM-Foreman.md).

## Vocabulary

| Term         | Meaning                                                                                                                       |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| Item         | A task, story or epic. A project is a working set and holds items                                                            |
| Owner        | The one member or agent session that answers for a task or an epic                                                           |
| Foreman      | A session with an Active subscription ([RFC: Foreman](RFC-TUM-Foreman.md#the-foreman-and-its-subscription)). It directs a story |
| Agent        | A harness session acting with a turn token ([RFC: Foreman, Origin](RFC-TUM-Foreman.md#origin))                                |
| Chat agent   | An MCP client outside a box acting on one member's OAuth grant, such as a claude.ai conversation. The grant names it          |
| Portfolio    | Every story and epic in the tenant                                                                                            |
| Driver seat  | The one tenant seat that owns the portfolio and answers the decision queue                                                    |
| Driver grant | The grant that lets a member or a chat agent take the Driver seat                                                             |
| Movement     | A transition, an edit, a note, a reference change or a thread post on an item or its descendants                              |
| Rollup       | Values tumpel derives on read from an item's descendants or a project's content                                              |
| Brief        | An item's compiled prompt (N4)                                                                                                |
| Saved view   | A board filter. A theme with no end, such as "clear the backlog", is a saved view and never an epic                         |

## Spine items

### Fields a person sees

Every item shows: kind, title, state, owner or foreman, parent, last movement time, stall badge with reason and age, needs-an-owner or needs-a-director badge, open question count, rollup, references with their live state, and its timeline of notes and transitions. Each kind adds one statement:

| Kind  | Statement          | Example                                                    |
| ----- | ------------------ | ---------------------------------------------------------- |
| Task  | Definition of done | The export answers CSV for one month, and a test reads it. |
| Story | Outcome            | A tenant downloads its invoices.                           |
| Epic  | End condition      | Every host shows its version on the board.                 |

An epic also has a review date.

S1: A task's parent is a story or an epic. A story's parent is an epic or nothing. An epic has no parent.

S2: A task and an epic each have at most one owner: a member or an agent session. A story has at most one foreman. Foremen direct stories, and nobody else directs one.

S3: Every item starts Open. Creating an item requires its statement, and an epic also requires a review date in the future. An item created without an owner, or a story created without a foreman, is Open and shows needs an owner or needs a director. It enters the decision queue (D6).

S4: A story whose foreman's subscription is Paused or Ended, or whose foreman's session is archived, shows needs a director and enters the decision queue. It keeps naming that foreman, marked inactive. The badge clears when the subscription is Active again or the Driver assigns another foreman.

### Who creates and transfers

| Kind  | Creates                                                     | Assigns or transfers the owner or foreman                     |
| ----- | ----------------------------------------------------------- | ------------------------------------------------------------- |
| Task  | Any member; an agent under an item it owns or directs       | The task's owner, its parent's owner or foreman, the Driver   |
| Story | Any member; an agent under an epic it owns                  | The Driver                                                    |
| Epic  | Any member                                                  | The epic's owner, the Driver                                  |

S5: An item's owner or foreman and the Driver edit its title, statement, parent or review date. The timeline keeps the old value as an edit entry.

### States and transitions

Every item is Open, Blocked or Done. Done carries an outcome: Met or Dropped.

| From    | To            | Carries            |
| ------- | ------------- | ------------------ |
| Open    | Blocked       | A reason, required |
| Blocked | Open          | Nothing            |
| Open    | Done, Met     | Nothing            |
| Open    | Done, Dropped | A reason, required |
| Blocked | Done, Dropped | A reason, required |

S6: The item's owner or foreman and the Driver make every transition. A Blocked item whose statement holds returns to Open before Done, Met.

S7: Done is final. A Done item accepts notes and references. Tumpel refuses its transitions, edits and transfers. A mistaken Done is fixed by a new item that mentions the old one.

S8: A task hands off independently. Its owner marks it Done, Met when its definition of done holds. That waits on no parent, sibling, review or approval.

S9: A story closes when true: its foreman marks it Done, Met when the outcome holds, whatever state its tasks are in. An epic ends on its end condition: its owner marks it Done, Met when the condition holds. Closing a parent never changes a child. Each unfinished child keeps its state and owner and stays on the board and in the parent's rollup. All tasks reaching Done never closes a story.

S10: Transitions and notes are separate. A note never changes a state, and a transition is never a note. Both show in one timeline, each marked as what it is.

### Rollup

S11: A story's and an epic's rollup is "Met tasks of all tasks" over their descendant tasks. A Dropped task leaves both numbers. A task's rollup is its own state.

S12: A card also shows the count of open questions on the item and its descendants and the count of stalled descendants.

S13: Tumpel derives every rollup on read. No operation writes one.

## Stall rule

T1: Only an Open item stalls. The stall window is 60 minutes. An item is stalled when one of these holds, and its badge shows the first that holds:

| Order | Reason              | Holds when                                                                                   | Age counts from              | Clears when                          |
| ----- | ------------------- | -------------------------------------------------------------------------------------------- | ---------------------------- | ------------------------------------ |
| 1     | Waiting on a question | Its owner or foreman asked a question about the item more than 60 minutes ago, still open  | That oldest open question    | The question is answered or withdrawn |
| 2     | Past review date    | It is an epic and its review date has passed                                                 | The review date              | It is Done or the date moves forward |
| 3     | No movement         | Nothing moved on it or its descendants for 60 minutes                                        | The last movement            | Anything moves                       |

T2: A recent movement never clears reason 1 or 2. An item that stops matching every row loses the badge.

T3: The board shows a badge within one minute of the moment its rule starts to hold and removes it within one minute of the moment it stops, while the board stays open.

## Projects

W1: Any member creates a project with a name and a date range. The dates label the lane and never change membership or state. Name and dates are fixed at creation.

W2: Any member adds items to an open project and removes them. An added item brings all its descendants, now and later. That set is the project's content.

W3: Adding an item already in the content succeeds and changes nothing. Removing an item that is in the content only through an added ancestor fails, and the refusal names that ancestor.

W4: Any member archives a project. Archiving removes its lane from the board and leaves every item as it was. An archived project refuses additions and removals. Its content and rollup stay derived on read, so they show later changes to its items and new descendants.

W5: A project's rollup is "Met tasks of all tasks" over its content, with each task counted once.

W6: An item can sit in many projects. These follow the item and read the same in every lane: state, owner or foreman, badges, open questions, notes, references and the item's rollup. These belong to one lane: the lane's rollup, its counters, and the card's list of the other projects that hold the item.

W7: A lane's stalled counter counts the cards at the board's current level that carry a stall badge, so every stalled card counts in its lane. The open question counter counts distinct open questions on any item in the content.

## The Driver seat

D1: Each tenant has one Driver seat, always held by one holder of the Driver grant. The first Owner holds both when the tenant starts.

D2: An Owner gives the Driver grant to a member or to a chat agent's OAuth grant, and takes it away. An agent session never holds the grant or the seat.

D3: The holder or any Owner transfers the seat to another holder of the Driver grant. The transfer takes effect when it commits. From then on tumpel refuses every Driver action of the previous holder that has not committed, and the refusal names the new holder.

D4: When the holder loses the Driver grant, leaves the tenant, or its chat agent's OAuth grant expires or is revoked, the seat moves at once to the earliest-joined Owner who holds the Driver grant. When no Owner holds it, the earliest-joined Owner gets the grant and the seat. The previous holder loses Driver writes at that moment.

D5: The Driver owns the portfolio: the Driver assigns owners and foremen, may transition and transfer any item, and answers the decision queue. The Driver assigns a foreman and never directs a story.

### Decision queue

D6: The decision queue holds three kinds of entry:

| Entry           | Enters when                                                | Leaves when                                             | Answered by     |
| --------------- | ---------------------------------------------------------- | ------------------------------------------------------- | --------------- |
| Question        | A question targets the Driver seat                         | Its answer and its decision note both exist             | Decide          |
| Assign an owner | A task or epic is Open with no owner                       | It has an owner or is Done                              | Assign an owner |
| Assign a foreman | A story shows needs a director (S3, S4)                   | Its foreman is active or it is Done                     | Assign a foreman |

D7: The queue lists entries oldest first by the time each entered. Entries with the same time keep the order tumpel received them in. An entry keeps its place until it leaves.

D8: Tumpel accepts a question to the Driver seat only when its subject is an item.

D9: Decide is one operation on a question entry, and it relies on recall accepting one answer per question (recall change 4). It posts the answer to the asker and appends a Decision note with the same text to the subject item.

D10: The first accepted Decide binds its text and author to the question before either half is written. A later or concurrent Decide with the same text returns that decision and writes only a missing half. A Decide with different text is refused and shows the bound text. A new holder after a transfer finishes a bound decision with the bound text, and the note keeps the original author.

D11: Until both halves exist, the entry stays in its place marked Deciding, also when recall already shows the answer.

D12: The Driver can reply to a question before deciding. A reply keeps the entry in the queue.

D13: The queue lists the questions decided in the last 7 days below the open entries, newest first, each with its decision.

D14: A reader without the seat sees the queue read-only, with the holder's name.

## Questions

Q1: Questions, answers and replies live in recall and follow its [question and answer design](https://github.com/mvhenten/recall/blob/85306a932c2d83ae07a52775b567bd2fe0134962/README.md#questions-and-answer-webhooks): one question, at most one answer, then replies, in one thread. Tumpel posts and reads them through recall. Tumpel stores no thread. This layer ships only after recall makes the changes listed in [Recall dependencies](#recall-dependencies).

Q2: Every message carries an envelope: sender, target, kind (question, answer or reply) and thread id. A sender or target is a member, an agent session, a chat agent or the Driver seat, each named by URI. A question can carry a subject URI, such as an item. No field names a tumpel internal, so another system that speaks the envelope can take part. A target and a question with no session depend on recall changes 1 and 2.

Q3: A chat agent's message names its OAuth grant as sender, and readers see it as the client acting for its member. Tumpel sets every sender from the authenticated caller. The answering party is the sender of the answer.

Q4: Recall publishes `answer.posted` once per answer and signs it per [Standard Webhooks](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md), with the secret recall issued when tumpel registered its receiver. Tumpel registers one receiver per tenant, verifies every delivery's signature and acts once per `webhook-id`. A lost delivery comes back through recall's redelivery with the same `webhook-id`.

Q5: Any member, agent or chat agent asks. Ask the owner on an item targets its owner or foreman at the moment of asking.

Q6: The target answers, and a question takes one answer (recall changes 1 and 4). For the Driver seat, the holder answers through Decide. The sender and the target reply. Everyone else in the tenant reads.

Q7: Tumpel sends the answer, and each later reply, to an asking agent session as its next turn, behind its running turn. The turn names the thread and the subject. Tumpel sends one turn per `webhook-id`.

Q8: A question stays open until answered or withdrawn. Its sender withdraws it. Tumpel withdraws an agent's open questions when its session is archived, and a member's questions to and from that member when they leave the tenant. A withdrawn thread is final and never enters the decision queue. Withdrawal depends on recall change 3. Once Decide binds a decision (D10), the question can no longer be withdrawn, and that decision can still be finished. A withdrawal that commits first takes the entry out of the queue, and Decide on it is refused.

Q9: Every thread a reader takes part in sits in one inbox list, checked in this order:

1. To me: it is open and targets the reader, or the Driver seat while the reader holds it. Or it holds a reply the reader has not read.
2. From me: the reader sent it and it is open.
3. Answered: every other thread.

Opening a thread marks it read. An answered thread with an unread reply sits in To me until read, then in Answered.

### Recall dependencies

The pinned [recall inbox contract](https://github.com/mvhenten/recall/blob/85306a932c2d83ae07a52775b567bd2fe0134962/README.md#questions-and-answer-webhooks) requires a session id on every question, threads a reply by its parent message id, and has no target, withdrawal or single-answer operation. This doc requires these recall changes before the layer ships:

1. A question carries a target: a member, an agent session, a chat agent or the Driver seat (Q2, Q5, Q6, Q9, D6).
2. A question can come from a sender with no session, such as a member or a chat agent (Q2, Q5).
3. The sender withdraws an open question, and recall marks the thread withdrawn and final, then refuses an answer to it (Q8).
4. Recall takes an answer as a separate kind from a reply, accepts one answer per question and refuses a second. A reply never answers a question, so Decide relies on the answer it posted (Q6, D9, D10, D11, D12).
5. Recall sends a signed delivery for each reply posted after the answer, each with its own `webhook-id`, so tumpel can wake the asking session once per reply (Q7).
6. Recall keeps an open question and its thread, with no expiry or eviction, until it is answered or withdrawn (Q8, D6).

## Notes

N1: A note is an append-only entry on one item with a kind, an author, a time and text. Tumpel never edits or deletes a note, its kind, its author or its time. A correction is a new note.

N2: The initial kinds:

| Kind       | Meaning                                        |
| ---------- | ---------------------------------------------- |
| Supervisor | Guidance for the item's owner or foreman       |
| Choice     | A choice the owner or foreman made and why     |
| Decision   | A decision that binds the item and its subtree |

N3: Each author may write these kinds on an item, and the composer opens on the default:

| Author                                   | May write                      | Default    |
| ---------------------------------------- | ------------------------------ | ---------- |
| The Driver                               | Decision, Supervisor, and Choice when it owns the item | Decision |
| The item's owner or foreman              | Choice, and Supervisor when it is a member | Choice |
| An ancestor's owner or foreman           | Supervisor                     | Supervisor |
| Any other member                         | Supervisor                     | Supervisor |

The author sees the kind and changes it to any kind it may write before adding. Decide writes its Decision note itself.

N4: An item's brief has two parts. First the item: kind, title, statement, state, owner or foreman, references with live state, then its notes oldest first. Then each ancestor, nearest first: kind, title, statement, then its Supervisor and Decision notes oldest first. The brief references ancestor notes, and tumpel copies no note to a child. A project never enters a brief.

N5: A brief over the size the architect sets leaves out the item's Choice notes, oldest first, until it fits, and states how many it left out. Supervisor and Decision notes never leave. A brief that still does not fit is refused, naming its size and the limit.

N6: Start an agent on a task or an epic starts a session whose first prompt is the brief and makes that session the owner. It follows the assign rule for that kind. A foreman reads its story's brief through Read a brief. Both get the same text for the same item at the same moment.

N7: A kind that grows its own lifecycle, queries or constraints becomes its own primitive through a design change.

## References

R1: A reference is a typed link from an item to a URI: a GitHub issue, a GitHub pull request, a doc, a file, or another item. The types form a closed set. Each type accepts some target kinds and rolls up by its own rule:

| Type       | Targets                         | Rollup on the item                                                                                                                                                                       |
| ---------- | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| implements | Issue, pull request, item       | "k of n implemented". n counts every implements reference. k counts an issue closed as completed, a merged pull request, an item Done, Met. With n of n on an Open item, it adds "ready to close". With no implements reference, no line shows |
| blocks     | Issue, pull request, item       | "blocks n". n counts references whose target is unfinished while the item is not Done. A target item shows "waiting on" the item for as long as it counts. Tumpel writes nothing to an external target |
| reviews    | Pull request                    | The pull request's state, the first that holds: merged, closed, draft, changes requested, approved, open. A review counts by each reviewer's latest one                                 |
| mentions   | Any                             | No rollup. The link shows its target's state                                                                                                                                              |

R2: An unfinished target is an open issue, an open or draft pull request, or an item not Done.

R3: Each target shows its live state: an issue as open, completed or not planned; a pull request as draft, open, merged or closed; an item as its state; a doc or file as File. A target tumpel cannot read shows Unknown with its last known state and when it was read. Unknown counts as unfinished.

R4: References never change a state. "Ready to close" and "waiting on" are hints, and the owner or foreman still transitions.

R5: The rollup shows on the card and in the item's header. The item lists each link under its type with its live state.

R6: Any member and the item's owner or foreman add and remove references. Each change is movement and shows in the timeline.

## Role grants

G1: Tumpel checks every rule at the API, and the MCP tools call the same operations, so both clients get the same answer. Every refusal is a Problem that names the rule the caller fails.

G2: Driver actions need the caller to hold the seat when the action commits: Decide, a Decision note, a reply as the Driver, an assignment the assign table gives only to the Driver, and a transition or transfer of an item the caller neither owns nor directs. An Owner transfers the seat without holding it (D3).

G3: An agent follows the same actor rule as any caller for each operation: the create, assign and transition rules, N3 for notes, R6 for references and Q5 and Q6 for threads. Owning an item gives no rights over a descendant's transitions. Tumpel refuses a Driver action that carries a turn token.

G4: An Owner gives and takes the Driver grant.

## Operations by intent

Each intent is one operation with one MCP tool and one CLI command, per [API](https://github.com/tumpel/control-plane/blob/main/rules/api.md) rule 5 and the [public surface](https://github.com/tumpel/control-plane/blob/main/doc/surface.md). [Project-management views](pm-layer-ux.md) maps each control to these intents. The architect names each operation.

| Intent                                        | Kind  | Who may call                          |
| --------------------------------------------- | ----- | ------------------------------------- |
| List projects with rollups and counters       | Read  | Any member, agents                    |
| List the projects that hold an item           | Read  | Any member, agents                    |
| List items, by kind, text, parent, state, badge, project | Read | Any member, agents             |
| Get an item with rollup and live references   | Read  | Any member, agents                    |
| List an item's timeline, by kind              | Read  | Any member, agents                    |
| Read a brief                                  | Read  | Any member, agents                    |
| Search reference targets                      | Read  | Any member, agents                    |
| List threads, by inbox list, subject or target | Read | Any member, agents                    |
| Get a thread                                  | Read  | Any member, agents                    |
| Get the decision queue                        | Read  | Any member, agents                    |
| Get the Driver seat                           | Read  | Any member, agents                    |
| List Driver seat candidates                   | Read  | The Driver, an Owner                  |
| Create a project                              | Write | Any member                            |
| Archive a project                             | Write | Any member                            |
| Add items to a project                        | Write | Any member                            |
| Remove an item from a project                 | Write | Any member                            |
| Create an item                                | Write | The create table                      |
| Edit an item                                  | Write | S5                                    |
| Transition an item                            | Write | S6                                    |
| Assign or transfer an owner or foreman        | Write | The assign table                      |
| Start an agent on an item                     | Write | The assign table                      |
| Append a note                                 | Write | N3                                    |
| Add a reference                               | Write | R6                                    |
| Remove a reference                            | Write | R6                                    |
| Ask a question                                | Write | Any member, agents, chat agents       |
| Answer a question                             | Write | Q6                                    |
| Reply in a thread                             | Write | Q6                                    |
| Withdraw a question                           | Write | Q8                                    |
| Mark a thread read                            | Write | The sender and the target             |
| Decide                                        | Write | The Driver                            |
| Transfer the Driver seat                      | Write | The Driver, an Owner                  |
| Give or take the Driver grant                 | Write | An Owner                              |

## User stories

### Spine

1. As a member, I create a task with no owner. Accept: it reads Open, shows needs an owner, and an Assign an owner entry joins the decision queue. Assigning an owner removes the badge and the entry.
2. As a task owner, I mark my task Done, Met. Accept: it succeeds while its story and siblings stay Open, and the story's rollup rises by one.
3. As a foreman, I close my story with two tasks Open. Accept: the story reads Done, Met. Both tasks stay Open with their owners, on the board and in the story's rollup.
4. As a member, I pause a story's foreman's subscription. Accept: the story shows needs a director and an Assign a foreman entry joins the queue. Resuming the subscription removes both.
5. As a member, I create an epic. Accept: tumpel refuses it with no end condition or with a past review date.

### Stall

6. As an agent, I ask a question about my task and keep adding notes. Accept: 60 minutes after asking, the task shows "waiting on a question", aged from the question, and the badge stays after each note. An answer clears it within one minute.
7. As a viewer, I watch an epic pass its review date while it has a 2-hour-old open question from its owner. Accept: the badge shows "waiting on a question".

### Projects

8. As a member, I make "my week" and add two stories and an epic. Accept: the lane shows them and every descendant. Adding a task already under the epic changes nothing. Removing that task is refused and names the epic.
9. As a member, I see a stalled epic in two lanes. Accept: its state, badge and questions match in both lanes, and each lane's stalled counter includes it at the epic level.
10. As a member, I archive a project, then a task joins one of its stories. Accept: the lane leaves the board, every item keeps its state, and the archived project's rollup includes the new task.

### Driver seat and decisions

11. As the Driver, I transfer the seat to a chat agent with the Driver grant. Accept: my next Decide is refused and names the new holder. The chat agent's Decide succeeds.
12. As an Owner, I take the Driver grant from the holder. Accept: the seat moves to the earliest-joined Owner with the grant, and the old holder's next Decision note is refused.
13. As the Driver, I decide. Accept: the asker gets the answer as one turn, the item gets one Decision note, and the entry leaves the queue. Repeating the call adds nothing.
14. As the Driver, I decide, recall posts the answer, and the note fails. Accept: the entry stays in its place, marked Deciding, with the order of the queue unchanged. A retry with different text is refused. A retry with the same text, by me or a new holder, adds the note once and the entry leaves.
15. As a member, I leave the tenant with a subjectless question addressed to me. Accept: the question reads withdrawn, and the queue holds no entry for it.

### Questions

16. As an agent, I get an answer and the delivery repeats. Accept: I get one turn.
17. As a member, I answer a thread addressed to someone else. Accept: tumpel refuses.
18. As an asker, my answered thread gets a reply. Accept: it sits in To me until I open it, then in Answered.

### Notes, briefs and references

19. As a foreman, I add a Supervisor note to my story. Accept: each task's brief includes it under the story, no task timeline holds it, and a session started on a task gets the same brief text that Read a brief returns.
20. As the Driver, I append a Decision note, then a Decision note that corrects it. Accept: the timeline and the brief show both, each with its kind, author and time.
21. As an owner, I link my task to a GitHub issue as implements. Accept: the card shows "0 of 1 implemented". When the issue closes as completed, it shows "1 of 1 implemented" and "ready to close", and the task stays Open. Linking a file as implements is refused.
22. As a member, I start an agent on a task I neither own nor direct, under a parent I neither own nor direct, without the seat. Accept: tumpel refuses, no session starts, and the owner stays.
23. As an epic owner agent, I mark another owner's task under my epic Done. Accept: tumpel refuses, and the task keeps its state.

### Parity

24. As a tester, I run each intent in this doc, with the inputs the views use, once through the API the dashboard calls and once through MCP, with the same caller. Accept: both give the same result, or the same refusal with the same rule named.

## Non-goals

1. Scheduled triggers. Starting work on a clock stays with [RFC: Triggers](RFC-TUM-Triggers.md), and the board leaves it out.
2. Export adapters to Linear, Jira or WorkOS. The built-in tracker is the source of truth. Export comes later and is one-way.
3. Storing questions, answers or replies in tumpel. They live in recall.
4. Editing or deleting a note.
5. Renaming, re-dating or unarchiving a project.
6. Saved views as items. A theme with no end is a board filter.
7. A rule that drops unfinished children when a parent closes.
