# Story Studio JSON format (version 2)

For people and AI agents writing files that Story Studio can import.
Requires **Story Studio 0.10.0 or later**.

- Schema: [`storystudio-v2.schema.json`](storystudio-v2.schema.json) (JSON Schema 2020-12)
- Examples: [`examples/new-story.json`](examples/new-story.json), [`examples/edit-one-chapter.json`](examples/edit-one-chapter.json)

## Rules for agents

1. To change an existing story, **start from a fresh export** of it (Export → Story Studio data) and keep every `id`, `projectId` and `exportedAt`.
2. A file is treated as the **complete story** unless it says `"partial": true`. Without it, a chapter you leave out is moved to the trash, unless it was created after the file's `exportedAt` (then it is kept, as are later notes, bible entries and relationships). So keep `exportedAt` as exported; never write your own.
3. A list you include (`bible.entries`, `bible.relationships`, a chapter's `notes`) is also **complete**: what is missing from it is removed. Leave the key out to leave things alone. With `"partial": true`, unlisted bible entries and relationships are kept, but a chapter's `notes` list is still complete.
4. Do not invent ids for new things. Leave `id` out.
5. Use `markdown` for chapter text. Use `content` only to preserve what an export gave you. Never give both.
6. Unknown or misspelt keys are refused. Do not add your own.
7. UTF-8, at most 50 MB, no comments, no trailing commas.

Story Studio shows a preview before changing an existing story, where the author can choose to keep what the file leaves out, and keeps the earlier version so it can be rolled back.

## Top level

| Key | Required | Meaning |
|---|---|---|
| `$schema` | no | Address of the schema. Every export has it; keep it, and add it to new files |
| `format` | yes | `"storystudio.manuscript"` |
| `version` | yes | `2` |
| `chapters` | yes | At least one, in reading order |
| `title` | no | Title of a new story. Does not rename an existing one |
| `projectId` | no | Which story this is, from an export |
| `exportedAt` | no | From an export; used to warn when the story was edited since |
| `partial` | no | `true`: only some chapters are listed; the others stay, and the order is unchanged (new chapters go at the end) |
| `bible` | no | `{"entries": [...], "relationships": [...]}` |
| `book` | no | `{"genre": "cosy mystery", "readers": "Adult"}`: what kind of book it is and who it is for. Both, or both empty (which clears them). Leave the key out to leave them alone. Story Studio 0.20.0 and earlier refuse a file that has it |
| `pronunciations` | no | How the narrator says words; see below. Leave the key out to leave them alone. Written only when some are set. Story Studio 0.24.0 and earlier refuse a file that has it |

## Chapter

| Key | Meaning |
|---|---|
| `id` | From an export. Leave out for a new chapter |
| `title` | Up to 200 characters. Do not put "Chapter 1:" in it |
| `markdown` | The chapter text |
| `content` | The text as an editor document, instead of `markdown` |
| `notes` | To-do notes on paragraphs |

Leaving out both `markdown` and `content` keeps an existing chapter's text. A chapter without an `id` is matched to an existing one by shared paragraph ids, identical text, or a unique title.

### Markdown

Paragraphs are separated by a blank line. Supported: `##` and `###` headings, `**bold**`, `*italic*`, `~~strikethrough~~`, `<u>underline</u>`, links (`http`, `https`, `mailto`), `>` quotes, bulleted and numbered lists, `---` scene breaks, and line breaks (two trailing spaces). `#` is reserved for chapter titles and becomes `##`. Code blocks, images and other HTML are not supported. A chapter's `markdown` is limited to 200,000 bytes.

## Notes

`{"paragraph": 3, "text": "Check the date", "done": false}`

Name the paragraph with `paragraphId` (from an export) or `paragraph`, counting top-level blocks from 1: a heading, a whole list, a whole quote and a scene break each count as one. A note cannot go on a scene break. `text` is 1 to 4,000 characters.

## Story bible entry

| Key | Meaning |
|---|---|
| `id` | From an export. Without one, an entry matches by `kind` and `name` |
| `kind` | `character`, `location`, `event`, `clue`, `constraint`, `style` or `note` |
| `name` | Up to 120 characters |
| `aliases` | Up to 20 other names, 80 characters each |
| `summary` | Up to 600 characters |
| `details` | Up to 12,000 characters |
| `when` | Up to 160 characters |
| `chapter` or `chapterId` | The chapter it belongs to, by title or id. `""` for none |

`kind` and `name` are required for a new entry. For an existing one, a key left out keeps its value. Events are ordered as listed. Limit: 1,000 entries.

## Relationship

`{"from": "Ama", "to": "Kofi", "label": "sister of"}`

`from` and `to` are two different entries, by id or by a name or alias that only one entry has. `label` is 1 to 80 characters. Limit: 5,000.

## Pronunciations

`{"word": "Siobhan", "spoken": "Shivawn"}`

The narrator is handed `spoken` wherever `word` appears; the text is not changed. `spoken` uses letters, spaces, hyphens and apostrophes. For one place only, add `chapterId` and `paragraphId`; `before` and `after` (up to two neighbouring words, lower case) and `occurrence` (0 = the first in the paragraph) say which one. The list is complete, like the other lists: what is missing from it is removed, unless the file is `partial` or the pronunciation was added after `exportedAt`.

## Importing

**Home / Library → Import** creates a new story with its chapters, story bible and notes. (If the file has the `projectId` of a story already there, it is previewed as an update instead.) When a file is added to another story as new chapters, its bible, notes and pronunciations are left out.

Importing from inside a story updates it if the file has its `projectId` or one of its chapter ids, or (for a file with no `projectId`) a chapter with the same title. Otherwise the chapters are added as new ones.
