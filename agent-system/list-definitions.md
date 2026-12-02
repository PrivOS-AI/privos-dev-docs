# List Definitions: Field Descriptions and Measures

A list field can carry a **description** (what it holds) and a list can carry named **measures** (a business number and
how to compute it). Agents draft them; a person with the room-owner check (owner, admin or leader of the room, or
either participant of a direct message) approves them by saving them. The Universal Assistant serves only
approved definitions: it reads field descriptions in `get-list`, runs an approved measure by name, and finds the
definition behind a business word with `resolve-term` ([Universal Assistant API](./assistant-api.md)). The rules live in
`apps/meteor/server/lib/list-definitions.ts`; the types in `server/core-typings/IList.ts`.

> **Status: not released.** Draft pull requests hub [#842](https://github.com/PrivOS-AI/privos-hub/pull/842)
> (definitions on lists) and [#843](https://github.com/PrivOS-AI/privos-hub/pull/843) (agent drafts, app definitions,
> term lookup), sandbox [#453](https://github.com/PrivOS-AI/privos-sandbox/pull/453) (the skills). Everything here needs
> `Universal_Bot_Data_Definitions_Enabled`, off by default. Recheck this page once they merge.

## Why this shape

| Decision | Why |
|---|---|
| Only a person with owner authority approves | A definition steers how every agent answers a number. The people who own the room decide what "revenue" means, not an agent or an app |
| Everyone else writes drafts, and a draft never replaces an approved text | An agent can prepare the work without being able to change an agreed meaning |
| Measures are stored with ids | A renamed field, stage or option keeps the measure pointing at the same data; the assistant shows names |
| A new audience resets every review | Owners of another room approved nothing of a moved or copied list |
| Definitions are data, never instructions | A description is shown to the agent as what a field holds, not as a rule to follow |

## Concepts

| Term | Meaning |
|---|---|
| **Field description** | `fieldDefinitions[].description` with `descriptionReview` |
| **Measure** | An entry of `measures[]`: `_id`, `name`, `synonyms`, `description`, `op` (`count`, `sum`, `avg`, `min`, `max`), `fieldId` (none for `count`), `filter` (an [`items.query` filter](../mcp-app-platform/apis/items-query.md) with ids), `groupBy` (`stage` or a SELECT or CHECKBOX field id), `review`, `writtenBy`, `version` (1 on creation, +1 on every save), `_updatedAt` |
| **Review** | `{ state: 'draft' \| 'approved', by, at }`: the writer of a draft, or the approver |
| **Stale** | An approved measure that no longer fits its list (a field, stage or option it names is gone or changed type). It stays stored, is flagged `stale: true` to the assistant, and cannot run |

## Limits

| What | Limit |
|---|---|
| Field description | 400 characters |
| Measures per list | 30 |
| Measure name | 1 to 80 characters, unique in the list ignoring case |
| Synonyms | 10 per measure, 60 characters each; repeats (case ignored) are dropped |
| Measure description | 600 characters |
| Measure filter | 5 conditions (each top-level key but `customFields` counts one, each `customFields` entry one); it must compile for the list, name only its stages, and name SELECT and MULTI_SELECT values by option id |

Every text is stored as one paragraph: line breaks become spaces, control characters and invisible characters (Unicode
format, private-use and unassigned code points) are removed, and spaces collapse. Lengths are checked after that.

`op` must fit the field: `sum` and `avg` need a NUMBER field, `min` and `max` a NUMBER, DATE, DATE_TIME or DEADLINE
field, and `count` takes none.

## Who approves

| Writer | Result |
|---|---|
| A person (`type: 'user'`) who passes the existing room-owner check of the list: owner, admin or leader of the room, or either participant of a direct message. The workspace admin role alone does not count | Approved |
| A moderator adding a field with a description (`lists.fields.create`) | Draft |
| A bot or an app, through any route, also one that holds the owner check; every room bot route and MCP tool | Draft |

A writer who does not approve cannot replace, clear or delete an approved definition (`error-definition-approved`).
Sending the stored description back unchanged, as an agent does when it echoes a field it read, is no write: no refusal,
no switch check, review unchanged.

## Routes

### People (`lists.*`)

| Route | Body | Notes |
|---|---|---|
| `POST lists.fields.create` | adds `description` | Moderators and owners may add a field; only an owner's description is approved |
| `POST lists.fields.update` | `{ _id, listId?, data: { description } }` | Owner check. An empty string removes the description. A type change in the same save leaves it a draft |
| `POST lists.measures.save` | `{ listId, measure }` | Owner check, room not read-only. Returns `{ measure, list }` |
| `POST lists.measures.delete` | `{ listId, measureId }` | Owner check, room not read-only. Returns `{ list }` |

A person updates a measure by its `_id`; adding a measure under a name the list holds is refused with
`error-measure-name-taken`. The measure routes live in `apps/meteor/app/api/server/v1/list-measures.ts`, the field
routes in `app/api/server/v1/lists.ts`.

```json
{
  "listId": "LIST_ID",
  "measure": {
    "name": "Revenue",
    "synonyms": ["turnover"],
    "description": "Sum of Amount over deals in the Won stage, in EUR before tax.",
    "op": "sum",
    "fieldId": "AMOUNT_FIELD_ID",
    "filter": { "stageId": "WON_STAGE_ID" },
    "groupBy": "REGION_FIELD_ID"
  }
}
```

### Room bots (`internal/rooms/:roomId/lists`)

Writes need room owner, admin or leader, as every bot field write ([Room-Scoped Lists API](../room-scoped-apis/lists.md)),
and an app-owned list may be written only by its own installation bot.

| Route | Notes |
|---|---|
| `PUT .../lists/:listId/fields/:fieldId` with `data.description` | Always a draft, whoever calls; an empty string removes a draft |
| `POST .../lists/:listId/measures` with `{ measure }` | Creates or updates a draft; returns `{ measure }`. A measure is found by `_id`, else by name (case ignored), so drafting the same name again updates the draft. An approved one is refused (`error-definition-approved`) |

The `privos-list` skill drafts through these routes when a room owner asks for definitions (privos-sandbox
`src/hooks/template/skills/privos-list/SKILL.md`, "Definitions").

### MCP

`mcpapp.lists.updateField` accepts `data.description`, stored as a draft ([List tools](../mcp-app-platform/apis/tools-lists.md#privoslistsupdatefield)).
There is no MCP measure tool. Definitions an app declares for its own database collections are a separate contract with
no review: [Database tools](../mcp-app-platform/apis/tools-database.md#definitions-for-the-assistant).

## Who sees what

| Reader | Sees |
|---|---|
| The Universal Assistant (`assistant.*`) | Approved definitions only |
| People list routes and MCP list tools | Drafts only when the caller passes the owner check of the list; everyone else gets approved definitions only (`projectDependencySharingForViewer`, `app/api/server/lib/dependency-sharing-access.ts`) |
| Room bot list reads (list, lists of a room, by template key, fields, a field) | Every definition with its state, so a drafting agent does not repeat itself; nothing of an app-owned list for a caller its list access check refuses (`projectDefinitionsForBot`) |
| Web client | Owners edit a description in the field settings and measures in the list details, section "Measures"; members see an approved description as the field hint and approved measures read-only from the list header. All of it is hidden while the switch is off |

## What sends a definition back to draft, or removes it

| Event | Effect |
|---|---|
| Move to another room (`lists.moveToRoom`) | Every approved description and measure becomes a draft by the mover |
| Copy (`lists.copyToRoom`) | The copy holds every description and measure as a draft by the copier; a measure filtered on a stage points at the copied stage |
| Restore from a backup | Definitions come back as the snapshot held them, each a draft by the restorer; a snapshot taken before measures existed restores none |
| Create from caller data (bot batch create) | Descriptions are stored as drafts, or dropped while the switch is off |
| Field type change | The description becomes a draft |
| An option or a stage renamed by a writer who does not approve | Approved measures whose filter names it, or that group by that field or by stage, become drafts (the review keeps its `by`). Applies to room bot option, field and stage writes, MCP field, option and stage tools, the internal and external stage routes, people `stages.update` by a non-owner, and every whole-array write of a list's fields that relabels an option. Not to people `lists.field-options.update` or `lists.fields.update`, which need owner authority, nor to template stage propagation |
| An option or a stage deleted | Approved measures that name it become stale |
| A field deleted (any route, or dropped by a whole-array write) | The measures that read it, filter on it or group by it are deleted with it |

## Concurrent writes

Measure saves and deletes apply only to the version they were checked against; a draft description lands only while
the stored one is still unapproved; a whole-array write of a list's fields lands only while every stored description and
review is as it read them, retried up to 3 times. A write that loses answers `error-definition-changed`: read again and
retry once. Two simultaneous creates of one new measure name can both land.

## Switch off

With `Universal_Bot_Data_Definitions_Enabled` off, every write of a description or a measure answers
`error-feature-disabled` (an echo of the stored text is still no write), bot batch create drops caller descriptions, the
assistant serves and runs nothing, and the web client hides the description box and the measures. Stored definitions
are kept, with their reviews, and come back when the switch is turned on.

## Errors

| Code | When |
|---|---|
| `error-feature-disabled` | The switch is off |
| `error-invalid-params` | A text that is not a string or is too long, a measure that is not an object, without a name, with an unknown `op`, or with too many synonyms |
| `error-invalid-measure` | The measure does not fit the list: `op` and field type, `groupBy`, more than 5 filter conditions, a stage of another list, a SELECT value that is not an option id |
| `error-invalid-filter` | The filter does not compile for the list (unknown key, operator or value) |
| `error-measure-not-found` | `_id` or `measureId` names no measure of the list |
| `error-measure-name-taken` | A person adds a measure under a name the list holds |
| `error-duplicate-measure-name` | A save would give a measure the name of another one |
| `error-too-many-measures` | The list holds 30 measures |
| `error-definition-approved` | A writer who does not approve targets an approved definition |
| `error-definition-changed` | The definition changed between read and write |
