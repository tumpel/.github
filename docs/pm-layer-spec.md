# Project-management layer: technical spec

| Field   | Value |
| ------- | ----- |
| Status  | Proposed |
| Scope   | The protocol: TypeSpec models, operations and problems for the spine, projects, the Driver seat, notes, briefs and references; the question and answer protocol with recall; role grants at the API and MCP boundary. Control-plane storage, events and dashboard rendering |
| Related | [Product behaviour](pm-layer-product.md), [Project-management views](pm-layer-ux.md), [RFC: Events](RFC-TUM-Events.md), [RFC: Foreman](RFC-TUM-Foreman.md), [RFC: Triggers](RFC-TUM-Triggers.md), [RFC: Connectors](RFC-TUM-Connectors.md), [RFC: Tenant API](RFC-TUM-TenantApi.md) |

Storage follows [ADR-010](https://github.com/tumpel/control-plane/blob/main/doc/adr/010-bulk-data-out-of-the-database.md). The database holds metadata only, and bulk data lives in R2.

## Summary

The layer is one set of TypeSpec operations in tumpel/protocol. The dashboard and the MCP server call them, and no client has an operation of its own. Every product rule is checked in the tenant Durable Object, in the transaction that commits the write, so a refusal reads the same on every surface.

Items, projects, references, timelines and the Driver seat live in the tenant database, and note and decision texts are immutable bodies in R2. Questions, answers and replies live in recall. Tumpel posts and reads them through recall's inbox, receives `answer.posted` and a new `reply.posted` as signed Standard Webhooks deliveries, and wakes an asking session through the existing queued-turn path. Decide's seat-checked binding in tumpel is the decision's only lock, and every seat question and withdrawal passes through tumpel, so nothing can split a decision.

Product rules keep their ids from the product doc (S, T, W, D, Q, N, R, G). This spec numbers its own decisions P1 onward. The views doc's phone rules are cited as phone rule P1 to P5.

## Sources and conventions

This spec settles what the architect rulings on [#9](https://github.com/tumpel/.github/pull/9) and [#8](https://github.com/tumpel/.github/pull/8) deferred: the reply event's name and payload, closed-thread retention, how a binding blocks a withdrawal that goes straight to recall, and the answer and reply wire format.

P1: The models and operations land in two new protocol files, `typespec/lib/work.tsp` (spine, projects, seat, notes, references) and `typespec/lib/questions.tsp` (threads and decisions). They follow [TypeSpec](https://github.com/tumpel/control-plane/blob/main/rules/typespec.md): `<entity>Id` keys, `offsetDateTime` for business dates, epoch `int64` for `createdAt`, PascalCase string enums, a model per variant and inputs derived with `Create<X>`. Every refusal is the existing `Problem` in a `ProblemResponse`.

P2: A note's `kind` is a value on one note model. Every kind carries the same fields, so TypeSpec rule 6, which forbids a model with a `kind` field standing in for differently shaped variants, does not apply. The note stays one primitive as the fixed design requires. A kind that grows its own fields becomes its own model by N7.

P3: Every list operation pages with `cursor` and `limit`, at most 100 entries, and returns `{ entries, cursor }` with `cursor` empty at the end. Every write caps its input: 100 item ids per membership change, 20,000 characters per note or post, 4,000 per statement, 200 per title, 1,000 per reason.

## Parties and URIs

P4: Every party and item has one URI under the stage's dashboard origin. The item URI is the item's dashboard URL from [Project-management views](pm-layer-ux.md#url), so a person and a machine follow the same address.

| Party or target | URI |
| --------------- | --- |
| Member          | `https://<dashboard>/t/<tenantId>/members/<principalId>` |
| Agent session   | `https://<dashboard>/t/<tenantId>/sessions/<sessionId>` |
| Chat agent      | `https://<dashboard>/t/<tenantId>/chat-agents/<grantId>` |
| Driver seat     | `https://<dashboard>/t/<tenantId>/driver-seat` |
| Item            | `https://<dashboard>/t/<tenantId>/items/<itemId>` |

The API names parties by id, and the envelope names them by URI. Tumpel maps one to the other with this table and refuses a URI of another tenant with 422 `InvalidRequest`. Recall and any other envelope speaker treat a URI as an opaque label.

P5: A chat agent becomes a caller kind. `RequestCaller` gains `ChatAgentOrigin { kind: "ChatAgent"; principalId; grantId }`, set when a request carries an access token of an OAuth grant other than the dashboard's (`OAuthGrant.clientId` is not `tumpel-dashboard`). A device token stays `PersonOrigin`, and a turn token stays `TurnOrigin` ([RFC: Foreman D8](RFC-TUM-Foreman.md#origin)). This is an additive union member.

```typespec
@discriminated(#{ envelope: "none", discriminatorPropertyName: "kind" })
union Actor {
  Member: MemberActor,       // { kind: "Member"; principalId: EntityId }
  Session: SessionActor,     // { kind: "Session"; sessionId: EntityId }
  ChatAgent: ChatAgentActor, // { kind: "ChatAgent"; principalId: EntityId; grantId: EntityId }
}

@doc("Who a question goes to. ItemOwner resolves to the item's owner or foreman when the question is asked (Q5).")
@discriminated(#{ envelope: "none", discriminatorPropertyName: "kind" })
union QuestionTarget {
  Member: MemberActor,
  Session: SessionActor,
  ChatAgent: ChatAgentActor,
  DriverSeat: DriverSeatParty, // { kind: "DriverSeat" }
  ItemOwner: ItemOwnerTarget,  // { kind: "ItemOwner"; itemId: EntityId }
}
```

## Role grants

P6: Every rule of the product doc's "Who may call" column runs in the tenant Durable Object, inside the transaction that commits the write. The Worker passes the `RequestCaller` and the principal's `PrincipalRole` through the Tenant API and decides nothing. REST, MCP and the CLI share one handler per operation ([API](https://github.com/tumpel/control-plane/blob/main/rules/api.md) rule 5), so story 24 holds by construction. None of these operations joins the MCP-only or CLI-only lists of the [public surface](https://github.com/tumpel/control-plane/blob/main/doc/surface.md).

P7: A Driver action (G2) is a write that only the seat allows the caller to make. The handler first applies the caller's own rights: owner, foreman, parent owner or foreman, N3 author row, Q6 party. When those allow the write, it is an ordinary action. When only the seat allows it, it is a Driver action, and the same transaction reads the seat row and checks three things:

1. The caller is not `TurnOrigin`. Otherwise 403 `DriverSeatRequired`, detail "An agent session never holds the Driver seat" (G3).
2. The caller is the holder: a `PersonOrigin` whose principal holds the seat, or a `ChatAgentOrigin` whose grant holds it.
3. Otherwise 403 `DriverSeatRequired`, with the holder's display name in `detail` (D3).

| Operation | Driver action when |
| --------- | ------------------ |
| `Decisions_decide` | Always |
| `Notes_append` | The kind is Decision, or Supervisor on an item the caller owns or directs as a session, or Choice on an item the Driver owns |
| `Questions_reply` | The thread targets the Driver seat and the caller is not its sender |
| `Items_assign`, `Items_startAgent` | The assign table gives the change only to the Driver |
| `Items_transition`, `Items_patch` | The caller neither owns nor directs the item |
| `DriverSeat_transfer` | The caller is not an Owner |

P8: The seat check commits with the write it guards. A thread post commits its seat check in the tenant Durable Object, then posts to recall. A Decide commits at its binding (P20). A transfer that commits after either point leaves the action standing.

P9: Owner-only operations (`DriverGrants_create`, `DriverGrants_delete`) check `PrincipalRole.Owner` and refuse `TurnOrigin` with 403 `Forbidden`, as `Subscriptions_create` does. Every other actor rule that fails answers 403 `Forbidden`, and its `detail` names the rule in words, for example "Only the task's owner, its parent's owner or foreman, or the Driver assigns its owner."

P10: Each MCP tool description states who may call it, after the pattern of [RFC: Foreman D23](RFC-TUM-Foreman.md#guidance-in-the-mcp-server). The MCP server's instructions tell an agent to ask a question with `tumpel_question_ask` rather than in its chat, and that the Driver seat is never an agent's.

## Spine models

```typespec
@discriminated(#{ envelope: "none", discriminatorPropertyName: "state" })
union ItemState {
  Open: OpenState,               // { state: "Open" }
  Blocked: BlockedState,         // { state: "Blocked"; reason: Reason }
  DoneMet: DoneMetState,         // { state: "DoneMet" }
  DoneDropped: DoneDroppedState, // { state: "DoneDropped"; reason: Reason }
}

union Ownership { Owned: Owned /* { kind: "Owned"; owner: MemberActor | SessionActor } */, Unowned: Unowned }
union Direction {
  Active: ForemanActive,     // { kind: "Active"; sessionId: EntityId }
  Inactive: ForemanInactive, // { kind: "Inactive"; sessionId: EntityId }, S4
  None: NoForeman,           // { kind: "None" }
}
union StoryParent { Epic: UnderEpic /* { kind: "Epic"; epicItemId } */, None: TopLevel }

model TaskItem {
  kind: "Task";
  @key @visibility(Lifecycle.Read) itemId: EntityId;
  title: Title;
  definitionOfDone: Statement;
  @doc("A story or an epic (S1).") parentItemId: EntityId;
  @visibility(Lifecycle.Read) owner: Ownership;
  @visibility(Lifecycle.Read) state: ItemState;
  @visibility(Lifecycle.Read) itemVersion: int64;
  @visibility(Lifecycle.Read) createdAt: int64;
}
model StoryItem { kind: "Story"; /* itemId, title, itemVersion, createdAt as above */ outcome: Statement; parent: StoryParent; direction: Direction; state: ItemState; }
model EpicItem  { kind: "Epic";  /* as above */ endCondition: Statement; reviewAt: offsetDateTime; owner: Ownership; state: ItemState; }
union Item { Task: TaskItem, Story: StoryItem, Epic: EpicItem }

model Rollup { metTasks: int32; allTasks: int32; }  // S11, W5

@discriminated(#{ envelope: "none", discriminatorPropertyName: "reason" })
union Stall {
  None: NotStalled,                   // { reason: "None" }
  WaitingOnQuestion: WaitingStall,    // { reason: "WaitingOnQuestion"; since: offsetDateTime; questionId: EntityId }
  PastReviewDate: PastReviewStall,    // { reason: "PastReviewDate"; since: offsetDateTime }
  NoMovement: NoMovementStall,        // { reason: "NoMovement"; since: offsetDateTime }
}

union ProjectMembership {
  Direct: DirectMembership,       // { kind: "Direct"; projectId; name: DisplayName; state: ProjectState }
  Inherited: InheritedMembership, // { kind: "Inherited"; projectId; name; state; ancestorItemId: EntityId }
}

@doc("An item as a card shows it. Every field is derived on read (S13).")
model ItemCard {
  item: Item;
  rollup: Rollup;            // a task's rollup counts itself: 1 of 1 when DoneMet
  stall: Stall;
  needsAssignment: boolean;  // needs an owner or needs a director
  openQuestions: int32;      // on the item and its descendants (S12)
  stalledDescendants: int32;
  lastMovementAt: offsetDateTime;
  nextStall: NextStall;      // when the next T1 row starts to hold (P37)
  references: ReferenceRollup;
  memberships: ProjectMembership[];
}

model ItemDetail {
  ...ItemCard;
  ancestors: ItemRef[];      // nearest first, for the breadcrumb
  links: ReferenceView[];
  waitingOn: ItemRef[];      // items whose blocks reference counts this item (R1)
}

union ItemTransition {
  Block: Block,     // { to: "Blocked"; reason: Reason }
  Unblock: Unblock, // { to: "Open" }
  Meet: Meet,       // { to: "DoneMet" }
  Drop: Drop,       // { to: "DoneDropped"; reason: Reason }
}

union ItemAssignment {
  Owner: AssignOwner,     // { kind: "Owner"; owner: MemberActor | SessionActor }, task or epic
  Foreman: AssignForeman, // { kind: "Foreman"; sessionId: EntityId }, story
}

@discriminated(#{ envelope: "none", discriminatorPropertyName: "kind" })
union ItemPatch {
  Task: TaskPatch,   // { kind: "Task"; itemVersion: int64; title?: Title; definitionOfDone?: Statement; parentItemId?: EntityId }
  Story: StoryPatch, // { kind: "Story"; itemVersion: int64; title?: Title; outcome?: Statement; parent?: StoryParent }
  Epic: EpicPatch,   // { kind: "Epic"; itemVersion: int64; title?: Title; endCondition?: Statement; reviewAt?: offsetDateTime }
}
```

`ItemPatch` follows the existing `*_patch` operations: an absent field keeps its value, and only a patch body carries `?`. `itemVersion` is the version last read, and a mismatch answers 409 `Conflict`. A story moves to the top level with `parent: { kind: "None" }` and under an epic with `{ kind: "Epic", epicItemId }`, the `StoryParent` variants (S1, S5). A task's parent is always set, so `TaskPatch` takes an id. A patch whose `kind` is not the item's kind answers 422 `InvalidRequest`.

P11: `Items_create` takes `TaskCreate`, `StoryCreate` or `EpicCreate`, each with its first assignment as a union member: `{ item, assignment: ItemAssignment | Unassigned }`. A create whose statement is empty, whose parent breaks S1 or whose `reviewAt` is not in the future answers 422 `InvalidRequest`. The create table runs as P6.

P12: `Items_transition` takes one `ItemTransition`. A transition the state table does not list answers 409 `InvalidTransition`, naming the current state. Any write but a note or a reference on a Done item answers 409 `ItemDone` (S7).

## Projects

```typespec
enum ProjectState { Open: "Open", Archived: "Archived" }
model Project {
  @key @visibility(Lifecycle.Read) projectId: EntityId;
  @visibility(Lifecycle.Read, Lifecycle.Create) name: DisplayName;
  @visibility(Lifecycle.Read, Lifecycle.Create) startsAt: offsetDateTime;
  @visibility(Lifecycle.Read, Lifecycle.Create) endsAt: offsetDateTime;
  @visibility(Lifecycle.Read) state: ProjectState;
  @visibility(Lifecycle.Read) createdAt: int64;
}
model ProjectCreate is Create<Project>;
model ProjectLane { project: Project; rollup: Rollup; stalledCards: int32; openQuestions: int32; }
enum ItemLevel { Epic: "Epic", Story: "Story", Task: "Task" }
```

P13: `Projects_list` takes `state` (default `Open`) and `level`, which W7's stalled counter counts at. "List the projects that hold an item" is `Items_get`'s `memberships`: the views read it with the item they already load, so a second operation would serve the same need ([API](https://github.com/tumpel/control-plane/blob/main/rules/api.md) rule 2). Each membership names the ancestor that brings the item in.

P14: `Projects_addItems` takes up to 100 item ids and answers the lane. An item already in the content changes nothing (W3). `Projects_removeItem` on an item held only through an ancestor answers 409 `InheritedMembership`, naming the ancestor's title in `detail`. Both answer 409 `ProjectArchived` on an archived project. `Projects_archive` on an archived project answers the project unchanged.

## Operations

| Intent | Operation | Route | MCP tool |
| ------ | --------- | ----- | -------- |
| List projects with rollups and counters | `Projects_list` | `GET /v1/projects` | `tumpel_project_list` |
| List the projects that hold an item | `Items_get` (P13) | `GET /v1/items/{itemId}` | `tumpel_item_get` |
| List items, by kind, text, parent, state, badge, project | `Items_list` | `GET /v1/items?kind&q&parentItemId&state&stalled&openQuestions&projectId` | `tumpel_item_list` |
| Get an item with rollup and live references | `Items_get` | `GET /v1/items/{itemId}` | `tumpel_item_get` |
| List an item's timeline, by kind | `Items_listTimeline` | `GET /v1/items/{itemId}/timeline?entry` | `tumpel_item_list_timeline` |
| Read a brief | `Items_getBrief` | `GET /v1/items/{itemId}/brief` | `tumpel_item_get_brief` |
| Search reference targets | `References_searchTargets` | `GET /v1/reference-targets?q&type` | `tumpel_reference_search_targets` |
| List threads, by inbox list, subject or target | `Questions_list` | `GET /v1/questions?box&about&target` | `tumpel_question_list` |
| Get a thread | `Questions_get` | `GET /v1/questions/{questionId}` | `tumpel_question_get` |
| Get the decision queue | `Decisions_list` | `GET /v1/decisions` | `tumpel_decision_list` |
| Get the Driver seat | `DriverSeat_get` | `GET /v1/driver-seat` | `tumpel_driver_seat_get` |
| List Driver seat candidates | `DriverGrants_list` (P18) | `GET /v1/driver-grants` | `tumpel_driver_grant_list` |
| Create a project | `Projects_create` | `POST /v1/projects` | `tumpel_project_create` |
| Archive a project | `Projects_archive` | `POST /v1/projects/{projectId}/archive` | `tumpel_project_archive` |
| Add items to a project | `Projects_addItems` | `POST /v1/projects/{projectId}/items` | `tumpel_project_add_items` |
| Remove an item from a project | `Projects_removeItem` | `DELETE /v1/projects/{projectId}/items/{itemId}` | `tumpel_project_remove_item` |
| Create an item | `Items_create` | `POST /v1/items` | `tumpel_item_create` |
| Edit an item | `Items_patch` | `PATCH /v1/items/{itemId}` | `tumpel_item_patch` |
| Transition an item | `Items_transition` | `POST /v1/items/{itemId}/transitions` | `tumpel_item_transition` |
| Assign or transfer an owner or foreman | `Items_assign` | `PUT /v1/items/{itemId}/assignment` | `tumpel_item_assign` |
| Start an agent on an item | `Items_startAgent` | `POST /v1/items/{itemId}/agent` | `tumpel_item_start_agent` |
| Append a note | `Notes_append` | `POST /v1/items/{itemId}/notes` | `tumpel_note_append` |
| Add a reference | `References_add` | `POST /v1/items/{itemId}/references` | `tumpel_reference_add` |
| Remove a reference | `References_remove` | `DELETE /v1/items/{itemId}/references/{referenceId}` | `tumpel_reference_remove` |
| Ask a question | `Questions_ask` | `POST /v1/questions` | `tumpel_question_ask` |
| Answer a question | `Questions_answer` | `PUT /v1/questions/{questionId}/answer` | `tumpel_question_answer` |
| Reply in a thread | `Questions_reply` | `POST /v1/questions/{questionId}/replies` | `tumpel_question_reply` |
| Withdraw a question | `Questions_withdraw` | `POST /v1/questions/{questionId}/withdraw` | `tumpel_question_withdraw` |
| Mark a thread read | `Questions_markRead` | `POST /v1/questions/{questionId}/read` | `tumpel_question_mark_read` |
| Decide | `Decisions_decide` | `PUT /v1/questions/{questionId}/decision` | `tumpel_decision_decide` |
| Transfer the Driver seat | `DriverSeat_transfer` | `POST /v1/driver-seat/transfer` | `tumpel_driver_seat_transfer` |
| Give or take the Driver grant | `DriverGrants_create`, `DriverGrants_delete` | `POST /v1/driver-grants`, `DELETE /v1/driver-grants/{driverGrantId}` | `tumpel_driver_grant_create`, `_delete` |

Each CLI command follows the surface naming: `tumpel item start-agent`, `tumpel driver-seat transfer`. The Worker's authenticated CORS answer for the dashboard origin adds `PATCH` to its `access-control-allow-methods`, which lists `GET, POST, PUT, DELETE, OPTIONS` today, so the dashboard can call `Items_patch`. The table adds 30 operations, which needs the owner's approval ([API](https://github.com/tumpel/control-plane/blob/main/rules/api.md) rule 4).

P15: `Items_startAgent` takes `{ personaId, model, repository }`, the inputs of `Sessions_start`, on a task or an epic. It builds the brief, starts the session through the `Sessions_start` path with the brief as its first prompt, and assigns the session as owner, all in one tenant request (N6). The assign table runs as P6, and a refusal starts nothing (story 22). A story answers 422 `InvalidRequest`, because a foreman comes from a subscription.

## The Driver seat and the decision queue

```typespec
union DriverGrantHolder { Member: MemberActor, ChatAgent: ChatAgentActor }
model DriverGrant {
  @key @visibility(Lifecycle.Read) driverGrantId: EntityId;
  @visibility(Lifecycle.Read, Lifecycle.Create) holder: DriverGrantHolder;
  @visibility(Lifecycle.Read) createdAt: int64;
}
model DriverSeat { holder: DriverGrantHolder; holderName: DisplayName; since: offsetDateTime; }
model DriverSeatTransfer { driverGrantId: EntityId; }

union QueueEntry {
  Question: QuestionEntry,           // { kind: "Question"; questionId; enteredAt; asker: Actor; about: ItemRef; binding: Binding }
  AssignOwner: AssignOwnerEntry,     // { kind: "AssignOwner"; enteredAt; item: ItemRef }
  AssignForeman: AssignForemanEntry, // { kind: "AssignForeman"; enteredAt; item: ItemRef }
}
union Binding {
  Unbound: Unbound,   // { kind: "Unbound" }
  Deciding: Deciding, // { kind: "Deciding"; text: NoteText; decidedBy: Actor; boundAt: offsetDateTime; answerPosted: boolean; notePosted: boolean }
}
model Decision { questionId: EntityId; text: NoteText; decidedBy: Actor; answerMessageId: EntityId; noteId: EntityId; decidedAt: offsetDateTime; }
model DecisionQueue { seat: DriverSeat; entries: QueueEntry[]; history: Decision[]; }
model DecisionInput { text: NoteText; }
```

P16: `Decisions_list` answers open entries in D7 order: recall's open questions to the seat with no binding, every incomplete binding and the assign entries. Open entries leave out questions in `seat_withdrawals` and questions covered by a `party_closures` cutoff, whatever recall shows. History lists the decisions completed in the last 7 days, newest first by the time the second half committed (D13). Every caller reads it, and the read carries the seat so a reader without it sees the holder (D14).

P17: `Questions_answer` on a thread that targets the Driver seat answers 403 `Forbidden` with the fix "Answer it with Decide" (Q6). `DriverSeat_transfer` names the destination's Driver grant. A grant that does not exist answers 404 `NotFound`. The holder or any Owner calls it (D3).

P18: The candidate list is the list of Driver grants, so `DriverGrants_list` serves it, readable by the holder and every Owner. Everyone else gets 403 `Forbidden`. An agent session holds no grant, so `DriverGrants_create` refuses a `SessionActor` holder by type (D2).

P19: `Decisions_decide` is one `PUT` on the question. The binding row in the tenant database is the decision's only lock and its one owner of truth. Every question to the seat, and every withdrawal of one, passes through tumpel (P27), so the tenant Durable Object orders the binding against both. After the seat check of P7, Decide runs these steps, each safe to repeat:

1. Resolve. With a binding of the same text, Decide goes to step 3 whatever the thread's state. With other text, it answers 409 `DecisionBound` with the bound text in `detail` (D10).
2. Bind. With no binding, Decide reads the thread from recall. It must target the seat, be about an item and read Open, or it answers 409 `QuestionNotOpen`. One transaction then re-checks the seat, refuses when `seat_withdrawals` holds the question, refuses with 409 `QuestionNotOpen` (Withdrawn) when the question's sender has a `party_closures` row whose cutoff is after the question's `createdAt`, and inserts the binding: `decisionId`, author, text (P34), asker, item and the question's `createdAt`. That transaction is the commit point.
3. Finish. Decide posts the answer to recall with `idempotency_key` set to the `decisionId`, acting as the seat with the binding's author (P25a), and records it in `decision_answers`. Recall answers a repeated key with the existing answer. Decide then inserts the Decision note with `noteId` equal to the `decisionId`, with its event, so a repeat inserts nothing.

P20: From the commit point on, the seat holder of the moment finishes the decision with the bound text, and a transfer refuses only a Decide that had not bound (D3, D10). Until both halves exist, the binding is an open queue entry at its question's `createdAt`, whatever recall shows (D11, story 14). A failed step 3 fails the call, and a repeat finishes it. Recall holds nothing for a decision.

## Notes and briefs

```typespec
enum NoteKind { Supervisor: "Supervisor", Choice: "Choice", Decision: "Decision" }
model Note {
  @key @visibility(Lifecycle.Read) noteId: EntityId;
  @visibility(Lifecycle.Read) itemId: EntityId;
  @visibility(Lifecycle.Read, Lifecycle.Create) kind: NoteKind;
  @visibility(Lifecycle.Read, Lifecycle.Create) text: NoteText;
  @visibility(Lifecycle.Read) author: Actor;
  @visibility(Lifecycle.Read) createdAt: int64;
}
model NoteCreate is Create<Note>;

union TimelineEntry {
  Note: NoteEntry,             // { entry: "Note"; note: Note }
  Transition: TransitionEntry, // { entry: "Transition"; from: ItemState; to: ItemState; actor: Actor; at }
  Edit: EditEntry,             // { entry: "Edit"; field: EditedField; oldValue: string; newValue: string; actor; at }
  Assignment: AssignmentEntry, // { entry: "Assignment"; from: Ownership | Direction; to: Ownership | Direction; actor; at }
  Reference: ReferenceEntry,   // { entry: "Reference"; change: "Added" | "Removed"; reference: Reference; actor; at }
}
model Brief { itemId: EntityId; text: Prompt; omittedChoiceNotes: int32; }
```

P21: `Notes_append` has no update or delete path, and no operation names a note for writing (N1). The N3 table runs as P6. `Items_listTimeline` filters by a repeatable `entry` and a repeatable note `kind`.

P22: A brief is Markdown that tumpel builds on read, in N4 order: the item block (kind, title, statement, state, owner or foreman, each reference with its type, URI and live state, then every note oldest first with kind, author and time), then one block per ancestor, nearest first (kind, title, statement, its Supervisor and Decision notes oldest first). The size limit is the `Prompt` limit of 100,000 characters, because a brief becomes a session's first prompt. Over it, the brief drops the item's Choice notes oldest first and states the count in `omittedChoiceNotes` and in its text. A brief still over the limit answers 413 `BriefTooLarge`, naming its size and the limit (N5). `Items_getBrief` and `Items_startAgent` call one builder, so both get the same text (N6).

## References

```typespec
enum ReferenceType { Implements: "Implements", Blocks: "Blocks", Reviews: "Reviews", Mentions: "Mentions" }
union ReferenceTarget {
  Issue: IssueTarget,             // { target: "Issue"; uri: HttpUrl; repository: RepositoryUrl; number: int32 }
  PullRequest: PullRequestTarget, // { target: "PullRequest"; uri; repository; number }
  File: FileTarget,               // { target: "File"; uri }
  Doc: DocTarget,                 // { target: "Doc"; uri }
  Item: ItemTarget,               // { target: "Item"; uri; itemId: EntityId }
}
model Reference { @key referenceId: EntityId; itemId: EntityId; type: ReferenceType; target: ReferenceTarget; createdBy: Actor; createdAt: int64; }
model ReferenceAdd { type: ReferenceType; uri: HttpUrl; }

union TargetState {
  Issue: IssueState,             // { target: "Issue"; state: "Open" | "Completed" | "NotPlanned" }
  PullRequest: PullRequestState, // { target: "PullRequest"; state: "Draft" | "Open" | "Merged" | "Closed"; review: "None" | "ChangesRequested" | "Approved" }
  File: FileState,               // { target: "File" }, also for a doc (R3)
  Item: ItemTargetState,         // { target: "Item"; state: ItemState }
  Unknown: UnknownState,         // { target: "Unknown"; lastKnown: KnownTargetState; readAt: offsetDateTime }
}
model ReferenceView { reference: Reference; state: TargetState; }
model ReferenceRollup {
  implements: ImplementsNone | ImplementsCounted; // Counted: { implemented: int32; total: int32; readyToClose: boolean }
  blocks: int32;
  review: ReviewNone | ReviewState;               // the first that holds, per R1
}
```

P23: `References_add` classifies the URI once, by shape: `github.com/<owner>/<repo>/issues/<n>` is an issue, `/pull/<n>` a pull request, `/blob/` or `/tree/` a file, a P4 item URI an item, and any other `https` URI a doc. A type that does not accept the target kind, such as a file as implements, answers 422 `InvalidRequest` (R1). The `referenceId` is a UUID v5 of item, type and URI, so adding the same link twice answers the existing reference.

P24: Tumpel resolves a GitHub target with the tenant's GitHub App installation tokens and an item target from the tenant database. `References_add` reads the target once. A target it cannot read, such as a repository with no installation, answers 422 `InvalidRequest` with the fix "Install the GitHub App on the repository." A later read that fails answers `Unknown` with the last known state (R3). `References_searchTargets` searches items by title and the installation's issues and pull requests, and filters by the target kinds `type` accepts. When and where live state is cached belongs to part 2.

## Question and answer protocol

### The envelope

P25: Every message is one JSON envelope. Recall stores it and tumpel stores none of it (Q1).

```json
{
  "messageId": "msg_2f9c",
  "threadId": "msg_2f9c",
  "kind": "question",
  "party": "https://dash.example/t/ten_1/sessions/ses_8",
  "author": "https://dash.example/t/ten_1/sessions/ses_8",
  "target": "https://dash.example/t/ten_1/driver-seat",
  "about": "https://dash.example/t/ten_1/items/itm_4",
  "body": "Ship CSV first and PDF next week? 1. Yes (recommended) 2. No",
  "createdAt": "2026-12-04T10:00:00Z"
}
```

1. `threadId` is the question's `messageId`. The API's `questionId` is the same value.
2. `kind` is `question`, `answer` or `reply`. An answer and a reply carry `threadId` and no `about`. `about` is optional on a question.
3. `target` on an answer is the asker. On a reply it is the other party of the thread: the asker when the target replies, and the question's target when anyone else does.
4. Every field is a URI, an id or text. No field names a tumpel table, operation or state, so any system that speaks the envelope takes part.

`about` replaces nothing in recall: recall's existing `subject` stays the message's title line, and the envelope uses `about` to keep the two apart. The envelope's sender travels as the wire fields `party` and `author` (P25a). Tumpel sets both from the authenticated caller through P4 (Q3) and never sends `session_id`.

P25a: Envelope URIs are labels. Recall authorizes each mutation against a verified acting party in the tenant's recall scope:

1. The verified authority for the tenant's URI prefix, `https://<dashboard>/t/<tenantId>/`, is a separate recall grant, the questions credential. The recall connector's setup step authorizes it, and the tenant Durable Object keeps it sealed. No dispatch grant names it and `ConnectorTokens_fetch` never serves it, so it never reaches a box ([RFC: Connectors D9](RFC-TUM-Connectors.md#token-endpoint)). Recall accepts a message only on that credential when its acting party or its `target` is under the prefix: a question, answer, reply or withdrawal addressed to a tenant party as well as one sent by it. Any other credential acts as the one party it was issued to. The client and scope mechanics are recall work (RW7).
2. A post carries `party`, the acting party recall checks, and `author`, a label naming who wrote it. The caller acts as the seat only when P7 classes the write as a Driver action: `party` is then the seat URI and `author` the member or chat agent (Q3, D10). When the caller's own party is the thread's sender or target, it acts as itself, and both fields name the caller.
3. Recall accepts an answer only from the target's party, a withdrawal only from the sender's and a reply from either. It records `party` and `author` on each message.

### Wire format

P26: Tumpel reaches recall's inbox with the questions credential (P25a). Each tumpel operation is one recall call, and every filter runs in recall's query before it pages:

| Tumpel operation | Recall call | Recall answers |
| ---------------- | ----------- | -------------- |
| `Questions_ask` | `POST /v2/inbox` with `kind: "question"`, `party`, `author`, `target`, `about`, `body` | The envelope |
| `Questions_answer`, Decide step 3 | `POST /v2/inbox` with `kind: "answer"`, `question_id`, `party`, `author`, `target`, `body`, `idempotency_key` | The envelope. A repeated key answers the existing answer. Any other second answer is 409. Withdrawn is 409 |
| `Questions_reply` | `POST /v2/inbox` with `kind: "reply"`, `question_id`, `party`, `author`, `target`, `body` | The envelope. Withdrawn is 409. A reply before the answer is accepted (D12) |
| `Questions_withdraw` | `POST /v2/inbox/{id}/withdraw` with `party` | The thread. Answered is 409. A repeat succeeds |
| `Questions_get` | `GET /v2/inbox/{id}` | The question, its answer, its replies oldest first, `state` (`Open`, `Answered`, `Withdrawn`) and `closedAt` |
| `Questions_list` | `GET /v2/inbox?kind=question&party=<uri>&box=<to-me\|from-me\|answered>&about=<uri>&target=<uri>` | Thread summaries, oldest first, 100 a page. `party` repeats for the reader and, while the reader holds it, the seat. Recall buckets each thread (Q9) and sets `unread` by the party the thread takes part with |
| `Questions_markRead` | `POST /v2/inbox/{id}/read` with that same party | Nothing |
| `Decisions_list` | `GET /v2/inbox?kind=question&target=<seat uri>&state=Open` | Thread summaries, merged with incomplete bindings (P16) |
| `Members_remove`, archiving a session (P40) | `POST /v2/inbox/close-party` with `party` and `before`, the cutoff from `party_closures` | One write in recall. From then on every thread to or from the party that was open at the cutoff reads Withdrawn, with or without `about`. A repeat succeeds |

`Questions_answer` sets `idempotency_key` to a UUID v5 of the question id and the caller's URI. An answer and a reply are both posts with `question_id`. `kind` alone decides which one a post is, and `reply_to` stays for plain messages. That is the answer and reply wire format the #9 ruling deferred.

P26a: A recall refusal reaches the caller as that refusal, on the connector's existing failure path. A missing or expired recall credential answers `NoCredential` or `CredentialExpired`, and recall's 401 and 403 take the connector's existing typed auth failures (`CredentialExpired`, `ConnectorAuthRefused`), never `RecallUnavailable`. A 404 answers `NotFound`, and each 409 of the table its own code. A 429 answers 429 with recall's `Retry-After`, and a 503 with `Retry-After` answers 503 `RecallUnavailable` with it. Any other status answers 503 `RecallUnavailable` without `Retry-After`, with recall's status in `detail`. A deadline or network failure takes the connector's existing handling. The control plane never retries. A client retries only a retryable status (429, or 503 with `Retry-After`) on an operation safe to repeat (every read, `Questions_answer`, `Questions_withdraw`, `Questions_markRead`, `Decisions_decide`), with exponential backoff and a hard stop after 10 retries ([Storage](https://github.com/tumpel/control-plane/blob/main/rules/storage.md) rule 4). A timed-out `Questions_ask` or `Questions_reply` may have posted, so its `fix` tells the caller to read the thread first.

P27: Every question to the Driver seat comes through tumpel: D8 limits it to an item subject, which only tumpel checks, and P25a lets only tumpel act for a tenant party. `Questions_withdraw` on a seat question first inserts a `seat_withdrawals` row, refused when a binding exists, then calls recall. Decide's bind is refused when that row exists (P19). Whichever commits first wins (Q8). A failed recall call fails the withdrawal, and a repeat resumes it from its row.

P28: Recall keeps an open thread with no expiry and no eviction (recall change 6), and a closed thread for 30 days after its last message. Marking it read never evicts it. After that, `Questions_get` answers 404 `NotFound`. A decision needs nothing from recall once its answer is posted, because its binding holds the text, author, asker, item and place, so a thread's expiry never touches a Deciding entry.

### Deliveries

P29: Recall sends these events on the tenant's one webhook registration, each signed per [Standard Webhooks](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md): headers `webhook-id`, `webhook-timestamp` and `webhook-signature` (`v1,` and the base64 HMAC-SHA256 of `<webhook-id>.<webhook-timestamp>.<body>` under the `whsec_` secret).

| Event | Sent when | `data` |
| ----- | --------- | ------ |
| `question.posted` | Once per question | `questionId` |
| `answer.posted` | Once per answer | `questionId`, `answerId` |
| `reply.posted` | Once per reply posted after the answer, each with its own `webhook-id` | `questionId`, `replyId` |
| `question.withdrawn` | Once per withdrawal | `questionId` |
| `party.closed` | Once per `close-party` | `party` |

Each body is `{ "type", "timestamp", "data" }` with ids only, as tumpel's own events are ([RFC: Events D1](RFC-TUM-Events.md#event-catalogue)). The receiver reads the thread for the rest. A redelivery keeps the original `webhook-id` and body and carries a fresh, signed `webhook-timestamp`, so it passes the timestamp check anywhere in recall's 30-day redelivery window.

P30: Tumpel's receiver is `POST /recall/webhook/{tenantId}` on the API Worker, outside `/v1`, beside the GitHub webhook. There is one registration per tenant:

1. The step that commits the recall connector's credential registers the receiver with `POST /v2/webhooks` and the five events when `recall_receivers` holds none, and commits the returned secret before it answers. `Questions_ask` answers 409 `NoCredential` until that row exists.
2. Recall returns the secret once. When the answer is lost, the next setup lists `GET /v2/webhooks`, deletes this URL's registration that has no committed secret, and registers again. The receiver refuses every delivery while no secret is committed.
3. Replacing or reauthorizing the credential for the same recall account keeps the registration, its secret and its delivery log, so outstanding deliveries keep their ids (Q4). A replacement for another account, by `recall_receivers.recall_account`, answers 409 with the fix "Disconnect the recall connector first". `Connectors_delete` deletes the registration and the row, which ends the tenant's questions integration and is the explicit reset.
4. `signedWebhook` admits the route with the GitHub route. Before the secret lookup, the Worker applies the existing ingress limiter, keyed by source and `tenantId`. It then reads the secret with a Tenant API read outside the rate wrapper, verifies the signature and refuses a `webhook-timestamp` more than 5 minutes from now with 400. Only then does it charge `WEBHOOK_RATE` once and pass the delivery on, so an unsigned request spends no tenant's quota.

P31: A verified delivery is the only path that appends `ThreadChanged`, and tumpel's own recall calls append nothing. `ThreadChanged` and `ThreadsClosed` are invalidations carrying ids only, and event consumers already tolerate a repeat. The receiver reads the thread, with its `version`, outside the transaction. One transaction then updates `open_questions` (P32) only when the version advances past its `source_version`, appends `ThreadChanged` (or `ThreadsClosed` for `party.closed`) and wakes the asker:

1. `Questions_ask` from an agent session writes the thread's `agent_thread_cursors` row with `woken_through` 0.
2. For an answer or a reply whose `party` is the thread's other party, at position n in the thread, with n above `woken_through`, the tenant queues the session one turn through the path of `Turns_send`, behind its running turn (Q7). The turn holds every message after `woken_through` up to n, and the transaction sets `woken_through` to n.

The cursor is the delivery's identity. It comes from the thread and not from a `webhook-id` or a turn row, so a redelivery, a cleaned turn queue or a replaced receiver wakes nothing twice (Q4). It goes with the session's archive, after which the session takes no turn. Tumpel builds no questions-specific outbound webhook.

### Recall work

Each row is a change to recall's published contract. Recall designs how it builds each one.

| # | Product change | Work in recall |
| - | -------------- | -------------- |
| RW1 | 1 | Accept `target` on a question; filter by `party`, `box`, `about`, `target` and `state` before paging; read state per party |
| RW2 | 2 | Accept a question without `session_id` |
| RW3 | 3 | `POST /v2/inbox/{id}/withdraw`: Open to Withdrawn, final; refuse an answer or a reply to a withdrawn thread |
| RW4 | 4 | `kind: "answer"` and `kind: "reply"` with `question_id`; one answer per question; a repeated `idempotency_key` answers the existing answer |
| RW5 | 5 | `reply.posted`, one signed delivery per reply after the answer; a redelivery keeps `webhook-id` and body with a fresh, signed timestamp. Recall retries each delivery with exponential backoff and stops hard after 10 attempts (Storage rule 4) |
| RW6 | 6 | No expiry or eviction for an Open thread; 30 days after the last message for a closed one |
| RW7 | 1, 3, 4 | P25a's party authorization and the questions credential, with `party` and `author` per message; `state`, `closedAt`, `about` and `version`, a counter recall bumps on every change, on a thread |
| RW8 | Q8 | `close-party`: one write that withdraws every thread to or from a party open at `before`, and one `party.closed` delivery. Recall accepts one keyed answer on a thread `close-party` withdrew, only on the questions credential, and the thread then reads Answered. Tumpel posts one only for a binding committed before the cutoff (P19), so the bound set is fixed at the cutoff and never sent |
| RW9 | T3 | `question.posted` and `question.withdrawn` deliveries, retried as in RW5 |

RW7 to RW9 make explicit what changes 1 to 6, Q8 and T3 already require. They add no product behaviour.

## Problems

The new codes join `ProblemCode`. Every refusal names the rule in words in `detail` and the fix in `fix` ([Errors](https://github.com/tumpel/control-plane/blob/main/rules/errors.md) rule 7).

| Code | Status | When |
| ---- | ------ | ---- |
| `DriverSeatRequired` | 403 | A Driver action from a caller without the seat, or from a turn token (P7). `detail` names the holder |
| `InvalidTransition` | 409 | The state table does not list the transition (S6) |
| `ItemDone` | 409 | A transition, edit or transfer of a Done item (S7) |
| `InheritedMembership` | 409 | Removing an item held through an ancestor (W3). `detail` names it |
| `ProjectArchived` | 409 | Adding to or removing from an archived project (W4) |
| `QuestionNotOpen` | 409 | Answering, replying, deciding or withdrawing on a thread whose state forbids it. `detail` names the state |
| `DecisionBound` | 409 | Decide with text other than the bound text (D10). `detail` holds it |
| `BriefTooLarge` | 413 | A brief over the limit after it drops Choice notes (N5) |
| `RecallUnavailable` | 503 | Recall answered 503 or a status P26a does not map. It carries recall's `Retry-After` when recall sent one |

Existing codes cover the rest: `Forbidden` for every other actor rule (P9), `InvalidRequest` for shape and parent rules, `NotFound`, and `Conflict` for a stale `itemVersion`.

## Deferred to implementation

The implementing issues settle these points from the round 3 ruling. Each names its area.

1. Ruling 5 (partial), control plane: how `Members_remove` orders its `party_closures` row against a concurrent central membership change.
2. Ruling 7, control plane: the wake turn's body bound. Past the `Prompt` limit, the turn names the message ids and tells the agent to read the thread.
3. Ruling 8, control plane: when no `agent_thread_cursors` row exists, the receiver creates it from the thread's verified question party, if that party is a session of the tenant.
4. Ruling 9 (partial), control plane: refreshing the `open_questions` row on `Questions_get`.
5. Ruling 11, control plane: Finish checks `decision_answers` before it posts. A lost response retried more than 30 days after the answer fails fast with `QuestionNotOpen`.
6. Ruling 12, control plane: the serialised bind transaction re-reads `decision_bindings` and, on finding a row, continues at P19 step 1.
7. Ruling 14, control plane: the GitHub resolver's version scheme, such as a generation reserved before the fetch.
8. Ruling 16 (partial), control plane: the ingress limiter's parameters for the recall receiver.

## Control-plane storage and events

### Tables

P32: Numbered migrations in `migrations/tenant` add these tables to the tenant database ([Data modeling](https://github.com/tumpel/control-plane/blob/main/rules/data-modeling.md)). Every column is `NOT NULL`. Each kind of record gets its own table, and a state that would need a null gets its own table instead. A party is stored as its P4 URI, which is a stable id for a member, a session, a chat agent and the seat alike. Mutable rows carry `updated_at` and take a conditional update on it (rule 9).

| Table | Columns beyond timestamps | Integrity |
| ----- | ------------------------- | --------- |
| `items` | `item_id`, `title`, `state`, `item_version`, `last_movement_at` | `CHECK (state IN ('Open','Blocked','DoneMet','DoneDropped'))` |
| `tasks` | `item_id`, `definition_of_done`, `parent_item_id` | PK and FK to `items`. A trigger refuses a `parent_item_id` that is not in `stories` or `epics` (S1) |
| `stories` | `item_id`, `outcome` | PK and FK to `items` |
| `epics` | `item_id`, `end_condition`, `review_at` | PK and FK to `items` |
| `stories_under_epics` | `story_item_id`, `epic_item_id` | PK on the story. No row means a top-level story |
| `item_state_reasons` | `item_id`, `reason` | PK and FK. A trigger keeps a row present exactly while the state is `Blocked` or `DoneDropped` |
| `item_member_owners` | `item_id`, `principal_id` | PK on the item. FK to `tasks` or `epics` through a trigger |
| `item_session_owners` | `item_id`, `session_id` | PK on the item, FK to `sessions`. A trigger refuses a row when `item_member_owners` holds the item (S2) |
| `story_foremen` | `item_id`, `session_id` | PK and FK to `stories`, FK to `sessions` |
| `projects` | `project_id`, `name`, `starts_at`, `ends_at`, `state` | `CHECK (state IN ('Open','Archived'))`, `CHECK (ends_at >= starts_at)` |
| `project_items` | `project_id`, `item_id` | Junction of ids, PK on both (rule 7). Direct members only |
| `item_references` | `reference_id`, `item_id`, `type`, `target_id`, `created_by` | `reference_id` is the UUID v5 of P23, so a repeat insert conflicts. `UNIQUE (item_id, type, target_id)` |
| `reference_targets` | `target_id`, `uri` | `target_id` is the UUID v5 of the URI (rule 8) |
| `issue_targets` | `target_id`, `repository`, `number`, `state`, `source_updated_at`, `read_at` | PK and FK to `reference_targets`. `CHECK (state IN ('Open','Completed','NotPlanned'))`. `UNIQUE (repository, number)` |
| `pull_request_targets` | `target_id`, `repository`, `number`, `state`, `review`, `reviews_key`, `reviews_digest`, `reviews_size`, `reviewer_count`, `source_updated_at`, `source_review_id`, `read_at` | PK and FK to `reference_targets`. `CHECK (state IN ('Draft','Open','Merged','Closed'))`, `CHECK (review IN ('None','ChangesRequested','Approved'))`. `UNIQUE (repository, number)` |
| `item_targets` | `target_id`, `item_id` | PK and FK to `reference_targets`, FK to `items` |
| `file_targets`, `doc_targets` | `target_id` | PK and FK to `reference_targets` |
| `unreadable_targets` | `target_id`, `since` | PK and FK. A row means Unknown (R3); the typed row keeps the last known state |
| `item_timelines` | `item_id`, `entry_count` | PK and FK to `items`. Each entry takes the next number |
| `notes` | `note_id`, `item_id`, `seq`, `kind`, `author_uri`, `body_key`, `body_digest`, `body_size` | PK on the note, `UNIQUE (item_id, seq)`, `CHECK (kind IN ('Supervisor','Choice','Decision'))` |
| `item_transitions`, `item_edits`, `item_assignments`, `reference_changes` | Each `TimelineEntry` variant's ids, with `item_id`, `seq`, and the key, digest and size of any text body | `UNIQUE (item_id, seq)`. A value that can be absent, such as a transition's reason or the previous owner, has its own table (rule 3) |
| `driver_grants` | `driver_grant_id` | PK |
| `driver_grant_members` | `driver_grant_id`, `principal_id` | PK on the grant, `UNIQUE (principal_id)` |
| `driver_grant_chat_agents` | `driver_grant_id`, `grant_id`, `expires_at` | PK on the grant, `UNIQUE (grant_id)` |
| `driver_seat` | `seat`, `driver_grant_id`, `since` | `seat INTEGER PRIMARY KEY CHECK (seat = 1)`: one row per tenant (D1). FK to `driver_grants` |
| `decision_bindings` | `question_id`, `decision_id`, `author_uri`, `asker_uri`, `item_id`, `asked_at`, `text_key`, `text_digest`, `text_size` | PK on the question (D10), `UNIQUE (decision_id)`. Complete once `decision_answers` holds the question and `notes` holds the `decision_id` |
| `decision_answers` | `question_id`, `answer_message_id` | PK and FK to `decision_bindings` |
| `seat_withdrawals` | `question_id` | PK (P27) |
| `open_questions` | `question_id`, `item_id`, `sender_uri`, `target_uri`, `asked_at`, `source_version` | PK. Open questions about a tenant item, ids and times only, written only from verified deliveries (P31) |
| `party_closures` | `party_uri`, `joined_at`, `requested_at` | PK on `party_uri` and `joined_at`, the membership instance, so a member who rejoins starts clean and a resume matches only the same removal. `requested_at` is the cutoff. Reads leave out the party's open questions asked before it |
| `agent_thread_cursors` | `question_id`, `session_id`, `woken_through` | PK, FK to `sessions` (P31) |
| `recall_receivers` | `receiver`, `recall_account`, `recall_webhook_id`, `sealed_secret` | `receiver INTEGER PRIMARY KEY CHECK (receiver = 1)`: one per tenant. The secret is sealed with the tenant data keys and `SECRETS_KEK`, like a connector credential ([RFC: Connectors D5](RFC-TUM-Connectors.md#data-and-credentials)) |

`title` (200), `definition_of_done`, `outcome`, `end_condition` (4,000) and `reason` (1,000) are bounded text read with every item. Their migration carries `-- bulk-data-reviewed: bounded item text, read on every card`.

P33: Each write caps what it stores, so every item keeps a fixed, small number of rows ([Storage](https://github.com/tumpel/control-plane/blob/main/rules/storage.md) rules 2 and 5): 100 references per item and 200 direct items per project. Read state lives in recall, per party (P26). A write past a cap answers 422 `InvalidRequest`, naming the cap.

P34: A timeline entry commits as its row. One tenant transaction takes the item's next `seq` from `item_timelines`, inserts the entry row and appends the entry's event, so appends are linearizable by construction and no R2 object is ever shared or rewritten. Each row is metadata only: ids, `seq`, and the key, digest and size of its body, like the existing `events` table (tenant migration 0069). Every text is an immutable R2 body, content-addressed at `tenants/<tenantId>/bodies/<sha256>` and written before the row that names it: a note, a Decision text, an edited value, and the timeline copy of a reason. Two writers of one body write the same bytes, and a body no row names is never read. The item's current bounded text (`title`, statements, current `reason`) stays in SQL under the `bulk-data-reviewed` comment above. Decide's note takes the `decisionId` as `note_id`, so a replay inserts nothing. A scenario test asserts each path's rows written (Storage rule 3): an append writes 2, a transition 4, a Decide 4.

P34a: Timeline rows are a named exception to [Storage](https://github.com/tumpel/control-plane/blob/main/rules/storage.md) rule 2 and ADR-010, pending owner sign-off. Rows written stay bounded per write, but rows per item are not, because notes are append-only (N1). The exception covers only metadata-only timeline rows with all text in R2.

P35: `Items_listTimeline` reads the item's entries by `seq` descending, 100 a page, filtered in the query, and fetches the page's note bodies from R2. The brief reads the item's notes and its ancestors' Supervisor and Decision notes, at most three items (S1).

### Derived on read

P36: Tumpel stores no rollup, no stall, no badge and no count (S13). Each read derives them in one query per page: a recursive CTE over `tasks.parent_item_id` and `stories_under_epics` finds descendants and a project's content, and aggregates over them. Nothing is stored, so nothing goes stale and nothing invalidates. A client re-reads when an event says the inputs changed (P44).

| Value | Inputs |
| ----- | ------ |
| Rollup (S11, W5) | `items.state` over the descendant or content tasks |
| Last movement | `MAX(last_movement_at)` over the item and its descendants. Every movement sets `last_movement_at` on the item it touches, in the write's transaction |
| Needs an owner or a director | The owner tables, `story_foremen` and the foreman session's subscription state |
| Open questions, waiting on a question | `open_questions` joined to the item's or project's full descendant set in the same query, leaving out closed parties. One output row per card: the count, and for its owner's questions the oldest one's id and time. Exact as of the last applied delivery, for an epic of any size |
| Reference rollup, waiting on | `item_references` joined to the typed target tables and `items`. `pull_request_targets.review` holds the reviews' result, so no read opens the manifest |
| Lane counters (W7) | The cards of the page at the board's level |

P37: The stall rule changes with time alone, so a read also answers when the next row of T1 starts to hold. `ItemCard` gains `nextStall: NextStall`, a union of `NoNextStall` and `StallAt { at: offsetDateTime; reason }`, computed from the oldest open owner question plus 60 minutes, the review date and the last movement plus 60 minutes. A client sets one local timer for the earliest `at` it shows and re-renders then. The control plane runs no timer for it, and T3 holds for an open view (P45). This is an additive response field.

### Reference resolution

P38: Two resolvers exist. An item target resolves from `items` in the same query. A GitHub target resolves through the tenant's GitHub App installation: `References_add` reads it once with an installation token and writes the typed target row. Later changes arrive as GitHub webhook deliveries through the existing signed GitHub adapter, so tumpel never polls GitHub (Architecture rule 4).

1. `APP_EVENTS` gains `issues` and `pull_request_review`. `pull_request` is already in it ([RFC: Triggers D8](RFC-TUM-Triggers.md#the-github-source)). This is a manifest change for each existing stage's operator.
2. The adapter verifies the delivery, finds the tenant through `tenantOfInstallation` and sends the target id to that tenant through one new Tenant API operation, `referenceTargetChanged`. The tenant finds the target with one lookup on `UNIQUE (repository, number)` and answers at once when it holds none.
3. For a held target, the adapter reads the issue or pull request, and for a pull request its reviews, from GitHub with an installation token. That read is authoritative, and the payload's snapshot is not used. The tenant writes the typed row in a conditional update on its version, so an older read never replaces a newer one, whatever order deliveries and redeliveries arrive in. Its version is the pair of the pull request's `updated_at` and the newest review id, which GitHub assigns in order. It writes the reviewer states, each reviewer's latest review, to the content-addressed manifest `tenants/<tenantId>/targets/<targetId>/reviews/<sha256>.json`, and publishes key, digest, size, `reviewer_count` and `review` with the row in one update that applies only when the version is newer. An older observation never publishes over a newer one. It appends one `ReferenceTargetChanged` per delivery.
4. `installation` deleted or suspended, and `installation_repositories` removed, mark the affected targets Unknown with their last state kept (R3).

GitHub sends each delivery once. A delivery that fails leaves the stored state until the next delivery for that target or a redelivery from the App's settings. The board shows the stored state with its `read_at`. An installation token read that fails fails the delivery, and the row keeps its state.

### Events

P39: The layer appends to the tenant's existing event log in the transaction that changes the state, and reaches clients through the existing paths only: `Events_list` and its stream, webhook endpoints, Web Push and subscriptions ([RFC: Events](RFC-TUM-Events.md)). Each event is one model in `TenantEvent` with ids and the fact that changed (RFC: Events D1). When the actor is a session, the append also writes `event_sessions`, so a foreman's crew filter matches its crew's work ([RFC: Foreman D10](RFC-TUM-Foreman.md#delivery)).

| Event | Appended when | Payload beyond the envelope |
| ----- | ------------- | --------------------------- |
| `ItemCreated` | `Items_create` | `itemId` |
| `ItemEdited` | `Items_patch` | `itemId`, `itemVersion` |
| `ItemTransitioned` | `Items_transition` | `itemId`, `state` |
| `ItemAssigned` | `Items_assign`, `Items_startAgent` | `itemId` |
| `NoteAppended` | `Notes_append`, Decide's note | `itemId`, `noteId`, `kind` |
| `ReferenceChanged` | `References_add`, `References_remove` | `itemId`, `referenceId` |
| `ReferenceTargetChanged` | `referenceTargetChanged`, one per delivery | `targetId` |
| `ProjectChanged` | Create, archive, add, remove | `projectId` |
| `DriverSeatMoved` | A transfer or a D4 move | `driverGrantId` |
| `DriverGrantChanged` | `DriverGrants_create`, `_delete` | `driverGrantId` |
| `ThreadChanged` | A verified recall delivery for one thread, and only that (P31) | `questionId` |
| `ThreadsClosed` | A verified `party.closed` delivery | `partyUri` |
| `DecisionChanged` | Decide binds or records its answer | `questionId` |

An outside receiver gets every event above through a webhook endpoint, and a Driver's phone gets `ThreadChanged` and `DecisionChanged` through Web Push.

P40: Seat moves and Q8 withdrawals follow from existing calls. `Members_remove` and `OAuthGrants_revoke` gain a Tenant API call, `principalLeft` and `chatAgentGrantRevoked`, that moves the seat (D4). Every call that can move the seat, `DriverGrants_delete` included, carries the tenant's Owners in join order from the central database. The seat transaction applies D4's order: the earliest-joined Owner who already holds a Driver grant takes the seat, and only when no Owner holds one does the earliest-joined Owner get a grant and the seat, both in that transaction. Withdrawal on departure (Q8, story 15): `Members_remove` runs its central refusals (`LastOwner`) first. It and the operation that archives a session then commit a `party_closures` row in the tenant before any other step, and send one `close-party` (P26) with that row's cutoff. A binding committed before the cutoff stays finishable (RW8). A failed call fails the operation. `Members_remove` on a principal with a `party_closures` row resends `close-party` and answers as the first call did, so a repeat after a failure or a lost response resumes instead of answering `NotFound`. `close-party` is idempotent. A chat agent's grant expiry is a known deadline: when the seat moves to a chat agent, the tenant Durable Object sets its alarm for `expires_at`, and the alarm moves the seat. A deadline set by the write that creates it is the pattern of `SessionTimer`, with no scan.

### Agent writes

P41: A turn token ([RFC: Foreman D8](RFC-TUM-Foreman.md#origin)) makes the caller `TurnOrigin`, and the session acts as itself: its URI is the actor, the timeline entry records the `turnId`, and `event_sessions` records the session. It gets the agent rows of each table (create under an item it owns or directs, owner and foreman rights, N3 for owners, Q5 and Q6) and never the member rows of its principal: a turn token on `Projects_create`, a Supervisor note on another's item or a reference on an item it neither owns nor directs answers 403 `Forbidden`. A Driver action answers `DriverSeatRequired` (P7). `ChatAgentOrigin` acts with its member's role for member rows and holds the seat only through its own grant. Every check reads `PrincipalRole` from the Tenant API request and the owner tables in the write's transaction.

## Dashboard rendering

[Project-management views](pm-layer-ux.md) is the source for every view. Its [phone-first rules](pm-layer-ux.md#phone-first) (P1 to P5 there, made explicit in [#10](https://github.com/tumpel/.github/pull/10)) bind every dashboard PR. This section says what each view reads and how it stays live.

P42: The phone layout is the base. The board, the drill-down, the decision queue and every Driver action are built at 360 x 800 and 390 x 844 first. The 640 px breakpoint of the views doc only widens: lanes sit side by side, the drill-down gains its side column, and the tab bar moves to the top bar. A control exists once and renders at both widths, so no Driver action, and no other action, exists only on a desktop. A view takes its height from `dvh`, the viewport meta sets `interactive-widget=resizes-content`, and each composer and form sits in the resized viewport, so the focused field and its primary action stay above the keyboard.

P43: Each view reads only the operations below, through the generated `@tumpel/api` client and TanStack Query, one query key per operation and input.

| View | Reads | Writes |
| ---- | ----- | ------ |
| Board | `Projects_list?level`, then `Items_list?projectId&level` per lane as the lane enters the viewport; the header chip from `DriverSeat_get` | `Projects_create`, `Projects_archive`, `Projects_addItems` (Add work), `Projects_removeItem` |
| Drill-down | `Items_get` (header, links, memberships, breadcrumb), `Items_list?parentItemId` page by page for child rows, `Items_listTimeline` page by page | `Items_transition`, `Items_assign`, `Items_patch`, `Notes_append`, `References_add`, `References_remove`, `Projects_addItems`, `Questions_ask` |
| Add work, Add reference | `Items_list?q`, `References_searchTargets` | As above |
| Inbox | `Questions_list?box`, then `Questions_get` | `Questions_markRead` for the sender or target, `Questions_answer`, `Questions_reply`, `Questions_withdraw`, and `Decisions_decide` for the seat holder on a thread to the seat |
| Decision queue | `Decisions_list` | `Decisions_decide`, `Questions_reply`, `Items_assign` |
| Transfer seat | `DriverGrants_list` | `DriverSeat_transfer` |

A refusal shows its `Problem` per [the dashboard error pattern](dashboard.md#errors-and-signed-out-state). A `DriverSeatRequired` refusal also re-reads the seat, so the chip names the new holder.

P44: The dashboard holds one event stream per tenant ([RFC: Events D3](RFC-TUM-Events.md#reading-the-log), slice D1) and invalidates every mounted read that derives from the change. A movement, a question or a reference on one item changes its ancestors' stalls, badges and rollups and every lane counter, so the item reads move together. It never reads on a timer.

| Event | Invalidates |
| ----- | ----------- |
| `ItemCreated`, `ItemEdited`, `ItemTransitioned`, `ItemAssigned`, `NoteAppended`, `ReferenceChanged`, `ReferenceTargetChanged`, `ProjectChanged` | Every mounted `Items_get`, `Items_list` and `Projects_list`, and `Decisions_list`. `ItemEdited`, `ItemTransitioned`, `ItemAssigned`, `NoteAppended` and `ReferenceChanged` also invalidate that item's `Items_listTimeline` (P21) |
| `ThreadChanged`, `ThreadsClosed` | Every mounted `Items_get`, `Items_list`, `Projects_list`, `Questions_list` and `Decisions_list`, and each mounted `Questions_get` |
| `DecisionChanged` | `Decisions_list`, that `Questions_get`, and every mounted `Items_get` and `Items_listTimeline` |
| `SubscriptionPaused`, `SubscriptionEnded`, `SubscriptionResumed`, `SessionArchived` | Every mounted `Items_get`, `Items_list` and `Decisions_list` (needs a director and the queue, S4) |
| `DriverSeatMoved`, `DriverGrantChanged` | `DriverSeat_get`, `Decisions_list`, `DriverGrants_list`, and every mounted `Questions_list` and `Questions_get`, because the seat's threads change readers |

The dashboard's own `Questions_markRead` invalidates `Questions_list` when it returns, since read state changes no shared view.

`SubscriptionResumed`, with `subscriptionId` and `sessionId`, joins the catalogue of [RFC: Foreman D15](RFC-TUM-Foreman.md#events) as an additive event appended by `Subscriptions_resume`, because a resume clears needs a director.

Invalidations within one second fold into one read per query. Only mounted queries read again, so a phone reads the lanes in view.

P45: A stall badge appears with no event. The view sets one timer for the earliest `nextStall.at` among the cards it shows (P37) and invalidates those queries when it fires. A lost stream reconnects from its last `eventId`, the existing cursor, with exponential backoff from 1 s and a hard stop after 10 retries ([Storage](https://github.com/tumpel/control-plane/blob/main/rules/storage.md) rule 4). After the stop, the view shows the error pattern with Try again, which starts a new run from the same cursor. On `EventCursorExpired`, the dashboard first calls `Events_list` with no `afterEventId` and `waitSeconds` 0 to take the current `lastEventId`, then reloads every mounted query, then streams from that cursor, so a change that lands during the reload replays.

### Acceptance criteria

Every dashboard PR for this layer meets these, checked by the reviewer on the attached screenshots:

1. No horizontal scroll at 360 and 390 wide (phone rule P1).
2. Every tap target at least 44 x 44 px (P2).
3. Every form and composer usable with the keyboard open (P3).
4. No Driver action only on a desktop (P4).
5. Screenshots at 390 x 844 and 360 x 800 for each screen and state the PR touches (P5).
6. Each view reads only the operations of P43 and stays live through P44 and P45, with no timer read.

## FAQ

### What stops a withdrawal racing Decide?

Every seat question and its withdrawal pass through tumpel, so the binding and the withdrawal commit in one Durable Object and the first wins (P27).

### Why is an answer a post with `kind` and not its own endpoint?

Recall already posts every message on one route with `kind`. An answer differs only in its uniqueness rule (P26).

### Where does a note live?

Its row in tenant SQL is the commit, and its text is an immutable R2 body the row names (P34).

### How does a stall badge appear when nothing happens?

Each read says when the next stall starts, and the open view re-reads at that moment (P37, P45).

### Why no operation for the projects that hold an item?

`Items_get` returns them with their ancestors, and API rule 2 forbids a second read of the same data (P13).

### Can an agent session decide?

No. A Driver action with a turn token answers `DriverSeatRequired` (P7).

### What does tumpel keep of a thread?

Ids and times: bindings, the open-question index and each agent's wake cursor. The text stays in recall (P31, P32).

## Appendix of terms

| Term | Meaning |
| ---- | ------- |
| Envelope | The JSON shape of every question, answer and reply |
| Binding | The text and author a Decide fixes before it writes |
| Wake cursor | The last message of a thread that woke its asking session (P31) |
| Driver action | A write that only the seat allows the caller to make (P7) |
| Receiver | Tumpel's endpoint for recall's deliveries |
