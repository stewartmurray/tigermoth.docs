# Contributing to the Tigermoth documentation

Thank you for helping to improve these pages. Corrections, clearer wording, better examples and new pages are all welcome.

## How a change is proposed

1. Make your own copy of this repository (a fork) and create a branch in it.
2. Edit the page, or add a new one, following `PAGE-FORMAT.md`.
3. Preview the result on your own computer (two commands, see `README.md`) and read the page as your change will appear, but for a link to a page that the website does not show yet, which leads nowhere in the preview (`PAGE-FORMAT.md` says how the website shows it).
4. Open a pull request against the `main` branch. In its description, say what you changed and why, and how you know it is right: for example, the message the product showed you, or the cells you entered and what happened.

For a small correction you can also use the edit button on the file's page in the repository, which makes the fork, the branch and the pull request for you.

## How a change is reviewed

The maintainer reads every pull request, and only the maintainer approves and merges. A proposal may be accepted as it is, edited before it is accepted, or declined. Each statement about what the product does is checked against the product before it is published, so a review can take some time. Nothing reaches the website or the Tigermoth connector for Claude until it has been approved.

The maintainer also checks the wording of every change against what does not belong here, so a sentence that looks harmless can be returned; the maintainer then says which sentence to re-word.

## What belongs here

- What a worksheet, a column or a cell means, and what values it takes.
- What the product accepts, what it warns about and what it refuses, with the message exactly as the product shows it.
- How the worksheets depend on each other.
- How to find and fix an error in a workbook.
- How to fill in a worksheet when you have only part of the data.
- Worked examples, taken from the template workbook that ships with the product or made up for the purpose and kept small.
- Procedures that Claude can follow in Excel for a whole task.
- The skill for Claude, which tells Claude when to use the Tigermoth connector, in the form of `PAGE-FORMAT.md`.

## What does not belong here

- Your own or anyone else's forest data: no real stand records, areas, prices, company names, workbook names or people's names. Make up a small example instead.
- How the product works inside. These pages describe what you can see in the workbook and on the screen, and nothing beyond that.
- Installation, licensing, pricing or support arrangements.
- Behaviour you have heard about but cannot see in the version you have installed.
- Instructions that apply only to the earlier Tigermoth application.
- Advertising, or links to other products and services.
- A picture, a font or anything else that the website would fetch from another site. No picture is accepted for now.

## The page format

Every worksheet page is one file in three parts: the facts, written once for both readers; an explanation written for people; and a procedure written for Claude. A rule of the workbook or of the product is stated once, in the facts, and the other two parts explain and apply it. Every worksheet page also has the same headings in the same order and a short block of settings at the top, and uses plain Markdown. The format is written down once, in `PAGE-FORMAT.md`. Please read it before you write.

## What the build refuses

The website and the Tigermoth connector are built from this repository by a build that reads it as plain text and obeys nothing in it. It refuses a change that brings:

