# The page format

Every worksheet page has two readers. A person reads it on the website. Claude is handed its text when a user asks it to work on a workbook.

One text does not serve both well. A text complete enough for Claude is long and plain for a person, and a text explained for a person is prose where Claude needs steps. So a worksheet page is one file in three parts.

## The three parts of a worksheet page

| Part | What it holds | Who gets it |
|---|---|---|
| The facts | What the worksheet is for, its columns, how its rows are read, how it depends on other worksheets, every check with its message, what the product does not check, and the rows of the example. Written once, for both readers. | The website. Claude, every time. |
| For people | The explanation: how to think about the worksheet, the example told step by step, the common mistakes. | The website. Claude, only when it asks. |
| For Claude | A procedure in numbered steps: what to read first, what to ask the user before a change, how to fill the sheet from partial data, what to verify, when to stop and ask. | The website, last on the page. Claude, every time. |

The website shows all three parts.

Claude is handed the facts and its own part together under the name `sheet_<worksheet>`, for example `sheet_replanting`. It is handed the people's part only when it asks for it, under the name `explain_<worksheet>`.

## The headings of a worksheet page

A worksheet page has one first-level heading (the worksheet's name), with no text before it, below the settings block, and none between it and the first second-level heading. Then come exactly these second-level headings, in this order. Smaller headings may be used inside any of them.

A heading is a line that begins with one to six `#` signs, a single space and the heading's words: `#` for the first level, `##` for the second, and so on. The build counts and checks only headings written so. Write every heading that way: a line underlined with `=` or `-`, or one that begins with `#` followed by no space or by two spaces, is drawn as a heading on the website, but the build does not take it for one.

The heading itself says which part a section belongs to. There is no other mark in the text.

| Heading | Part | What goes under it |
|---|---|---|
| `## What this sheet is for` | The facts | What the worksheet describes, in two or three sentences; whether it is required, and what happens when it is absent. |
| `## How to think about this sheet` | For people | Why the worksheet works as it does, and how to approach it before filling a row. |
| `## The columns` | The facts | A table with one row per column: the column, its meaning, the values allowed, and whether it is required. |
| `## How the rows are read` | The facts | Which rows are read and which are skipped, whether their order matters, and how several rows combine. |
| `## How it depends on other sheets` | The facts | What this worksheet looks up on other worksheets, and what other worksheets look up on this one. |
| `## The checks the product makes` | The facts | Each message the product can show for this worksheet: the message as shown, what it means, and how to fix it. |
| `## What the product does not check` | The facts | What can be wrong on this worksheet without the product saying so. |
| `## The example` | The facts | The rows of a small example as a table, and a line on what each row does. |
| `## The example, step by step` | For people | The same example told as a story: why each row is there. |
| `## Common mistakes` | For people | The errors people make most often: how each shows, and its remedy. |
| `## For Claude: working on this sheet` | For Claude | The procedure, in numbered steps. |

The order is chosen for a person reading the website. Claude's text is put together from the facts and Claude's part, in the order of the page.

## A rule is stated once, in the facts

A rule of the workbook or of the product is written once, under a heading of the facts. A rule is anything a reader could rely on: what a cell means, what is read and how, what is accepted, what is refused.

The other two parts explain the facts and apply them. They never state a rule that the facts do not hold, and they never say a rule again in other words. A rule that stands in one place can only be changed in one place; a rule that stands in two places is, sooner or later, changed in one of them.

A test: if the sentence were deleted, would the page lose a rule? Under a heading of the facts the answer may be yes. In the other two parts it must be no.

An example. The facts of the Replanting page say: "A planning unit has one lag for the whole model; it cannot be different in different periods."

- Right, in the people's part: "Two rows that name the same destination with different lags are an attempt to vary the lag over time, which the worksheet cannot express. Decide on one lag for each destination." It describes a mistake and its remedy, and leans on the rule.
- Right, in Claude's part: "Check that each destination planning unit has the same lag on every row that names it." It applies the rule.
- Wrong, in either part: "The lag is fixed for each planning unit and does not change from one period to the next." This is the rule again in other words.
- Wrong, in either part: "A lag above 10 is refused." This is a rule the facts do not hold. If it is true, it belongs in the facts.

Two things follow from this and are checked on every worksheet page. A check's identifier, `WBC-` in capitals followed by its number (such as WBC-018), may appear in the other two parts only if the facts hold it. A code span of four words or more is read there as a quoted message of the product, and it may appear only if a code span of the facts holds the same words; a shorter code span that the facts do not show is only warned about. This check reads only a code span that ends on the line where it begins: one that runs on to the next line is neither refused nor warned about by it.

## What is allowed where

Everywhere, plain Markdown: headings, paragraphs, lists, pipe tables and code spans, with links, and with bold or italic words where they help. In every file under `docs/`, the build refuses a block of code (any line that begins with three backticks or three tildes: use code spans), a footnote, and the theme's own syntax: a folding call-out (`???`), a tab block (a line that begins, after any spaces, with `=== "`) and, outside a code span, an attribute list in curly braces, which it finds as a `{` followed at once by `:`, `.` or `#` and closed by a `}` on the same line, or as a `{`, any spaces and `target=`. Other words in curly braces, such as `{ .wide }` with a space after the brace, are not refused, and the website shows them as they are typed; nor are the theme's other ways to open a tab, such as `===+ "` or two spaces before the quote.

- No HTML. The build finds it as a `<` followed by one of the letters a to z or A to Z, or by `/`, `!` or `?`, outside code (`CONTRIBUTING.md` says what is code to the build), and refuses that even where it makes no tag, as in `a <b`.
- No tabs.
- Every file under `docs/` has exactly one first-level heading: a line that begins with `#`, a single space and its words.
- A page must be complete as text.
- No picture for now: the build that publishes the pages refuses one. The website loads nothing from another site.
- Put a blank line before every list and every table.
- Write the names of worksheets, columns and cell values as code spans, exactly as they appear in the workbook: `Replanting`, `Origin Group`, `Period`.
- Quote a message from the product exactly as the product shows it. Where the message contains a name or a number from the workbook, show it as a word in angle brackets inside the code span, for example `<row>`.

Under `docs/`, a call-out box may be used only in the people's part of a worksheet page, for the one or two things a reader must not miss:

```
!!! tip "The rule that catches people out"
    The words of the call-out, each line indented by four spaces.
```

A call-out is a `note`, a `tip` or a `warning`. Its first line is `!!! note`, `!!! tip` or `!!! warning` at the start of the line, alone or with a title in double quotes that is not empty, and its words follow as one paragraph, each line indented by four spaces. The build refuses a blank line inside it. It does not refuse a list inside it, but write none. On the website it is drawn as a box. Anywhere else it must still read as plain text, and it does so only as a single paragraph.

Claude's part is written as instructions in numbered steps ("Read...", "Ask...", "Check..."), and it must make sense without the people's part. End it with the passage `### When to ask for the explanation`, which names `explain_<worksheet>` and says when Claude should ask for it: when the user asks why, when the facts do not settle a case, or when the example's story is wanted. The build refuses Claude's part without that passage, with it twice, or with `explain_<worksheet>` nowhere in it, headings included. Outside that passage, in the facts and in Claude's part, it refuses a line that links to a heading of the people's part, of this page or of another, written `[words](#heading)` or `[words](page.md#heading)` (a link by reference is not read for this), or that holds, in any capitals, the words of one of those headings (such as "common mistakes"), `explain_`, "for people" or "people's part"; a heading's own line is not read for these.

## The settings at the top of a page

Every page starts with a block of settings between two lines that hold three dashes and nothing else, not even a space:

```
---
title: Replanting
sheet: Replanting
product_version: "5.0"
page_status: published
summary: One line that says what the page covers.
---
```

The first line after the block that is not blank may not hold only `---` or `...`: the build reads it as a second settings block, and refuses it.

| Setting | Meaning |
|---|---|
| `title` | The page's title. |
| `sheet` | The worksheet's name, exactly as on its tab. Only on a worksheet page, and every page under `docs/description/` but an `index.md` is a worksheet page and needs it. |
| `product_version` | The version of the product the page describes, in quotes: `"5.0"`. |
| `page_status` | `published`. A page in this repository is published: a draft is kept outside it until it is ready, and the build refuses a page whose status is `draft`. |
| `summary` | At most 160 characters, on one line: a summary written over more than one line is refused, even where YAML reads it as one line. Claude sees this line in the list of available pages and uses it to decide which page to ask for. |

These rules hold for every settings block: a page's, a procedure's and the skill's. Each setting is written once, and with a value: a key with nothing after it, which YAML reads as nothing, is refused. YAML, the language of the block, reads some values as something other than the words typed, and the build refuses them: a value that begins with one of `!` `#` `%` `'` `*` `,` `@` `[` `]` `{` `|` `}` or a backtick, or with `-`, `?` or `:` followed by a space; a value that holds a colon followed by a space, or that ends with a colon; a value that is only `=`; and a value that YAML reads as a number, a date or a time, such as `2026`, `-7`, `1.5`, `0x1F`, `.inf`, `2026-12-06` and `10:30`, as true or false, such as `Yes`, `no`, `ON`, `off` and `true`, or as nothing: `~`, `null`, `Null` or `NULL`. Put such a value whole in single quotes, and write an apostrophe inside it twice: `summary: 'Plunits: what each row of the worksheet means.'`, `title: 'Replanting: the forest''s rows'`, `title: '2026'`. A `<`, a `>`, an `&` or a double quote is refused even in quotes, as `CONTRIBUTING.md` says.

Every line of a settings block that holds more than spaces is one setting written whole: its key at the start of the line, a colon straight after the key, then one or more spaces and its value, written in one of three ways: with no quotes; whole in single quotes, with an apostrophe inside written twice; or whole in double quotes, with no backslash inside. Spaces after the value do no harm. The build refuses a block that holds any other line, and names the line: a note (outside quotes, a `#` after a space or at the start of a line, and the words after it), whether after a value or on a line of its own; an escape in double quotes, such as `\u014d`; a value written over more than one line; and a line that only continues another.

So write each setting once, on one line of its own, and type every character itself. A value that holds a `#` after a space goes whole in quotes, where the `#` is part of the value. Keep a long value on its one line: never break a summary or a description over two lines.

## File names

A worksheet page lives in `docs/description/` and is named after its worksheet in lower case: `replanting.md`, `plunits.md`.

One worksheet is itself named `Index`. Its page is `docs/description/index-sheet.md`, because `docs/description/index.md` is the overview of the whole workbook.

Claude asks for a page or a procedure by a name, and no two may share one: the build refuses the second. A worksheet page's name is `sheet_` followed by its worksheet's name, a procedure's is its folder's name, and that of any other page but the home page and the start text is `guide_` followed by its file's name without `.md`, or by its folder's name for an `index.md`. In each, capitals are read as small letters and every run of spaces and hyphens as one underscore. So two pages that name one worksheet are refused, and so are a page whose `sheet` is `REPLANTING` beside one whose `sheet` is `Replanting`, a folder `check_replanting` beside `check-replanting`, and two files `intro.md` in two folders.

## The start text

One page is handed to Claude before any other: `docs/skills/start.md`. It holds the rules Claude works by for the whole conversation, whatever the worksheet.

Claude is handed it when it calls the Tigermoth tool with no name, or with `start`, `list` or `help`. The list of everything the tool returns follows it. That list is made from the settings of the pages and of the procedures: the name Claude asks for, with the `summary` or the `description`. It is not written in any file.

- Its settings are those of any page, without `sheet`.
- It must have a line in the menu, as every page must; keep that line under "Working with Claude", so that a reader can see the rules Claude works by.
- Where it relies on a rule of the workbook or of the product, it names the page that states the rule.

## The home page

`docs/index.md` is the home page of the website. It is written for a visitor of the website, and it is not handed to Claude.

## A page kept outside this repository

The maintainer keeps some pages outside this repository: a draft until it is ready, and a page that Claude is handed but the website does not show yet. A page here may link to one of the second kind: on the website the link's words stay and the link goes, followed by "(not shown on this site yet)"; in the local preview the link leads nowhere, and MkDocs warns of it. A page here cannot stand at the path of a page of either kind: the build refuses it and names the path.

## Procedures for Claude

A procedure is a set of step-by-step instructions that Claude carries out for one whole task, on the workbook that is open. Keep it in its own folder under `docs/skills/`, in a file named `SKILL.md`: the build takes any file of that name under `docs/` for a procedure, wherever its folder stands. Claude asks for it by the folder's name, with its hyphens read as underscores: `docs/skills/check-replanting/SKILL.md` is `check_replanting`. Claude is handed the file whole. The folder may not be named `start`, `list` or `help`, in capitals or small letters: those three words are the Tigermoth tool's own.

Every procedure has the same settings and the same headings, in the same order.

### Its settings

```
---
name: tigermoth-check-replanting
description: One or two sentences that say what the procedure does and whether it changes the workbook.
changes_workbook: "no"
---
```

| Setting | Meaning |
|---|---|
| `name` | `tigermoth-` followed by the folder's name. |
| `description` | One or two sentences, counted by their marks: one or two of `.`, `!` and `?`, each followed by a space or standing last. Write "for example", not "e.g.", which counts as one when a space follows it. Say what the procedure does, and whether it changes the workbook. It is the line Claude sees for the procedure in the list of everything the tool returns. |
| `changes_workbook` | `"no"` for a procedure that only reads the workbook, `"yes"` for one that writes to it, in quotes: without them YAML reads the word as false or true, and the build refuses it. The list gives it beside the description. |

### Its headings

A procedure has one first-level heading, its title, with no text between it and the first second-level heading. Then come exactly these second-level headings, in this order. Smaller headings may be used inside any of them, and between the title and the first of them, but not one whose words hold "expect", even inside another word such as "Unexpected": a procedure says what to report, never what result to expect. Write every heading as a line that begins with one to six `#` signs and a single space, never by underlining its words with `=` or `-`: the build does not take a line written otherwise for a heading.

| Heading | What goes under it |
|---|---|
| `## What this does` | The task in a few sentences: what Claude will report, and whether the workbook changes. |
| `## Before you start` | The pages Claude must hold before it begins, and the case in which there is nothing to do. |
| `## Read` | What to read from the workbook, in as few reads as possible. |
| `## Work it out` | The steps of the work, in order. |
| `## The plan and the user's yes` | Only in a procedure that changes the workbook. The whole plan, shown once: everything that will be written, the worksheets that will be created included. Then one yes from the user. |
| `## Write` | Only in a procedure that changes the workbook. How to write what the user agreed to. |
| `## Verify` | Only in a procedure that changes the workbook. Read back what was written and compare it with the plan. |
| `## Report` | What to tell the user, in order. |
| `## Stop and ask` | When to stop and ask the user instead of going on. |

### What a procedure does not say

- A rule that no page states. A procedure applies the rules of the worksheet pages and adds none: every rule it applies is stated on a page that it names, for example `sheet_replanting`.
- The name of a tool. Claude's own tool for reading and writing the workbook is called "your Excel tool", and the build refuses the words "Excel tool", written on one line with one space between them, in any capitals and even inside a longer word such as "Excel toolbar", anywhere but right after "your" and a space, that word in any capitals.
- The result to expect. A procedure says what to report, never what the answer should be.

## The skill for Claude

One more file is written for Claude, and it is neither a page nor a procedure: the skill in `claude-skill/tigermoth/SKILL.md`. It tells Claude when to use the Tigermoth connector, and to fetch Tigermoth's own page or procedure before it works on a workbook. The Tigermoth connector offers it to Claude as a skill, and the same file, packed as a ZIP, is the skill a user can install in Claude by hand.

- A skill lives in its own folder under `claude-skill/`, in a file named `SKILL.md`, and that file is the only one in the folder.
- It starts with a block of settings with two settings: `name`, the name of its folder, made of the small letters a to z and the digits 0 to 9 with single hyphens between them, at most 64 characters, and not `start`, `list` or `help`; and `description`, at most 1,024 characters, which says what the skill does and when Claude should use it.
- The whole file is at most 100 KB (100,000 bytes).
- It is not a page of the website, and it names no page. Claude cannot ask the Tigermoth tool for it by name, and the list of everything the tool returns does not name it.

## Length

Claude is handed the facts and its own part whole, every time, so they are worth keeping tight: aim for about 20,000 characters together, with the settings and the title. That figure is a guide, not a wall. Write the information down plainly and completely, and never drop or squeeze a fact to meet it. If a page grows well past it, say so in your pull request: a self-contained topic can then be moved to a page of its own.

Keep the people's part under about 12,000 characters, and any other page under about 24,000. Above those figures the check only warns. It fails at one line, above 40,000 characters, for what Claude is handed every time, the facts and its own part with the settings and the title, and for any other page; the people's part, which Claude is handed only when it asks for the explanation, is never failed for its length.

## Examples and data

Examples come from the template workbook that ships with the product, or are small and made up. Never use real forest data, and never name a real company, workbook or person.
