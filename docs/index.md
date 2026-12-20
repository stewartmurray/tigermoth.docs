---
title: Tigermoth documentation
product_version: "5.0"
page_status: published
summary: Start here - what these pages cover, how they are organised, and how Claude uses them.
---

# Tigermoth documentation

These pages explain the Standard Forest Description workbook: the Excel workbook in which you describe a forest estate for Tigermoth, one worksheet per subject.

For each worksheet you will find:

- what the worksheet is for, and what happens when it is absent;
- what every column means and which values it takes;
- how the rows are read;
- how the worksheet depends on the other worksheets;
- the checks the product makes, with each message as the product shows it, what it means and how to fix it;
- common mistakes, and a worked example.

## Where to start

- [The workbook](description/index.md) - the worksheets in the order of the template, and the rules they all share.
- [Plunits](description/plunits.md) - the planning units, and the groups the other worksheets select them by.
- [Replanting](description/replanting.md) - the replanting options of each planning unit.
- [Working with Claude](skills/index.md) - how Claude uses these pages when it works on your workbook in Excel.

## One set of pages, two readers

Apart from this home page, every page here is a plain text file with two readers: you, on this website, and Claude, when you connect it to Tigermoth and ask it to check or fill in a worksheet. When Claude asks Tigermoth what it holds, it is handed [the rules it works by](skills/start.md) and the list of every page and procedure it can ask for.

A worksheet page therefore has three parts. The facts are written once, for both readers. The explanation (how to think about the worksheet, its example step by step, the common mistakes) is written for you, and Claude is handed it only when it asks. The last section is a procedure written for Claude: what to read first, what to ask you before changing anything, and what to verify afterwards. The website shows all three, so nothing Claude is told is hidden from you.

## Help improve these pages

If something here is wrong, unclear or missing, you can propose a change. Every proposal is reviewed by the maintainer before it is published. The repository that holds these pages explains how in its `CONTRIBUTING.md` file.
