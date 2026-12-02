# Universal Assistant API (`assistant.*`)

The read-only REST family the Universal Assistant's sandbox skill (`privos-assistant`, script `scripts/assistant.py`)
calls to answer questions about rooms, lists, app data and indexed knowledge. App agents call the same routes under
their install scopes. This page covers the list, app data, knowledge and computed-number actions, the definitions
lookup, and the two switches that change them. The route list and parameters are owned by
`apps/meteor/app/api/server/v1/assistant.ts`; the access-explanation actions are described in
[Private "On my behalf" AI Chat](../PRIVATE_AI_ON_BEHALF.md).

> **Status: not released.** Grounded reads, computed numbers, definitions and the term lookup are in draft pull
> requests: hub [#835](https://github.com/PrivOS-AI/privos-hub/pull/835) (grounded reads),
> [#836](https://github.com/PrivOS-AI/privos-hub/pull/836) (computed numbers, on #835),
> [#842](https://github.com/PrivOS-AI/privos-hub/pull/842) (definitions, on #836) and
> [#843](https://github.com/PrivOS-AI/privos-hub/pull/843) (term lookup and app definitions, on #842); sandbox
> [#450](https://github.com/PrivOS-AI/privos-sandbox/pull/450) to
> [#453](https://github.com/PrivOS-AI/privos-sandbox/pull/453) (the skill, stacked in that order). Both switches are off
> by default. Recheck this page once they merge.

## Why this shape

| Decision | Why |
|---|---|
| The hub computes every number | An agent that adds up 25 returned rows reports a wrong total with confidence. The hub counts what the reader may see and says when it cannot |
| A reply says what it covered | "Not found" is only true for what was searched. Searches report the rooms and lists they covered, knowledge search how many rooms have indexed content |
| A read echoes the filter and cursor it honoured (`applied`) | The hub ignores query parameters it does not know, so a newer skill on an older hub must be able to tell a filtered reply from an unfiltered one |
| Definitions are approved by people | A business word ("revenue", "active customer") must map to the meaning a person with the room-owner check (owner, admin or leader of the room, either participant of a DM) approved, never to a guess an agent wrote. Agents only draft ([List definitions](./list-definitions.md)) |
| Both switches default to off | A tenant keeps the earlier replies until it opts in, and turning a switch off restores them at once |

## Callers and surfaces

Identity is derived by the hub from the session; no route takes a user id (`run-assistant-endpoint.ts`).

| Surface | Reads as | Bounds |
|---|---|---|
| Private (the Universal Assistant DM, an on-behalf session) | The human | Their own rooms; isolated lists filtered per item, as in the web app |
| Shared (a room session) | The bot | The session room only; isolated lists are left out whole (`isolated-list-shared-surface`), another room is `cross-room-denied` |
| App agent | The installation bot, under the shared rules on every surface | Each action needs one install scope (`assistant-endpoint-scopes.ts`): `aggregate-list-items` and `resolve-term` need `lists:read`, `aggregate-app-data` needs `db:read` |

A success is `{ "success": true, ...reply }`; a refusal is `{ "success": false, "error": "<text>" }` with the HTTP status
of the [error table](#errors).

## Switches

Both are boolean settings of the `Universal_Bot` group ("Universal Assistant"), default `false`
(`server/services/universal-bot/universal-bot-config.ts`).

| Setting | On | Off |
|---|---|---|
| `Universal_Bot_Grounded_Reads_Enabled` | `get-list-items` reads through the item query engine (field values, `total`, cursor paging, filters by name, `applied`, `hint`); `get-list` adds field ids, option labels and the list description; `search-list-items` adds `scope`; `query-app-data` validates `where`, accepts `offset` and adds `applied`; `knowledge-search` adds `origin` and `coverage`; the two aggregate actions answer | Replies keep their earlier shapes; both aggregate actions answer `grounded-reads-disabled` |
| `Universal_Bot_Data_Definitions_Enabled` (public) | `get-list` serves approved field descriptions and measures; `aggregate-list-items` runs an approved measure (`measure`, needs grounded reads on too); `aggregate-app-data` runs an app-declared measure; `query-app-data` and `aggregate-app-data` add `schema`; `resolve-term` answers. Definition writes are accepted ([List definitions](./list-definitions.md)) | Nothing is served; `resolve-term` and every `measure` call answer `data-definitions-disabled`; definition writes answer `error-feature-disabled`; stored definitions are kept |

## List access

Not behind a switch. Every list the assistant reads directly (`get-list`, `get-list-items`, both aggregates,
`get-item-access`) passes the list access check of `items.query` after the room check (`resolveReadableList` in
`assistant-endpoints/lists.ts`). An app-owned list is read only by its own installation bot or a person who is a room
owner, admin or leader; anyone else gets a 403 (code `list-access-denied`). `search-list-items` and `resolve-term` leave
such a list out of their results instead, and do not count it in `scope`.

## Reading lists

### `assistant.get-list`

| Parameter | Required |
|---|---|
| `listId` | Yes |

With grounded reads on, each field in `fieldDefinitions` carries `id`, and a SELECT or MULTI_SELECT field its option
labels in `options` (at most 50, `optionsTruncated` when there are more); the reply adds the list `description` (or
`null`). With definitions on, a field carries its `description` only when it is approved, and `measures` lists the
approved measures with names in place of ids: `id`, `name`, `synonyms`, `description`, `op`, `field`, `filter`,
`groupBy`, `version`, `approvedBy` (a username), `approvedAt`, and `stale: true` when the measure no longer fits the list
and cannot run. Drafts are never served here. With either switch on, every string is capped at 4,000 characters.

### `assistant.get-list-items`

| Parameter | Required | Grounded reads |
|---|---|---|
| `listId` | Yes | |
| `stageId` | No | Off: a stage id. On: joins the filter as `stageId` unless the filter sets one, so a stage name works |
| `filter` | No | On only: JSON object in the [`items.query` filter shape](../mcp-app-platform/apis/items-query.md), with names allowed (below) |
| `cursor` | No | On only: the `nextCursor` of the previous page |

With grounded reads on, a page holds at most 25 items, newest first. The reply:

| Field | Meaning |
|---|---|
| `items[]` | `source`, `name`, `stage` (the stage name), `archived`, `parentItemId` (sub-items), `description`, and `fields: [{ id, name, type, value }]`. Option ids are shown as labels and user ids as usernames; empty fields are left out; file, document, dependency and recurrence fields are `{ id, name, type, omitted: true }` without a value |
| `total` | Items the filter matches. `null` with `totalUnavailable` when no number can be given: `restricted-list` (an isolated list read by someone who is not its room owner or admin; they still page through the items they may see) or `timeout` (the count took more than 10 seconds) |
| `truncated`, `nextCursor` | More items match; pass `nextCursor` as `cursor` with the same list and filter |
| `scanIncomplete` | Hidden items of an isolated list filled the scan before the page filled (8 engine calls per page): page on before concluding anything is missing |
| `applied` | `{ filter, cursor, defaults }`: the filter as written, the cursor used, and the conditions the hub added |
| `hint` | The filter matched nothing ([Hints](#hints)) |
| `notFound` | `true` when the list does not exist (reply with no items) |

**Defaults.** Reads and computations cover active, top-level items: the hub adds `archived: false` and
`parentId: null` unless the filter sets them, and reports what it added in `applied.defaults` (or `receipt.defaults`).

**Names in filters.** A field (`customFields[].fieldId`) and a stage (`stageId`) may be given by id or by name, case
ignored. An unknown name is refused with `unknown-filter-value` and the valid names; a name shared by two fields or two
stages with `ambiguous-filter-name` and their ids. For `is`, `is_not` and `is_any_of` on SELECT, MULTI_SELECT, USER,
ASSIGNEE and `createdBy`, an option or a user given by name or by id matches both stored forms (option id and its label
stored as text; user id and username), so the same question counts the same items either way. A value that names no
option or user passes as written. A condition whose names expand to more than 64 stored forms is refused with
`too-many-filter-values`. The translation lives in `translateAssistantFilter` (`assistant-endpoints/list-item-view.ts`).

**Cursor.** Opaque, bound to the list and to the filter the engine ran (a filter written with names or with ids binds
the same). A malformed cursor is `invalid-cursor`; one issued for another list or filter is `cursor-mismatch`.

### `assistant.search-list-items`

Parameters `q` (required), `roomId`, `listId`. Only item names are matched. On the private surface, without `roomId`
or `listId`, the search covers the first 25 of the reader's rooms; it searches at most 25 lists and returns at most 25 items. With grounded reads
on the reply adds `scope: { roomsSearched, roomsTotal, listsSearched, listsTotal, matchedOn: ['name'] }`, and
`truncated` is also `true` when the rooms or lists were cut or a list had more matches than were returned. The item
shape is unchanged.

## App data

### `assistant.query-app-data`

Parameters `appId`, `collection`, `roomId` (all required) and `query` (JSON `{ where, orderBy, limit, offset }`). The
collection must be room-scoped, in that room, of an active app installed there; an app agent may name only its own app
(`app-data-cross-app-denied`). At most 25 records per call.

With grounded reads on:

- `where` must be an array of `{ field, op, value }` with a known operator, and an array value for `in`, `not-in` and
  `array-contains-any`; otherwise `invalid-filter`. A value of an `enum` field that is not one of its values (exact,
  case included) is refused with `unknown-filter-value` and the valid values, before any query.
- `offset` is an integer from 0 to 10,000 (otherwise `invalid-offset`).
- The reply adds `totalCapped` (more records match than the engine counts; `total` is then a floor), `applied: { filter,
  offset }`, and `hint` when a filtered read matched nothing.

With definitions on the reply carries `schema`: `{ description, fields: [{ name, type, enum?, description? }], measures }`,
the collection description and the measures its app declared, each measure marked `declaredBy: 'app'`. Only
definitions that pass the declaration rules when read are served; one that fails them is left out
([Database tools](../mcp-app-platform/apis/tools-database.md#definitions-for-the-assistant)).

## Knowledge search

`assistant.knowledge-search` (`q`, `roomId`) is unchanged except that, with grounded reads on, each hit carries
`origin` (`chat` for a recent message or a chat-history day transcript, `file` otherwise) and the reply carries
`coverage: { roomsInScope, roomsWithIndexedContent }`. `coverage` is `null` when the knowledge feature is off, when the
reply is degraded (nothing was searched), or when the coverage query failed.

## Computed numbers

Both actions need grounded reads on (`grounded-reads-disabled` otherwise) and answer one number, optionally per group,
with a receipt. The logic lives in `assistant-endpoints/aggregates.ts`.

### `assistant.aggregate-list-items`

| Parameter | Required | Meaning |
|---|---|---|
| `listId` | Yes | |
| `op` | Unless `measure` | `count`, `sum`, `avg`, `min`, `max` |
| `field` | For `sum`, `avg`, `min`, `max` | A field by name (case ignored) or id. `sum` and `avg` need a NUMBER field, `min` and `max` a NUMBER, DATE, DATE_TIME or DEADLINE field. `count` takes none: filter with `is_not_empty` to count items that have a value |
| `filter` | No | As in `get-list-items`, with the same names and defaults |
| `groupBy` | No | `stage` (case ignored), or a SELECT or CHECKBOX field by name or id |
| `measure` | No | An approved measure by name (case ignored) or id; replaces `op`, `field` and `groupBy` |

A missing list is 404 `list-not-found`. `count` with a field, or an operation or group that does not fit the field, is
refused by the item query engine (400 `error-invalid-aggregate`) with the fields that fit.

### `assistant.aggregate-app-data`

Parameters `appId`, `collection`, `roomId` (required, same access as `query-app-data`), `op` (unless `measure`),
`field`, `where` (JSON array as in `query-app-data`), `groupBy`, `measure`. Field names are the collection's own; an
unknown one is refused with `unknown-filter-value` and the valid names. `sum` and `avg` need a `number` field, `min` and
`max` a `number` or `date` field (or `_createdAt` / `_updatedAt`). With definitions on the reply carries `schema`.

### Reply

| Field | Meaning |
|---|---|
| `value` | The result; dates as ISO strings. Absent when `unavailable` is set |
| `groups[]` | With `groupBy`: `{ key, value, matched, skipped }`, at most 50, largest value first (groups without a value last, then larger groups, then by key); `groupsTruncated` when there are more. A list key is a stage name, an option label or a boolean (CHECKBOX, read as the filter reads it); `null` when unset. A label stored as text in another letter case is its own group |
| `unavailable` | No number on purpose: `restricted-list` (an isolated list, reader not its room owner or admin), `timeout` (10 seconds), `too-many-records` (an app collection with more than 10,000 matching records) |
| `hint` | The filter matched nothing ([Hints](#hints)) |
| `receipt` | What was computed ([Receipt](#receipt)) |

### Receipt

| Field | Meaning |
|---|---|
| `resource` | `{ type: 'list' \| 'app-data', title, roomId, id }`; an app collection's `id` is `<appId>/<collection>` |
| `op`, `field`, `groupBy` | As computed, by name (`groupBy` may be `stage`) |
| `filter` | The filter as written, with stage, field and option names in place of ids; `null` when none. A user given by id stays an id |
| `defaults` | Conditions the hub added (list items only) |
| `matched` | Records the filter matched; `null` with `unavailable` |
| `skipped` | Matched records whose value was missing or not of the field's type, left out of the operation |
| `computedAt` | ISO time |
| `definition` | Only for a measure: `{ measure, version, approvedBy, approvedAt }` for a list measure, `{ measure, declaredBy: 'app' }` for an app-declared one |
| `derived`, `extraFilter` | The caller narrowed the measure with a filter of its own: the number is not the measure's own |

### Running a measure

`measure` needs both switches on (`data-definitions-disabled` otherwise) and is refused with `invalid-aggregate` when sent
with `op`, `field` or `groupBy`. A list measure runs only when it is approved and still fits the list; a draft, a stale
measure and an unknown name all answer `measure-unavailable` with the names that can run. It runs with the read defaults
and the same name translation as a direct ask, so both count the same items. A caller filter may only narrow it: field
conditions are added, any other key must agree with the measure's, and `archived` or `parentId` are refused unless the
measure sets them (`invalid-filter`). An app measure is found by name among the declared measures that pass the declaration rules
and fit the collection's current fields; a caller `where` is added to its conditions.

## Hints

A filtered read or computation that matched nothing carries
`hint: { reason: 'zero-matches', validValues: [{ field, values }], useContains: [field] }`, built from metadata only
(`assistant-endpoints/filter-hints.ts`):

- `validValues`: for each compared field with a closed set of values, those values (at most 50): stage names under
  `stage`, option labels of SELECT and MULTI_SELECT fields, the `enum` of an app field.
- `useContains`: text fields (TEXT, TEXTAREA, URL, `name`, `description`) compared with `is` or `is_any_of`, where
  `contains` may find what an exact value did not. Always empty for app data, which has no `contains`.

`get-list-items` gives a hint on the first page only (no `cursor`). A hint with both arrays empty leaves nothing to
retry with.

## Definitions lookup: `assistant.resolve-term`

Needs definitions on (`data-definitions-disabled` otherwise). Parameters `q` (required; 1 to 200 characters and at most
10 words, otherwise `invalid-query`) and `roomId`. The query is split into words and every word must appear, case
ignored, in a candidate's names or its description:

- list measures (approved only: name, synonyms, description), fields (name, and the description when approved), lists
  (name, description), over the lists `search-list-items` would cover, with its bounds and its list access check;
- on the private surface, and never for an app agent: the room-scoped collections, fields and measures declared by the
  active apps with a live installation (not removed or uninstalled) in the searched rooms, at most 25 collections. Only
  declared definitions that pass the declaration rules are matched.

The reply holds at most 10 `hits`, measures first, then fields, then lists and collections; within a kind a match on a
name or synonym comes before one on a description. Each hit has `kind` (`measure`, `app-measure`, `field`, `app-field`,
`list`, `app-collection`), `title`, `description`, `room: { id, name }`, `approved`, and `list: { id, name }` or
`app: { appId, collection }`. `approved` is `true` only for an approved list measure and for a field whose description
was approved; a field found by its name alone (`description: null`), a list (its description is never reviewed) and
every app hit are `approved: false`. Measures add `measure` (the name to pass as `measure`), `synonyms` and `op`; app
hits add `declaredBy: 'app'`; a list measure that no longer fits its list adds `stale: true`. `total` counts every hit found before
the cut, `truncated` is set when hits or the scope were cut, and `scope` is
`{ roomsSearched, roomsTotal, listsSearched, listsTotal, appCollectionsSearched, appCollectionsTotal, matchedOn }`. Two
lists that answer the same word give two hits: the caller chooses.

## Errors

Except where noted, the `error` text starts with the code, a colon and the explanation.

| Code | Status | When |
|---|---|---|
| `grounded-reads-disabled` | 400 | An aggregate action while grounded reads are off (the whole text) |
| `data-definitions-disabled` | 400 | `resolve-term`, or `measure`, while definitions are off (the whole text) |
| `list-not-found` | 404 | `aggregate-list-items` on a list that does not exist |
| `list-access-denied` | 403 | The list access check refused the reader; the text says the list is not readable by this viewer |
| `unknown-filter-value` | 400 | Unknown list field or stage name, unknown field in `aggregate-app-data`, or an `enum` value outside the enum; lists the valid names or values |
| `ambiguous-filter-name` | 400 | Two fields or two stages share the name; lists their ids |
| `too-many-filter-values` | 400 | A condition's names expand to more than 64 stored forms |
| `invalid-filter` | 400 | `filter` is not a JSON object, `where` is not a valid clause array, or a filter widens or contradicts a measure |
| `invalid-cursor`, `cursor-mismatch` | 400 | Malformed cursor; cursor of another list or filter. Repeat without a cursor |
| `invalid-offset` | 400 | `query-app-data` offset outside 0 to 10,000 (the text names the range only) |
| `invalid-aggregate` | 400 | Unknown `op`; on app data, `count` with a field or a field that does not fit the operation; `measure` with `op`, `field` or `groupBy`. On a list the same field checks answer the engine's `error-invalid-aggregate` |
| `measure-unavailable` | 400 | No runnable measure by that name; lists the ones that can run |
| `invalid-query` | 400 | `resolve-term` query too long or too many words (the whole text) |
| Item query engine codes (`error-invalid-filter`, `error-invalid-aggregate`, ...) | 400 | The engine refused the filter or the computation; the text is the engine's own |

## Older hubs and older skills

Hub and sandbox are released separately, so either side may be older:

- An older hub ignores `filter`, `cursor` and `offset`. The skill trusts them only when the reply echoes them in
  `applied`; otherwise it marks the read `unapplied` and says it is not filtered.
- An older hub has no aggregate or `resolve-term` route: a 404 whose text does not start with `list-not-found`. The
  skill reports `aggregates-unavailable` or `definitions-unavailable` and does not count rows instead.
- A reply to `measure` without `receipt.definition` came from a hub that ignored it; the skill reports
  `measure-unapplied`.
- With grounded reads on, `get-list-items` items carry `stage` (the name) instead of `stageId`. With both switches off
  a new hub answers in the earlier shapes.

## Audit

Every call is recorded (`assistant-endpoints/assistant-audit-store.ts`). The new reads add only their shape: condition
count, paging, truncation, `totalUnavailable`, `totalCapped`, `scanIncomplete`, search scope counts, `op`, `grouped`,
`matched`, `unavailable`, knowledge `roomsWithIndexedContent` and the `coverage` step time. Never a field name, a filter
value or the question; arguments appear only as a hash on the console line (`assistant-audit-log.ts`).

## Where to look

| What | Where (privos-hub, `apps/meteor/`) |
|---|---|
| Routes and parameters | `app/api/server/v1/assistant.ts` |
| List reads, search bounds, list access | `server/services/universal-bot/assistant-endpoints/lists.ts` |
| Item view, filter translation, cursor, count | `.../assistant-endpoints/list-item-view.ts` |
| Aggregates, receipts, measures by name | `.../assistant-endpoints/aggregates.ts` |
| Hints | `.../assistant-endpoints/filter-hints.ts` |
| App data gate, `where` validation, `schema` | `.../assistant-endpoints/app-data.ts` |
| Knowledge `origin` and `coverage` | `.../assistant-endpoints/knowledge.ts` |
| Term lookup | `.../assistant-endpoints/terms.ts` |
| App agent scopes | `.../assistant-endpoints/assistant-endpoint-scopes.ts` |
| Switches | `server/services/universal-bot/universal-bot-config.ts` |
| The skill | privos-sandbox `src/hooks/template/skills/privos-assistant/` (`SKILL.md`, `scripts/assistant.py`) |
