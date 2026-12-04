# Project-management layer: technical spec

| Field   | Value |
| ------- | ----- |
| Status  | Proposed |
| Scope   | The protocol: TypeSpec models, operations and problems for the spine, projects, the Driver seat, notes, briefs and references; the question and answer protocol with recall; role grants at the API and MCP boundary. Control-plane storage, events and dashboard rendering |
| Related | [Product behaviour](pm-layer-product.md), [Project-management views](pm-layer-ux.md), [RFC: Events](RFC-TUM-Events.md), [RFC: Foreman](RFC-TUM-Foreman.md), [RFC: Triggers](RFC-TUM-Triggers.md), [RFC: Connectors](RFC-TUM-Connectors.md), [RFC: Tenant API](RFC-TUM-TenantApi.md) |

Storage follows [ADR-010](https://github.com/tumpel/control-plane/blob/main/doc/adr/010-bulk-data-out-of-the-database.md). The database holds metadata only, and bulk data lives in R2.

## Summary

The layer is one set of TypeSpec operations in tumpel/protocol. The dashboard and the MCP server call them, and no client has an operation of its own. Every product rule is checked in the tenant Durable Object, in the transaction that commits the write, so a refusal reads the same on every surface.

Items, projects, references and the Driver seat live in the tenant database, and each item's notes and timeline live in R2. Questions, answers and replies live in recall. Tumpel posts and reads them through recall's inbox, receives `answer.posted` and a new `reply.posted` as signed Standard Webhooks deliveries, and wakes an asking session through the existing queued-turn path. Decide commits a seat-checked binding in tumpel, then holds the thread in recall before it writes either half, so neither a race nor a direct withdrawal can split a decision.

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

P16: `Decisions_list` answers open entries in D7 order and the decisions of the last 7 days, newest first (D13). Every caller reads it, and the read carries the seat so a reader without it sees the holder (D14).

P17: `Questions_answer` on a thread that targets the Driver seat answers 403 `Forbidden` with the fix "Answer it with Decide" (Q6). `DriverSeat_transfer` names the destination's Driver grant. A grant that does not exist answers 404 `NotFound`. The holder or any Owner calls it (D3).

P18: The candidate list is the list of Driver grants, so `DriverGrants_list` serves it, readable by the holder and every Owner. Everyone else gets 403 `Forbidden`. An agent session holds no grant, so `DriverGrants_create` refuses a `SessionActor` holder by type (D2).

P19: `Decisions_decide` is one `PUT` on the question. The same text repeated by anyone with the seat returns the same `Decision`, so the operation is idempotent by content. Every step runs only after the seat check of P7, and each is safe to repeat:

1. Resolve the binding. The tenant Durable Object reads the question's binding first. With the same text, Decide skips to step 4 whatever the thread's state, so a replay or Finish deciding on an Answered thread completes. With other text, it answers 409 `DecisionBound` with the bound text in `detail` (D10).
2. Bind. With no binding, Decide reads the thread from recall. It must target the Driver seat, be about an item and read Open, or it answers 409 `QuestionNotOpen`. The tenant Durable Object then writes the binding (text, author, a `decisionId`) and checks the seat in the same transaction. That transaction is the commit point: it is ordered against `DriverSeat_transfer` and against `Questions_withdraw`, which refuses a bound question, because both run in the same Durable Object.
3. Hold. Decide sends `hold` to recall with the `decisionId` (P27). A withdrawal that reached recall before the hold makes recall refuse it. Decide then deletes the binding with a conditional delete on its `decisionId` and answers 409 `QuestionNotOpen`. A hold therefore always names a durable binding, and a Decide that fails P7 or step 2 never reaches recall.
4. Write the missing halves. The answer goes to recall from the binding's author (P26). The Decision note gets a deterministic `noteId`, a UUID v5 of the question id ([Data modeling](https://github.com/tumpel/control-plane/blob/main/rules/data-modeling.md) rule 8), so a repeat inserts nothing. Once both halves exist, Decide sends `release` with the `decisionId`.

P20: From the commit point on, the seat holder of the moment finishes the decision with the bound text, and a transfer refuses only a Decide that had not bound (D3, D10). A failed step 3 or 4 fails the call. The entry keeps its place and reads Deciding with the half that exists (D11, story 14), and recall keeps the thread held until `release`. A `release` that fails after both halves exist leaves the entry out of the queue, and any repeat of Decide with the bound text sends it again.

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
  "sender": "https://dash.example/t/ten_1/sessions/ses_8",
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

`about` replaces nothing in recall: recall's existing `subject` stays the message's title line, and the envelope uses `about` to keep the two apart. Tumpel sets `sender` from the authenticated caller through P4 (Q3) and never sends `session_id`.

P25a: Envelope URIs are labels. Recall authorizes each mutation against a verified party in the tenant's recall scope, and never against a label in the body:

1. Tumpel's recall connector credential is the verified authority for the tenant's URI prefix, `https://<dashboard>/t/<tenantId>/`. Recall accepts a party under that prefix only on that credential. Any other credential, such as an agent's own recall token, is verified as the one party it was issued to.
2. Recall allows an answer only from the question's target, a withdrawal only from its sender, a reply only from its sender or target, and `hold` and `release` only from the authority of a Driver seat target. The rules hold for tumpel and for a direct call to recall alike.
3. Recall records the verified party on each message. Tumpel queues an agent turn only for a message whose verified party is the thread's other party (P31).

### Wire format

P26: Tumpel reaches recall's inbox with the access token of the tenant's recall connector ([RFC: Connectors](RFC-TUM-Connectors.md)). Each tumpel operation is one recall call, and every filter runs in recall's query before it pages:

| Tumpel operation | Recall call | Recall answers |
| ---------------- | ----------- | -------------- |
| `Questions_ask` | `POST /v2/inbox` with `kind: "question"`, `sender`, `target`, `about`, `body` | The envelope |
| `Questions_answer`, Decide step 4 | `POST /v2/inbox` with `kind: "answer"`, `question_id`, `sender`, `target`, `body` | The envelope. A repeat with the same `sender` and `body` answers the existing answer. Any other second answer is 409. Withdrawn is 409 |
| `Questions_reply` | `POST /v2/inbox` with `kind: "reply"`, `question_id`, `sender`, `target`, `body` | The envelope. Withdrawn is 409. A reply before the answer is accepted (D12) |
| `Questions_withdraw` | `POST /v2/inbox/{id}/withdraw` with `sender` | The thread. Held or answered is 409 |
| Decide step 3 | `POST /v2/inbox/{id}/hold` with `decision_id` | The thread. A repeat with the same id succeeds. Withdrawn is 409 |
| Decide step 4 | `POST /v2/inbox/{id}/release` with `decision_id` | The thread. A repeat succeeds |
| `Questions_get` | `GET /v2/inbox/{id}` | The question, its answer, its replies oldest first, `state` (`Open`, `Answered`, `Withdrawn`), `held` and `closedAt` |
| `Questions_list` | `GET /v2/inbox?kind=question&party=<uri>&box=<to-me\|from-me\|answered>&about=<uri>&target=<uri>` | Thread summaries with `unread` for the first `party`, oldest first, 100 a page. `party` repeats for the reader and, while the reader holds it, the seat |
| `Questions_markRead` | `POST /v2/inbox/{id}/read` with `party` | Nothing. Read state is per party in recall |
| `Decisions_list` | `GET /v2/inbox?kind=question&target=<seat uri>&state=Open` and `&closedSince=<7 days>` | Thread summaries |
| Every `Items_list`, `Items_get` and `Projects_list` page | `POST /v2/inbox/summaries` with up to 1,000 `about` URIs | One row per subject: open question count (Open and unanswered held threads) and, per sender, the oldest open question's time |
| `principalLeft`, `SessionArchived` (P40) | `POST /v2/inbox/withdraw-party` with `party` | The count withdrawn. It withdraws every open, unheld question to or from the party, with or without `about`, in one bounded call |

An answer and a reply are both posts with `question_id`. `kind` alone decides which one a post is, and `reply_to` stays for plain messages. That is the answer and reply wire format the #9 ruling deferred. Tumpel checks Q6, Q8 and G2 before it posts, and recall checks P25a on every call.

P26a: A recall refusal reaches the caller as that refusal, through the connector's existing failure path: a missing or expired recall credential answers `NoCredential` or `CredentialExpired`, each 409 of the table answers its problem code, and any other recall status answers 503 `RecallUnavailable` with recall's status and message in `detail`. The control plane never retries a recall call. A client retries only an operation safe to repeat (every read, `Questions_answer`, `Questions_withdraw`, `Questions_markRead`, `Decisions_decide`), with exponential backoff and a hard stop after 10 retries ([Storage](https://github.com/tumpel/control-plane/blob/main/rules/storage.md) rule 4). A timed-out `Questions_ask` or `Questions_reply` may have posted, so its `fix` tells the caller to read the thread before posting again.

P27: A held thread blocks a direct withdrawal. `hold` marks an Open thread held under one `decisionId`, and recall refuses `withdraw` on a held thread whoever sends it. The thread stays held through its answer until `release`. Only Decide holds, only on a thread that targets the Driver seat, and only after its binding commits (P19). A withdrawal that reaches recall first moves the thread to Withdrawn, the hold gets 409, and Decide removes its binding and answers `QuestionNotOpen` (Q8).

P28: Recall keeps an open or held thread with no expiry and no eviction (recall change 6). It keeps an answered or withdrawn thread that is not held for 30 days after its last message, or after its `release` when that comes later, and marking it read never evicts it. A Deciding entry therefore keeps its thread and its place until the decision completes. After that, `Questions_get` answers 404 `NotFound`. The Decision note keeps the decision on the item for good, and the 7-day decision history (D13) falls inside the 30 days.

### Deliveries

P29: Recall sends four events on one webhook registration, each signed per [Standard Webhooks](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md): headers `webhook-id`, `webhook-timestamp` and `webhook-signature` (`v1,` and the base64 HMAC-SHA256 of `<webhook-id>.<webhook-timestamp>.<body>` under the `whsec_` secret).

| Event | Sent when | Body |
| ----- | --------- | ---- |
| `answer.posted` | Once per answer | `{ "type": "answer.posted", "timestamp", "data": { "questionId", "answerId" } }` |
| `reply.posted` | Once per reply posted after the answer, each with its own `webhook-id` | `{ "type": "reply.posted", "timestamp", "data": { "questionId", "replyId" } }` |
| `question.posted` | Once per question, also one posted straight to recall | `{ "type": "question.posted", "timestamp", "data": { "questionId" } }` |
| `question.withdrawn` | Once per withdrawal, also one sent straight to recall | `{ "type": "question.withdrawn", "timestamp", "data": { "questionId" } }` |

A payload carries ids only, as tumpel's own events do ([RFC: Events D1](RFC-TUM-Events.md#event-catalogue)). The receiver reads the thread for the rest. A redelivery keeps the original `webhook-id` and body and carries a fresh `webhook-timestamp`, signed again, so it passes the timestamp check anywhere in recall's 30-day redelivery window.

P30: Tumpel's receiver is `POST /recall/webhook/{tenantId}/{connectorId}` on the API Worker, outside `/v1`, beside the GitHub webhook. `signedWebhook` admits it with the GitHub route, so it shares `WEBHOOK_RATE` and its per-minute limit. The receiver follows the recall connector's lifecycle:

1. The step that commits the recall connector's credential also registers the receiver with `POST /v2/webhooks` and the four events, and commits the returned secret in `recall_receivers` (P32) before it answers. `Questions_ask` answers 409 `NoCredential` until that row exists.
2. Recall returns the secret once. When the registration's answer is lost, the next setup lists `GET /v2/webhooks`, deletes the registration for this receiver URL that has no committed secret, and registers again. The receiver refuses every delivery for a connector with no committed secret, so tumpel never acts on a delivery it cannot verify.
3. `Connectors_delete` and `Connectors_clearCredential` delete the registration with `DELETE /v2/webhooks/{id}`. A replacement connector has its own id, URL and registration.

P31: The Worker reads only the receiver's sealed secret through the Tenant API, verifies the signature and refuses a `webhook-timestamp` more than 5 minutes from now with 400, before it passes any of the delivery to the tenant. The tenant reads the thread and appends `ThreadChanged` (P39). For `answer.posted` and `reply.posted`, when the asker is an agent session of the tenant and the message's verified party is the other party (P25a), it queues the session one turn through the path of `Turns_send`, behind its running turn (Q7). The queued turn carries the delivery's identity, the connector id and `webhook-id`, under a unique constraint, committed with the turn and its event, so a redelivery queues nothing (Q4). A repeated `ThreadChanged` only makes a client read again. The turn's prompt names the thread URI, the `about` item and the new message. Tumpel builds no Q&A-specific outbound webhook. The layer's tenant events reach outside receivers through the existing webhook endpoints ([RFC: Events D7](RFC-TUM-Events.md#webhooks)), defined in part 2.

### Recall work

Each row is a change to recall's published contract. Recall designs how it builds each one.

| # | Product change | Work in recall |
| - | -------------- | -------------- |
| RW1 | 1 | Accept `target` on a question, store it as a label, and filter the inbox read by `party`, `box`, `about`, `target` and `state` before paging; `POST /v2/inbox/summaries` per subject |
| RW2 | 2 | Accept a question without `session_id` |
| RW3 | 3 | `POST /v2/inbox/{id}/withdraw`: Open to Withdrawn, final; refuse an answer or a reply to a withdrawn thread |
| RW4 | 4 | `kind: "answer"` and `kind: "reply"` with `question_id`; one answer per question, an identical repeat answers the existing one |
| RW5 | 5 | `reply.posted`, one signed delivery per reply after the answer, with its own `webhook-id`; add it to the OpenAPI `webhooks` map. A redelivery keeps `webhook-id` and body with a fresh, signed timestamp |
| RW6 | 6 | No expiry or eviction for an Open or held thread; 30 days after the last message or `release` for a closed one (P28) |
| RW7 | 3, with Q8 | `hold` and `release` with a `decision_id`; refuse `withdraw` on a held thread (P27) |
| RW8 | 1 | Return `state`, `held` and `closedAt` on a thread read, and accept `about` |
| RW9 | 1, 3, 4 | Party authorization of P25a, with the verified party recorded per message; read state per party |
| RW10 | Q8 | `POST /v2/inbox/withdraw-party`, one bounded call per departing party |
| RW11 | T3 | `question.posted` and `question.withdrawn` deliveries, also for direct calls |

RW7 to RW11 make explicit what changes 1 to 6, Q8 and T3 already require. They add no product behaviour.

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
| `RecallUnavailable` | 503 | Recall answered a status P26a does not map, or did not answer within 10 s. `detail` carries recall's status and message |

Existing codes cover the rest: `Forbidden` for every other actor rule (P9), `InvalidRequest` for shape and parent rules, `NotFound`, and `Conflict` for a stale `itemVersion`.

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
| `pull_request_targets` | `target_id`, `repository`, `number`, `state`, `review`, `reviews_key`, `reviews_digest`, `reviews_size`, `reviewer_count`, `source_updated_at`, `read_at` | PK and FK to `reference_targets`. `CHECK (state IN ('Draft','Open','Merged','Closed'))`, `CHECK (review IN ('None','ChangesRequested','Approved'))`. `UNIQUE (repository, number)` |
| `item_targets` | `target_id`, `item_id` | PK and FK to `reference_targets`, FK to `items` |
| `file_targets`, `doc_targets` | `target_id` | PK and FK to `reference_targets` |
| `unreadable_targets` | `target_id`, `since` | PK and FK. A row means Unknown (R3); the typed row keeps the last known state |
| `item_timelines` | `item_id`, `entry_count`, `head_key`, `head_digest`, `head_size`, `last_entry_id` | PK and FK to `items` |
| `driver_grants` | `driver_grant_id` | PK |
| `driver_grant_members` | `driver_grant_id`, `principal_id` | PK on the grant, `UNIQUE (principal_id)` |
| `driver_grant_chat_agents` | `driver_grant_id`, `grant_id`, `expires_at` | PK on the grant, `UNIQUE (grant_id)` |
| `driver_seat` | `seat`, `driver_grant_id`, `since` | `seat INTEGER PRIMARY KEY CHECK (seat = 1)`: one row per tenant (D1). FK to `driver_grants` |
| `decision_bindings` | `question_id`, `decision_id`, `author_uri`, `text_key`, `text_digest`, `text_size`, `bound_at` | PK on the question (D10), `UNIQUE (decision_id)` |
| `decision_answers` | `question_id`, `answer_message_id`, `posted_at` | PK and FK to `decision_bindings` |
| `decision_notes` | `question_id`, `note_id` | PK and FK to `decision_bindings` |
| `turn_recall_origins` | `turn_id`, `connector_id`, `webhook_id` | PK and FK to the queued turn. `UNIQUE (connector_id, webhook_id)` dedupes a redelivery (P31). It goes with its turn |
| `recall_receivers` | `connector_id`, `recall_webhook_id`, `sealed_secret` | PK and FK to the recall connector. The secret is sealed with the tenant data keys and `SECRETS_KEK`, like a connector credential ([RFC: Connectors D5](RFC-TUM-Connectors.md#data-and-credentials)) |

`title` (200), `definition_of_done`, `outcome`, `end_condition` (4,000) and `reason` (1,000) are bounded text read with every item. Their migration carries `-- bulk-data-reviewed: bounded item text, read on every card`.

P33: Each write caps what it stores, so every item keeps a fixed, small number of rows ([Storage](https://github.com/tumpel/control-plane/blob/main/rules/storage.md) rules 2 and 5): 100 references per item and 200 direct items per project. Read state lives in recall, per party (P26). A write past a cap answers 422 `InvalidRequest`, naming the cap.

P34: A note and every other timeline entry lives in R2, because an item's timeline is an unbounded list (tenet 10). Each item's timeline is a run of immutable segments of up to 100 entries, oldest first. An append writes a new object, the head's entries plus the new one, at `tenants/<tenantId>/items/<itemId>/timeline/<segment>/<entryCount>.json`, a key no other append uses. It then publishes the object by one conditional update of `item_timelines` on `entry_count`, setting `head_key`, `head_digest`, `head_size`, `entry_count` and `last_entry_id` to the note's id, and appends `NoteAppended` in the same transaction. A losing append fails with 409 `Conflict`, and its object is never published or read. A full head starts the next segment, and an earlier segment's key follows from the count. The Decision text follows the same rule: Decide writes it once at `tenants/<tenantId>/decisions/<questionId>/<digest>.json` and publishes key, digest and size with the binding (P19). Every write path asserts its rows-written bound in a scenario test (Storage rule 3): an append writes one row, a transition three at most, a Decide four at most.

P35: `Items_listTimeline` reads segments from the head backwards, one page per segment. A kind filter reads at most 10 segments per page and answers a cursor when it stops. The brief reads the item's segments and its ancestors' segments. An ancestor is at most two levels up (S1), so a brief reads three timelines.

### Derived on read

P36: Tumpel stores no rollup, no stall, no badge and no count (S13). Each read derives them in one query per page: a recursive CTE over `tasks.parent_item_id` and `stories_under_epics` finds descendants and a project's content, and aggregates over them. Nothing is stored, so nothing goes stale and nothing invalidates. A client re-reads when an event says the inputs changed (P44).

| Value | Inputs |
| ----- | ------ |
| Rollup (S11, W5) | `items.state` over the descendant or content tasks |
| Last movement | `MAX(last_movement_at)` over the item and its descendants. Every movement sets `last_movement_at` on the item it touches, in the write's transaction |
| Needs an owner or a director | The owner tables, `story_foremen` and the foreman session's subscription state |
| Open questions, waiting on a question | One `POST /v2/inbox/summaries` per page with the page's items and their descendants, at most 1,000 subjects (P26). Each question has one subject, so the counts add up without double counting |
| Reference rollup, waiting on | `item_references` joined to the typed target tables and `items`. `pull_request_targets.review` holds the reviews' result, so no read opens the manifest |
| Lane counters (W7) | The cards of the page at the board's level |

P37: The stall rule changes with time alone, so a read also answers when the next row of T1 starts to hold. `ItemCard` gains `nextStall: NextStall`, a union of `NoNextStall` and `StallAt { at: offsetDateTime; reason }`, computed from the oldest open owner question plus 60 minutes, the review date and the last movement plus 60 minutes. A client sets one local timer for the earliest `at` it shows and re-renders then. The control plane runs no timer for it, and T3 holds for an open view (P45). This is an additive response field.

### Reference resolution

P38: Two resolvers exist. An item target resolves from `items` in the same query. A GitHub target resolves through the tenant's GitHub App installation: `References_add` reads it once with an installation token and writes the typed target row. Later changes arrive as GitHub webhook deliveries through the existing signed GitHub adapter, so tumpel never polls GitHub (Architecture rule 4).

1. `APP_EVENTS` gains `issues` and `pull_request_review`. `pull_request` is already in it ([RFC: Triggers D8](RFC-TUM-Triggers.md#the-github-source)). This is a manifest change for each existing stage's operator.
2. The adapter verifies the delivery, finds the tenant through `tenantOfInstallation` and sends the target id to that tenant through one new Tenant API operation, `referenceTargetChanged`. The tenant finds the target with one lookup on `UNIQUE (repository, number)` and answers at once when it holds none.
3. For a held target, the adapter reads the issue or pull request, and for a pull request its reviews, from GitHub with an installation token. That read is authoritative, and the payload's snapshot is not used. The tenant writes the typed row in a conditional update on `source_updated_at`, so an older read never replaces a newer one, whatever order deliveries and redeliveries arrive in. It writes the reviewer states, each reviewer's latest review, to the immutable manifest `tenants/<tenantId>/targets/<targetId>/reviews/<sourceUpdatedAt>.json` and publishes its key, digest, size and `reviewer_count` with the row. It appends one `ReferenceTargetChanged` per delivery.
4. `installation` deleted or suspended, and `installation_repositories` removed, mark the affected targets Unknown with their last state kept (R3).

GitHub sends each delivery once. A delivery that fails leaves the stored state until the next delivery for that target or a redelivery from the App's settings. The board shows the stored state with its `read_at`. An installation token read that fails fails the delivery, and the row keeps its state.

### Events

P39: The layer appends to the tenant's existing event log in the transaction that changes the state, and reaches clients through the existing paths only: `Events_list` and its stream, webhook endpoints, Web Push and subscriptions ([RFC: Events](RFC-TUM-Events.md)). Each event is one model in `TenantEvent` with ids and the fact that changed (RFC: Events D1). Every `ThreadChanged` comes from tumpel's own write or from a verified recall delivery, including questions and withdrawals sent straight to recall (P29). When the actor is a session, the append also writes `event_sessions`, so a foreman's crew filter matches its crew's work ([RFC: Foreman D10](RFC-TUM-Foreman.md#delivery)).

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
| `ThreadChanged` | Ask, answer, reply, withdraw or mark read through tumpel, or any recall delivery | `questionId` |
| `DecisionChanged` | Decide binds or writes a half | `questionId` |

An outside receiver gets every event above through a webhook endpoint, and a Driver's phone gets `ThreadChanged` and `DecisionChanged` through Web Push.

P40: Seat moves and Q8 withdrawals follow from existing calls. `Members_remove` and `OAuthGrants_revoke` gain a Tenant API call, `principalLeft` and `chatAgentGrantRevoked`, that moves the seat (D4). Every call that can move the seat, `DriverGrants_delete` included, carries the tenant's Owners in join order from the central database. The seat transaction applies D4's order: the earliest-joined Owner who already holds a Driver grant takes the seat, and only when no Owner holds one does the earliest-joined Owner get a grant and the seat, both in that transaction. After commit, `principalLeft` and `SessionArchived` send one `withdraw-party` call for the leaver (P26), which withdraws every open question to and from it, subjectless ones included (Q8, story 15). A held thread is left out (P27) and stays finishable. A failed call fails the operation that sent it, as P26a says, and a repeat withdraws what is left. A chat agent's grant expiry is a known deadline: when the seat moves to a chat agent, the tenant Durable Object sets its alarm for `expires_at`, and the alarm moves the seat. A deadline set by the write that creates it is the pattern of `SessionTimer`, with no scan.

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
| `ItemCreated`, `ItemEdited`, `ItemTransitioned`, `ItemAssigned`, `NoteAppended`, `ReferenceChanged`, `ReferenceTargetChanged`, `ProjectChanged` | Every mounted `Items_get`, `Items_list` and `Projects_list`, and `Decisions_list`. `NoteAppended` and `ItemEdited` also invalidate that item's `Items_listTimeline` |
| `ThreadChanged` | Every mounted `Items_get`, `Items_list`, `Projects_list`, `Questions_list` and `Decisions_list`, and that `Questions_get` |
| `DecisionChanged` | `Decisions_list`, that `Questions_get`, and every mounted `Items_get` and `Items_listTimeline` |
| `SubscriptionPaused`, `SubscriptionEnded`, `SubscriptionResumed`, `SessionArchived` | Every mounted `Items_get`, `Items_list` and `Decisions_list` (needs a director and the queue, S4) |
| `DriverSeatMoved`, `DriverGrantChanged` | `DriverSeat_get`, `Decisions_list`, `DriverGrants_list` |

`SubscriptionResumed`, with `subscriptionId` and `sessionId`, joins the catalogue of [RFC: Foreman D15](RFC-TUM-Foreman.md#events) as an additive event appended by `Subscriptions_resume`, because a resume clears needs a director.

Invalidations within one second fold into one read per query. Only mounted queries read again, so a phone reads the lanes in view.

P45: A stall badge appears with no event. The view sets one timer for the earliest `nextStall.at` among the cards it shows (P37) and invalidates those queries when it fires. A lost stream reconnects from its last `eventId`, the existing cursor, with exponential backoff from 1 s and a hard stop after 10 retries ([Storage](https://github.com/tumpel/control-plane/blob/main/rules/storage.md) rule 4). After the stop, the view shows the error pattern with Try again, which starts a new run of retries from the same cursor. An `EventCursorExpired` refusal reads every mounted query again and continues from the `lastEventId` that read returns.

### Acceptance criteria

Every dashboard PR for this layer meets these, checked by the reviewer on the attached screenshots:

1. No horizontal scroll at 360 and 390 wide (phone rule P1).
2. Every tap target at least 44 x 44 px (P2).
3. Every form and composer usable with the keyboard open (P3).
4. No Driver action only on a desktop (P4).
5. Screenshots at 390 x 844 and 360 x 800 for each screen and state the PR touches (P5).
6. Each view reads only the operations of P43 and stays live through P44 and P45, with no timer read.

## FAQ

### Why does Decide hold the thread in recall?

A sender can withdraw straight in recall. The hold makes recall refuse that withdrawal once the decision is bound, so a bound decision always finishes (P27).

### Why is an answer a post with `kind` and not its own endpoint?

Recall already posts every message on one route with `kind`. An answer differs only in its uniqueness rule (P26).

### Why do notes live in R2?

An item's timeline grows without bound, and a table holds a fixed, small number of rows per entity (P34).

### How does a stall badge appear when nothing happens?

Each read says when the next stall starts, and the open view re-reads at that moment (P37, P45).

### Why no operation for the projects that hold an item?

`Items_get` returns them with their ancestors, and API rule 2 forbids a second read of the same data (P13).

### Can an agent session decide?

No. A Driver action with a turn token answers `DriverSeatRequired` (P7).

### What does tumpel keep of a thread?

Its id, inside a binding or a queued turn's delivery identity. The thread text stays in recall (P25, P32).

## Appendix of terms

| Term | Meaning |
| ---- | ------- |
| Envelope | The JSON shape of every question, answer and reply |
| Binding | The text and author a Decide fixes before it writes |
| Held thread | A recall thread held under a binding's `decisionId`; recall refuses its withdrawal |
| Driver action | A write that only the seat allows the caller to make (P7) |
| Receiver | Tumpel's endpoint for recall's deliveries |
