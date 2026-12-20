---
title: Working with Claude
product_version: "5.0"
page_status: published
summary: How Claude uses these pages and the step-by-step procedures when it works on a workbook in Excel.
---

# Working with Claude

Claude can work on a Standard Forest Description workbook that is open in Excel. Three kinds of text from this documentation help it do that well.

## The start text

When Claude asks the Tigermoth tool what it holds, it is handed [the start text](start.md): the rules it works by for the whole conversation, whatever the worksheet, followed by the list of every page and procedure it can ask for.

## Worksheet pages

Claude is handed two parts of a worksheet page in [The workbook](../description/index.md). The first is the facts: what the worksheet means, what the product accepts and refuses, and how the worksheet depends on the others. The second is the page's last section, "For Claude: working on this sheet", a procedure that says what to read first, what to ask you before it changes anything, and what to verify after an edit.

The part of the page written for you, the explanation, is handed to Claude only when it asks for it, for example when you ask why a worksheet works as it does.

## Procedures

A procedure is a set of step-by-step instructions for one whole task. Claude is handed the procedure word for word and carries it out on the workbook that is open in Excel.

| Procedure | What it does | Changes the workbook? |
|---|---|---|
| [Check the replanting options](check-replanting/SKILL.md) | Reports the rows that stop the description from being run or that offer nothing, the planning units left with nowhere to be replanted in some or all periods, and those whose area leaves the estate at clearfell in some or all periods. | No. It only reads. |
| [Make a generic allocation model](allocation-model/SKILL.md) | Adds a generic allocation model: `Allocation` rows, a `Generic` column on `Transport`, and `Generic` rows on `Price`. | Yes. |

The procedure pages are written for Claude rather than for a human reader, so they are terse and precise. They are shown here so that you can see exactly what Claude is asked to do.

## Good practice

- Keep a copy of your workbook before you ask Claude to change it.
- Ask Claude to tell you what it is about to change, and to wait for your answer, before it writes to a worksheet.
- After a change, ask Claude to read back what it wrote and to compare it with the rules on the worksheet's page.
