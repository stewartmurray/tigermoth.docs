# Tigermoth documentation

This repository holds the user documentation for Tigermoth: what each worksheet of the Standard Forest Description workbook means, what the product accepts, warns about and refuses, how the worksheets depend on each other, and how to find and fix an error.

The pages here are plain Markdown files. Each page under `docs/` but the home page is used in two places:

- the documentation website, where people read them;
- the Tigermoth connector for Claude, which hands a page to Claude when you ask it to work on your workbook in Excel.

The home page, `docs/index.md`, is shown on the website and is not handed to Claude. The skill for Claude, in `claude-skill/`, is handed to Claude and is not a page of the website.

Because one file serves both, every page is written to be complete as plain text.

The website loads nothing from another site: it uses the fonts of the reader's own computer. Some pages are kept outside this repository by the maintainer; `PAGE-FORMAT.md` says what that means for a page here.

## What is here

| Folder or file | What it holds |
|---|---|
| `docs/index.md` | The home page. |
| `docs/description/` | One page per worksheet of the Standard Forest Description workbook, and an overview of the workbook. |
| `docs/skills/` | The start text, the rules Claude works by on a workbook; and step-by-step procedures that Claude follows for a whole task, such as checking the replanting options. |
| `claude-skill/tigermoth/` | The skill for Claude. The Tigermoth connector offers it to Claude, and the same file, packed as a ZIP, is the skill a user can install in Claude by hand. It has Claude fetch Tigermoth's own page or procedure from the connector before it works on a workbook. It is not a page of the website, and it names no page. |
| `mkdocs.yml` | The site's settings and its menu. A pull request may change the menu; the build fixes every other setting. |
| `CONTRIBUTING.md` | How to propose a change. |
| `PAGE-FORMAT.md` | The format every page, every procedure and the skill for Claude follow. |

## Previewing the site on your own computer

You need Python 3.11 or later. From this folder:

```
pip install -r requirements.txt
mkdocs serve
```

Then open `http://127.0.0.1:8000/` in your browser. The preview refreshes as you save a file.

## Proposing a change

Anyone may propose a correction or an addition. See `CONTRIBUTING.md`. Every change is reviewed and approved by the maintainer before it is published.

## Terms

See the terms section of `CONTRIBUTING.md`.
