---
title: The Standard Forest Description workbook
product_version: "5.0"
page_status: published
summary: Overview of the workbook - its worksheets in the order of the template, which have a page, and how the product checks a workbook on import.
---

# The Standard Forest Description workbook

The Standard Forest Description is a single Excel workbook that describes a forest estate for Tigermoth. Each worksheet holds one subject. You build the workbook on the layout of the template that ships with the product, save it as an `.xlsb` file, and import it. The file's name becomes the description's name in the product.

A useful way to think of the workbook is as the forest owner's best understanding of the forest at one date: what is planted where, how it grows, what it costs, how it will be managed, and where the wood can go.

## The worksheets

The worksheets run from left to right, from the data that changes least (areas and planting years) to the data that changes most (markets and prices). The table lists them in the order of the template. The template shows every worksheet; a smaller description does not need them all.

| Order | Worksheet | Subject | Page |
|---|---|---|---|
| 1 | `Plunits` | The planning units, and the groups used to select them on the other worksheets. | [Plunits](plunits.md) |
| 2 | `Tending` | Costs by age, by convention for establishment and tending. | Not yet |
| 3 | `Regime` | Costs and thinning yields by age, by convention for each silvicultural regime. | Not yet |
| 4 | `Croptype` | Clearfell yields by age. | Not yet |
| 5 | `Cost` | Costs at clearfell, by convention for harvesting. | Not yet |
| 6 | `Carbon` | Carbon stored and released, by age. | Not yet |
| 7 | `Management` | Alternative data for planning units of the current rotation. | Not yet |
| 8 | `Silviculture` | Transfers: area the model may move from one planning unit to another at the outset of period 1. | Not yet |
| 9 | `Other` | | Not yet |
| 10 | `Replanting` | The replanting options of each planning unit when it is clearfelled. | [Replanting](replanting.md) |
| 11 | `Rotation` | The youngest and oldest ages at which a planning unit may be clearfelled. | Not yet |
| 12 | `Harvesting` | Least and greatest volumes or areas to be harvested in given periods. | Not yet |
| 13 | `Smoothing` | Limits on how much the harvest may change from one period to the next. | Not yet |
| 14 | `Residue` | Residue products that arise when logs are processed at a destination. | Not yet |
| 15 | `Production` | | Not yet |
| 16 | `Transport` | The cost of delivering wood from each origin to each destination. | Not yet |
| 17 | `Distance` | The distance from each origin to each destination. | Not yet |
| 18 | `Allocation` | Which products may go to which destinations. | Not yet |
| 19 | `Balancing` | | Not yet |
| 20 | `Price` | Prices by destination, species and log grade. | Not yet |
| 21 | `Index` | | Not yet |

In the template, the tabs of two worksheets are named `#Management` and `#Production`. The product looks for each worksheet by its name, so a worksheet whose tab name starts with `#` is not read. Remove the `#` from the tab name to bring such a worksheet into use.

One worksheet is itself named `Index`. This overview page is not the page of that worksheet.

Two optional worksheets are not in the template. They share one layout.

| Worksheet | Subject | Page |
|---|---|---|
| `Transfer` | Replaces `Silviculture` when the workbook holds one, and adds a limit on the area each row moves. | Not yet |
| `Damage` | For risk analysis: where damaged area moves, and the transfers offered to every rolled model. | In preparation |

Six worksheets are required: `Plunits`, `Tending`, `Regime`, `Croptype`, `Cost` and `Carbon`. A workbook that lacks one of them is not imported.

Every worksheet page is laid out in the same three parts: the facts of the worksheet (its columns, how its rows are read, its checks and an example), an explanation written for people (how to think about the worksheet, the example step by step and the common mistakes), and last a procedure written for Claude. A rule is stated once, in the facts; the other two parts explain it and apply it.

## Layout shared by the worksheets

On the worksheets described so far:

- cell `B2` holds the worksheet's title, by convention. It can be any text: nothing in rows 1 to 3 or in column `A` is read by the product;
- row 4 holds the column headings;
- the data starts in row 5, in column `B`;
- the columns are recognised by their position, not by their heading, so do not insert a column before column `B`, do not insert a row above row 4, and do not move the columns.

## Planning units, groups and attributes

The `Plunits` worksheet lists the planning units ("plunits"). It also defines groups: each group is a column whose heading in row 4 is the group's name and whose cells hold, for each planning unit, an attribute of that group. Other worksheets select planning units by naming a group and one of its attributes. One group and attribute pair can select many planning units at once.

## How Plunits, Replanting and Damage depend on each other

These three worksheets show the pattern that holds across the workbook: `Plunits` defines the names, and the other worksheets use them.

- **`Plunits` comes first.** It names the planning units and defines the groups and their attributes. It refers to neither of the other two.
- **`Replanting` selects by those names.** Each of its rows names an origin and a destination as a group and an attribute from `Plunits`. It says what a planning unit may be replanted into when it is clearfelled.
- **`Damage` selects by those names too.** Each of its rows names an origin and a destination in the same way. It is used by risk analysis, and says where damaged area goes.
- **A destination is a row of `Plunits`.** A planning unit that only receives area, from replanting or from damage, is listed on `Plunits` with a blank `Area` and a blank `Year`, and with its species, its origin and its class names filled in.
- **`Bareland` is built in.** With the group `Plunit`, the attribute `Bareland` stands for land outside the planted estate. On `Replanting` it can be an origin (new land) or a destination (land leaving the estate); on `Damage` it can be a destination.
- **The two differ in how they select.** On `Replanting` a row offers every planning unit of its origin selection every planning unit of its destination selection, and the order of the rows does not matter. On `Damage`, the rows that move damaged area are tried from the top and the first that fits is used, so their order matters.

Two consequences follow.

- **Work in that order.** Settle the planning units and the groups on `Plunits` before writing rows on the other two. A group made for the purpose, with attributes only on the planning units you mean to select, keeps the rows on the other worksheets few and easy to read.
- **A change on `Plunits` travels.** If a planning unit, a group heading or an attribute is renamed or removed, the rows on `Replanting` and `Damage` that used the old name stop matching. The product reports each one as an error when the workbook is imported, on the worksheet where the name is used: WBC-018 on `Replanting`, WBC-026 on `Damage`.

## What the product checks when you import a workbook

When you import a workbook, the product validates it and gives one of four verdicts.

| Verdict | Meaning |
|---|---|
| PASS | Nothing was found. The description is listed without further notice. |
| WARNING | Something looks wrong but does not stop you. The description can still be run. |
| ERROR | The description cannot be run until a corrected workbook is imported over it. |
| HALT | The workbook is not imported at all. A workbook that lacks a required worksheet gets this verdict (WBC-000). |

Each finding names the worksheet, the cells and a way to fix it. The findings are also written to a log that the product keeps with the description. Every check has an identifier such as `WBC-018`; each worksheet page lists the checks that concern its worksheet.