- an HTML tag, comment or declaration outside code (a `<` followed by one of the letters a to z or A to Z, or by `/`, `!` or `?`). A code span that ends on the line where it begins is code, but where a run of backticks finds no run of as many backticks after it on its line, the rest of that line, from that run on, is not code to the build. A fenced block is code too, which only a file outside `docs/` may hold: the lines between two lines that begin with three backticks, or with three tildes, and hold nothing else, though the first may also name a language, mark lines with `hl_lines="1"` or hold words in curly braces, such as `{.python}`. Lines indented by four spaces are not code to the build, nor is a code span that ends on a later line, so a tag in them is refused;
- a picture, and with it any `!` written right before a `[` outside code, as in `It is done![1]`, because a picture begins that way;
- a link outside code whose address is neither an address that begins `https://` nor a path made of the letters a to z and A to Z, the digits 0 to 9, `.`, `_`, `/` and `-` that does not begin with `/` and holds no `//`, with or without a `#` part after it made of those letters and digits and `.`, `_` and `-`. So an address that begins `http://`, `mailto:` or `HTTPS://` is refused, and so is a path or a `#` part that holds any other character. The build reads a link's address on the line of the `](` before it, and not an address that begins on the next line; but in a file under `docs/` it also reads the page the website builds, and there it refuses a link to an address that begins with `/` or `\`, or with a scheme and a colon, such as `http:` or `mailto:`, unless it begins `https://` in any capitals, wherever the address was written;
- in a file under `docs/`, a link outside code, written `[words](path)`, by a path that leads anywhere but: to a page under `docs/`, by its path from the file that holds the link, such as `plunits.md` or `../skills/start.md`, with or without a `#` part after it; to a heading of the same page, by a `#` part alone; or to a page that Claude is handed but the website does not show yet (`PAGE-FORMAT.md` says how such a link is shown). A `#` part is `#` and a heading's words as the site writes them, such as `#how-the-rows-are-read` for the heading "How the rows are read", and the build does not check that the heading is there. So a link written that way from a file under `docs/` to `README.md` or any other file outside `docs/`, to a folder, to a draft or to a page that is not there is refused; a link written by reference, `[words][name]` with a line `[name]: path`, is not read for this. In the skill and in `CONTRIBUTING.md`, `PAGE-FORMAT.md` and `README.md`, the build does not check where a path leads;
- anywhere in the repository, a file marked as a program (executable) or a symbolic link to another file; under `docs/` or `claude-skill/`, a file whose name does not end in `.md`, those three characters in small letters, so `.MD` is refused; and a file whose name ends in `.md` that is not text in UTF-8, or that begins with a byte-order mark (which some editors put at the start of a file they save in UTF-8);
- at the top of the repository, any file but `.gitattributes`, `.gitignore`, `CONTRIBUTING.md`, `PAGE-FORMAT.md`, `README.md`, `mkdocs.yml` and `requirements.txt`, and any folder but `docs` and `claude-skill`;
- a file of more than 100,000 bytes, or a change after which the repository holds more than 200 files, or more than 1,000,000 bytes in all;
- a name of a file or a folder, but those seven files, that holds anything but the letters a to z and A to Z, the digits 0 to 9, `.`, `_` and `-`, that does not begin with a letter or a digit, or that ends with `.`; a name that Windows keeps for itself, alone or before a `.` (`CON`, `PRN`, `AUX`, `NUL`, `COM0` to `COM9` and `LPT0` to `LPT9`, in capitals or small letters, as in `aux.md`); two paths that differ only in capitals and small letters; or a path of more than 120 characters from the top of the repository (`docs/description/replanting.md` has 30);
- a page under `docs/templates/`, a folder the website leaves out, and a page named `README.md` anywhere under `docs/`, which the website does not build at the page's own address; a page named `readme.md`, in small letters, and a folder `templates` further down, such as `docs/notes/templates/`, are not refused;
- two pages that the website would show at one address, such as `description/replanting.md` and `description/replanting/index.md` under `docs/`, both shown at `description/replanting/`, also where the two addresses differ only in capitals and small letters, as with `description/Replanting/index.md`; and a page at the address of a page that the maintainer keeps outside this repository. The build names both pages and the address: keep one of the two;
- a change to what YAML reads from `mkdocs.yml`, other than its menu, or any change to `requirements.txt`, `.gitignore` or `.gitattributes`. A note in `mkdocs.yml` (a `#` after a space or at the start of a line, and the words after it) is not read, and a change to one is not refused;
- in the menu of `mkdocs.yml`: an item that is neither a line `- words: page`, where the page is a page's path from `docs/` such as `description/plunits.md`, nor a line `- words:` with the items of a second level indented under it, or with `[]` after it, which YAML reads as a list of none, so a line that names a web address, a folder or a page without words is refused; a page under `docs/` that has no line in it, a line that names a page that is not there or a page that another line names, a third level of items, or words of more than 100 characters; and a change that renames or removes the section "Working with Claude", under which the build adds a page kept outside this repository;
- in the menu of `mkdocs.yml`, these words, which YAML reads as something other than the words typed, unless they are put whole in single quotes, with an apostrophe inside them written twice, as in `- 'Plunits: the rows': description/plunits.md`: words that begin with one of `!` `#` `%` `'` `*` `,` `@` `[` `]` `{` `|` `}` or a backtick, or with `-`, `?` or `:` followed by a space; words that hold a colon followed by a space, or a space followed by `#`; words that are only `=`; and words that YAML reads as a number, a date or a time, such as `2026`, `-7`, `1.5`, `0x1F`, `.inf`, `2026-12-06` and `10:30`, as true or false, such as `Yes`, `no`, `ON`, `off` and `true`, or as nothing: `~`, `null`, `Null` or `NULL`. Words over two lines are refused even in quotes. An escape in double quotes, such as `\u014d`, is read as the letter it stands for, and is not refused;
- a page whose status is `draft`.

An honest page may not hold these either:

- a tab;
- a carriage return;
- a character that does not print, typed or written as a character reference, anywhere: in the text of a page, in code too, in its settings or in the menu. The joiners and the variation selectors are among them, so an emoji drawn with a variation selector or a joiner cannot be written, nor text that needs a joiner, as Persian and some of the scripts of India often do. In the text of a page, a reference to a character that prints, such as `&amp;` or `&lt;`, is accepted;
- in a setting at the top of a page, or in the words of the menu in `mkdocs.yml`: a `<`, a `>`, an `&` or a double quote (`"`), typed or written as a character reference or an escape (a setting is read as plain words, and the quotes around a whole value, as in `product_version: "5.0"`, are not part of it);
- a link to an `https://` address, written on the line of the `](` before it, that holds anything but a host of the letters a to z and A to Z, the digits 0 to 9, `.` and `-`, a path of those letters and digits and `.` `_` `~` `%` `/` `+` `-`, a query after `?` of those letters and digits and `.` `_` `~` `%` `=` `+` `-` (so not an `&`) and a part after `#` of those letters and digits and `.` `_` `~` `-`. Another letter is written in the path or the query as its code after `%`, as `M%C4%81ori` for Māori, and in the host as the host's `xn--` form, as `xn--mori-qsa` for māori;
- a setting at the top of the file that `PAGE-FORMAT.md` does not list for that kind of file.

## Terms

All rights in this documentation are reserved, and no licence is granted. Contributions are not accepted until the maintainer's terms for them stand in this section.
