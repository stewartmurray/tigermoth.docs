---
title: Replanting
sheet: Replanting
product_version: "5.0"
page_status: published
summary: The replanting options of each planning unit at clearfell - origins, destinations, limits in ha or %, the replanting lag, land entering or leaving.
---

# Replanting

## What this sheet is for

The `Replanting` worksheet says what a planning unit may be replanted into when it is clearfelled. Each row offers the planning units of an origin selection one or more destination planning units. A row can also limit how much area takes that road, and set the replanting lag of the destination.

The future rotation is whatever is established after a clearfell. The current rotation is what stood before the first one: the planning units that carry an area on the `Plunits` worksheet at the start of the model. The same rows are used again at every later clearfell, so they also lead from each future rotation into the one after it.

The worksheet is optional.

- With no `Replanting` worksheet, every planning unit is replanted into itself when it is clearfelled.
- With a `Replanting` worksheet, a planning unit that no row selects as an origin is still replanted into itself, in every period. Its lag is 1 unless a row gives it a lag of 2 or more: see "The replanting lag".
- A planning unit that at least one row selects as an origin has only the options its rows give it. It is no longer replanted into itself unless a row says so.

The third rule holds whatever the row's quantity or periods are, even for a row whose periods do not cover the whole model. So give every origin an option for every period of the model: in a period without one, the planning unit has nowhere to be replanted.

`Silviculture` is a different worksheet. It holds transfers: area the model may move from one planning unit to another at the outset of period 1. `Replanting` describes what happens at clearfell.

## How to think about this sheet

Picture the worksheet as a map of the roads that area may take at clearfell. A row opens roads from one set of planning units to another. The optimiser then decides how much area takes each open road. Your part is to open the roads that make sense on the ground, and to narrow a road only where something outside the model has already decided the answer.

**Sort the planning units into two rotations first.** Before you write a row, look at `Plunits` and separate the planning units that carry area at the start of the model from those that exist only to receive area later. The decision that matters is made once, at the first clearfell: which crop and regime should follow the stand that is there today? A detailed description of today's forest usually holds everything needed to decide that well. Offering the whole choice again at every later clearfell adds little, because the answer has already been found, and it costs a great deal: every option multiplies with the ones before it. A model that is slow to build and to solve is very often one that carries replanting options nobody would ever use. That is the reasoning behind the recommended pattern, which "The example" sets out beside the template's rows.

!!! tip "The rule that catches people out"
    Naming a planning unit as an origin is a commitment: from then on the worksheet decides where its area goes, not the default. Read the third rule under "What this sheet is for" twice, and cover every period of the model for every origin you name.

**`Replanting` or `Silviculture`?** The two worksheets are easy to confuse, because both move area between planning units. A rule of thumb: if the question is "what do we establish after harvest?", it belongs here. If it is about moving area that stands today from one planning unit to another, it belongs on `Silviculture`.

**Leave the limit open unless you have a reason.** Most rows in most workbooks read `> 0 ha`, and that is deliberate: the road is open and the optimiser weighs it on its merits. Use an area or a share only when the answer is fixed outside the model, for example land that must be given up, or a split the business has committed to. "Reading Equality, Quantity and Unit together" says what each combination does and what a share costs.

**The lag is about the calendar.** With the default lag, a stand clearfelled in June 2024 is established in June 2025 and is one year old in June 2026. With a lag of 0 it is established in June 2024; with a lag of 2, in June 2026. Most models keep the default throughout. A lag of 0 is usually chosen where the main species is a fast-growing hardwood that is established again straight after harvest. Because the lag is set for the destination and not for the row, anything more subtle, such as an average lag of eighteen months, is modelled with two destination planning units; the example shows how.

**Land in, land out.** `Bareland` is how you tell the model that the planted estate grows or shrinks: a purchase or a new planting on one side, land handed back or retired on the other. "Land entering and leaving the estate" has the rules.

## The columns

By convention cell `B2` holds a title. It can be any text: nothing in rows 1 to 3 or in column `A` is read by the product. Row 4 holds the headings, and the data starts in row 5, in column `B`. The columns are recognised by their position, so do not insert a column before column `B`, do not insert a row above row 4, and do not move the columns.

| Column | Heading | Meaning | Allowed values | Required |
|---|---|---|---|---|
| `B` | `Start` | The first period the row applies to. | A whole number. A value below 1 is read as 1. | Yes |
| `C` | `End` | The last period the row applies to. | A whole number, not less than `Start`. A value beyond the last period of the model is read as the last period. | Yes |
| `D` | `Type` | How the limit is applied. `Period`: in each period from `Start` to `End`. `Total`: to the sum over those periods. | Exactly `Period` or `Total`, capitalised this way. | Yes |
| `E` | `Origin Group` | The group used to select the planning units being clearfelled. | A group heading from row 4 of `Plunits`, or a built-in group such as `Plunit`, `Species` or `Origin`. Letter case is ignored. | Yes |
| `F` | `Origin Attribute` | The attribute of that group that selects the origin planning units. | A value from that group's column on `Plunits`. With the group `Plunit`, the name of one planning unit, or `Bareland`. | Yes |
| `G` | `Dest Group` | The group used to select the planning units that may be established. | As for `Origin Group`. | Yes |
| `H` | `Dest Attribute` | The attribute of that group that selects the destination planning units. | As for `Origin Attribute`. | Yes |
| `I` | `Equality` | The sense of the limit: `>` at least, `<` at most, `=` exactly. | `>`, `<` or `=`. Only the first character is read. | Yes. By convention `>`. |
| `J` | `Quantity` | The size of the limit. | A number. By convention 0. A blank is read as 0. | Yes |
| `K` | `Unit` | What the quantity measures: an area in hectares, or a percentage. | `ha` or `%`. Only `%`, written exactly so, is taken as a percentage. Anything else, a blank included, is taken as hectares. | Yes. By convention `ha`. |
| `L` | `Lag` | The replanting lag of the destination planning units: the number of periods between clearfell and establishment (age 0). | A whole number, 0 or more. A blank is read as 1. | No |
| `M` | (none) | Not used. | | No |
| `N` | `Optional Comments` | Your own notes. Not read by the product. | Any text. | No |

### Reading Equality, Quantity and Unit together

The three cells are read as one phrase.

- `> 0 ha` is the convention for a row that only offers an option. It sets no limit: the option is simply available, and the optimiser is free to use it or not.
- With `ha` and a quantity other than 0, the area replanted from the origin selection into the destination selection must be at least (`>`), at most (`<`) or exactly (`=`) that many hectares: in each period for `Period`, or summed over the periods for `Total`.
- With `%`, the quantity is a share: the area the origin selection replants into the destination selection, as a percentage of all the area the origin selection replants in the same periods. The share is measured over the origin selection as a whole, not for each planning unit in it. Area sent to `Bareland` is not counted in "all the area the origin replants", unless the destination of the row is itself `Bareland`.
- A quantity of 0 with `>` or `<` sets no limit. Only `= 0` does: it holds the area at exactly zero.

A share earns its place only where clearfelled area really has to be divided between destinations. Everywhere else, leave the three cells at `> 0 ha`. The reason is the size of the model: a `%` row generates additional linear programming constraints, and a row that reads `> 0 ha` generates none. A planning unit with one replanting option, in particular, gains nothing from `= 100 %`, because `> 0 ha` already sends all of its area there.

Enter a percentage as a plain number: 50 means 50 %. A cell that Excel formats as a percentage and shows as 50% holds 0.5, and is read as half of one percent.

### The replanting lag

- A blank or 1 is the default: establishment occurs the year after clearfell.
- 0 means establishment occurs in the year of clearfell, and so do the age 0 costs.
- 2 delays establishment by one year more than the default, and so on.

The lag belongs to the destination planning unit, not to the row. A planning unit has one lag for the whole model; it cannot be different in different periods. So give each destination planning unit a single lag, the same on every row that names it. A lag on a row from `Bareland` becomes the lag of that destination planning unit, so it also applies each time that planning unit is replanted later. For a lag of 0, the next paragraph applies as well.

A planning unit that no row selects as an origin is replanted into itself with the default lag of 1. A lag of 2 or more that a row gives it is kept. A lag of 0 that a row from another origin gives it, a row from `Bareland` included, is not reliable: the default's 1 can take its place. To give such a planning unit a lag of 0, write a row of its own: `Plunit` and its name as the origin, `Plunit` and its name as the destination, `Start` 1, `End` the last period of the model, `Type` `Period`, `> 0 ha`, `Lag` 0. It is then replanted into itself with a lag of 0. Write this row only for a planning unit that no other row selects as an origin: one that a row already selects as an origin has no default, so it needs no such row, and the row would add the option of replanting into itself, which its rows had not given it.

## How the rows are read

- A row is read only if its `Start` cell (column `B`) is not blank and does not begin with `#`. Blank rows may be used to separate blocks of rows, and a `#` typed in front of `Start` switches a row off without deleting it.
- The rows are not prioritised, and their order does not matter. Every row adds options; the options of all the rows are taken together. A planning unit can end up with many replanting options, and the optimiser chooses among them within the limits you set.
- A row offers every planning unit of the origin selection every planning unit of the destination selection. A row from `Species` `Radiata` to `Species` `Radiata` therefore lets any radiata planning unit be replanted into any other, not each one into itself.
- `Start` and `End` bound both things: the periods in which the option exists, and the periods to which the limit applies.
- A row whose `Start` is after its `End`, or after the last period of the model, offers nothing. Its origin planning units still count as "selected as an origin", and so still lose the default of replanting into themselves.
- Two identical rows count as one.
- A planning unit that is only ever a destination keeps the default of replanting into itself at its own next clearfell.

### Land entering and leaving the estate

`Bareland` is a built-in attribute of the built-in group `Plunit`. It stands for land outside the planted estate.

- `Plunit` and `Bareland` as the origin brings new land into the estate: the row's quantity of area is established in the destination planning unit in the row's periods. Such a row normally reads `=` with an area in `ha`.
- `Plunit` and `Bareland` as the destination takes area out of the estate when it is clearfelled: the area is not replanted.

## How it depends on other sheets

- `Plunits`: all four names on a row are looked up there. The names are matched without regard to letter case. If a group heading or an attribute is renamed or removed on `Plunits`, the rows here that use it stop matching and the product reports an error (see the checks below).
- `Plunits` again: a destination must be a planning unit that exists on `Plunits`. The planning units of the future rotation are rows on `Plunits` like any other.
- The cost and yield worksheets (`Tending`, `Regime`, `Croptype`, `Cost`, `Carbon`): the lag moves establishment, so it also moves everything that is tied to the age of the destination planning unit, starting with the age 0 costs.
- The procedure [Check the replanting options](../skills/check-replanting/SKILL.md) reads this worksheet together with `Plunits` and reports the rows that stop the description from being run or that offer nothing, the planning units left with nowhere to be replanted in some or all periods, and those whose area leaves the estate at clearfell in some or all periods.

## The checks the product makes

The product checks the workbook when you import it. A finding of class ERROR lets the import finish but stops the description from being run until a corrected workbook is imported over it. Each finding gives the check's identifier, the cell, a message and a fix.

Two checks apply to this worksheet.

### WBC-018 - Replanting references an unknown Group/Attribute or Type (ERROR)

| Message | What it means | How to fix it |
|---|---|---|
| `'<group>' on row <row> is not a Group defined on the Plunits sheet, so the description cannot be processed.` | The text in `Origin Group` or `Dest Group` is neither a heading in row 4 of `Plunits` nor a built-in group. The finding points at the cell. | The product's fix: `Use one of the Plunits sheet's group headers (or a built-in group such as Plunit) and submit the workbook again.` Look for a misspelling, or a heading that was renamed on `Plunits`. |
| `The Attribute '<attribute>' on row <row> is not a member of the Group '<group>', so the description cannot be processed.` | The group exists, but the text in `Origin Attribute` or `Dest Attribute` does not appear in that group's column on `Plunits`. | The product's fix: `Use a value that appears in that group's Plunits column (or 'Bareland' for regeneration targets) and submit the workbook again.` `Bareland` is valid only with the group `Plunit`. |
| `The period Type '<text>' on row <row> is not recognized - it must be exactly 'Period' or 'Total' (capitalized this way), so the description cannot be processed.` | The `Type` cell holds something else, for example `period`, `PERIOD` or a blank. | The product's fix: `Set the Type entry to Period or Total and submit the workbook again.` |

While a group is unknown, the attribute beside it is not checked. Fix the group, import again, and a second finding may appear for the attribute.

A column inserted from `C` to `H` puts the wrong text into `Type` or into a group or attribute cell, and the product reports it (WBC-018).

### WBC-001 - Cached Excel error values in recognized sheet data (ERROR)

This check applies to every worksheet. On this one it covers row 4 downward, as far right as the last heading in row 4.

| Message | What it means | How to fix it |
|---|---|---|
| `The cell holds the Excel error value <error>, not data; imported as-is it becomes the number <number>.` | A cell shows an Excel error such as `#N/A` or `#REF!`, usually because a formula or a lookup behind it failed. | The product's fix: `Open the workbook in Excel, repair the formula or lookup behind the error (or type the intended value), and submit the workbook again.` |

### When you edit the worksheet in the product

On the **EDIT** tab, in a copy of a scenario, the product refuses an entry it cannot accept and says why. Each message starts with the cell, for example `Replanting!D7:`.

| Message | When |
|---|---|
| `'<text>' is not a whole number (Start).` | `Start` or `End` (the message names the column) is not a whole number. |
| `'<text>' is not a valid Type (expected Period, Total; capitalized exactly this way).` | `Type` is not exactly `Period` or `Total`. |
| `Type is required on a data row - pick a value instead of clearing it.` | You tried to clear `Type` on a row that is read. |
| `'<text>' is not an existing group - pick one from the list.` | A group cell holds a name that is not a group. |
| `the attribute is locked while its Group is blank or invalid.` | You tried to enter an attribute before its group is valid. |
| `'<text>' is not a member of group '<group>'.` | The attribute is not in that group. |
| `'<text>' is not a number (Quantity).` | `Quantity` or `Lag` (the message names the column) is not a number. |
| `Rows append at the bottom only (the next empty row).` | New rows can be added only directly below the last row. |
| `Rows 1-4 are locked (headers).` | The title and the headings cannot be edited. |

`Equality` and `Unit` accept any text on the **EDIT** tab, so the cautions of the next section apply there too.

## What the product does not check

Nothing below is reported when the workbook is imported, so check these yourself.

- Text in `Start`, `End`, `Quantity` or `Lag`. It is not refused. Text in `Start` is read as 1; text in `End`, `Quantity` or `Lag` is read as 0. A row whose `End` reads as 0 offers nothing.
- A `Start` that is after its `End`.
- `Equality`. A blank, or a character other than `>`, `<` or `=`, on a row whose quantity is not 0 is not reported on import and can stop the run later.
- `Unit`. `percent`, `pct` or a blank silently turns a share into an area.
- Whether every planning unit that is selected as an origin has an option in every period.
- Limits that contradict each other, such as two `=` shares for the same origin and periods that add up to more than 100.
- Some inserted columns. A column inserted at `I`, `J`, `K` or `L` shifts the limit and the lag, and nothing reports it. A column inserted at `B` leaves `Start` blank on every row, so no row is read, and nothing reports that either.

## The example

The rows below are from the template workbook that ships with the product. In the template, `Replanting Logic` and `Transfer Logic` are two groups defined on `Plunits`. `Replanting Logic` has an attribute on every planning unit: a planning unit of the future rotation carries the attribute of the origin it belongs to. `Transfer Logic` has an attribute such as `Origin 684 Flat - Pruned` only on planning units of the future rotation; on every other planning unit it reads `Undefined`.

| Row | Start | End | Type | Origin Group | Origin Attribute | Dest Group | Dest Attribute | Equality | Quantity | Unit | Lag |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 5 | 1 | 70 | `Period` | `Replanting Logic` | `Origin 684 Flat` | `Transfer Logic` | `Origin 684 Flat - Pruned` | `>` | 0 | `ha` | |
| 17 | 1 | 70 | `Period` | `Replanting Logic` | `Origin 684 Flat` | `Transfer Logic` | `Origin 684 Flat - Thinned` | `>` | 0 | `ha` | |
| 8 | 1 | 70 | `Period` | `Replanting Logic` | `Origin 700 Flat` | `Transfer Logic` | `Origin 700 Flat - Pruned` | `>` | 0 | `ha` | 0 |
| 10 | 1 | 70 | `Period` | `Replanting Logic` | `Origin 708 Flat` | `Transfer Logic` | `Origin 708 Flat - Pruned` | `>` | 0 | `ha` | 2 |
| 41 | 1 | 70 | `Period` | `Species` | `Douglas-fir` | `Plunit` | `Fir 2R1 Origin 724` | `=` | 50 | `%` | 1 |
| 42 | 1 | 70 | `Period` | `Species` | `Douglas-fir` | `Plunit` | `Fir 2R2 Origin 724` | `=` | 50 | `%` | 2 |
| 44 | 1 | 20 | `Period` | `Origin` | `Origin 680` | `Plunit` | `Stand 001` | `>` | 0 | `ha` | |
| 45 | 21 | 70 | `Period` | `Origin` | `Origin 680` | `Plunit` | `Bareland` | `>` | 0 | `ha` | |
| 47 | 1 | 70 | `Period` | `Replanting Logic` | `Not Replanted` | `Plunit` | `Bareland` | `=` | 100 | `%` | |
| 49 | 1 | 1 | `Period` | `Plunit` | `Bareland` | `Plunit` | `Stand 247` | `=` | 75.49 | `ha` | 5 |

What each row does:

- **Rows 5 and 17** offer the planning units of `Origin 684 Flat` a pruned future planning unit (row 5) and the thinned ones (row 17) at clearfell. The future planning units carry the attribute `Origin 684 Flat` as well, so the two rows select them as origins too: in the template the same choice is offered again at every later clearfell.
- **Row 8** gives its destination a lag of 0, and **row 10** a lag of 2. In the template the companion row for the thinned destination carries the same lag.
- **Rows 41 and 42** split the Douglas-fir replanting half and half between two planning units that differ only in their lag, 1 and 2. The Douglas-fir replanting then has a weighted average lag of 18 months. This is a case where `%` is needed.
- **Rows 44 and 45** together cover every period for the origin `Origin 680`: replanting into `Stand 001` up to period 20, and out of the estate from period 21.
- **Row 47** takes all the clearfelled area of the planning units marked `Not Replanted` out of the estate.
- **Row 49** brings 75.49 ha of new land into `Stand 247` in period 1, with a lag of 5.

The recommended pattern goes one step further than the template: the origin group has attributes only on planning units of the current rotation. No row then selects a planning unit of the future rotation as an origin, so once the area is in a future planning unit it replants into itself from then on: the current rotation gets the choice, the future rotation keeps it. The pattern is advice, not a rule of the product; it is advised because a model in which the future rotation is offered every option again grows with every rotation. Under the pattern, a lag of 0 such as row 8's needs one row more: see "The replanting lag".

## The example, step by step

The rows of the example were chosen to show one complete way of working. Follow them in this order.

1. **Start on `Plunits`, not here.** The template sorts its planning units with two groups. `Replanting Logic` labels every planning unit with a name such as `Origin 684 Flat`: today's stands and the planning units that will follow them carry the same label. `Transfer Logic` labels only the planning units that will follow, with the regime added to the name, as in `Origin 684 Flat - Pruned`. Getting these two groups right is most of the work; the rows that follow are then short.
2. **Rows 5 and 17 offer the choice.** When a stand labelled `Origin 684 Flat` is clearfelled, the optimiser may establish the pruned planning unit or a thinned one in its place, and chooses between them on the value each contributes. Neither row carries a limit, because nothing outside the model has decided the answer.
3. **Notice who is offered the choice.** The future planning units carry the `Replanting Logic` label of the stands they follow, so rows 5 and 17 start from them as well. In the template a pruned crop is therefore offered the same choice again at its own clearfell, for as many rotations as the model runs. The recommended pattern goes one step further: label only today's stands in the origin group. No row then starts from a future planning unit, and the default looks after it: a pruned crop is followed by the same pruned crop. One decision for each stand, made once. That is the whole of the recommended pattern.
4. **Rows 8 and 10 change the lag.** A lag is the exception, written only where the default does not fit. The template gives the thinned destination of the same origin the same lag.
5. **Rows 41 and 42 build an average lag of eighteen months.** Suppose stands clearfelled in the first half of the year can be planted the following season, while those clearfelled in the second half miss the window for site preparation and wait a year longer. Across the estate the lag then averages eighteen months. The template models this with two Douglas-fir planning units that are the same except for their lag, and sends half of the replanting to each. This is one of the few places where a share is the right tool. It has a price in reporting, since one crop now appears as two planning units, so use it only when the average lag really matters.
6. **Rows 44 and 45 hand over in time.** Up to period 20 the stands of `Origin 680` are replanted; from period 21 their land leaves the estate, as it might at the end of a lease. Look at the periods: 1 to 20 and 21 to 70 leave no gap, which is exactly what the tip near the top of this page asks for.
7. **Row 47 retires land by label.** Rather than one row for each stand, the template marks the stands on `Plunits` with the attribute `Not Replanted` and removes them with a single row. To retire another stand later, change its label on `Plunits`; this worksheet does not need to be touched.
8. **Row 49 brings in new land.** Remember whose lag the 5 is: see "A lag meant for new land only" below.

## Common mistakes

!!! warning "Most of these pass the import without a message"
    The product reports few of the mistakes below. "What the product does not check" is the list to keep beside you while you work.

- **Expecting the default to remain.** A planning unit is named as an origin for a few periods, say 1 to 20, on the assumption that it will look after itself afterwards. It will not: that is the third rule under "What this sheet is for". Add rows until its options cover every period, as rows 44 and 45 of the example do.
- **Giving the future rotation every option again.** It feels thorough to offer each future planning unit the full choice. The result is a model that grows with every rotation and solves slowly, for the sake of choices that were already made at the first clearfell. Give the current rotation the choice, and write no rows for the future rotation.
- **Reading a group-to-group row as "like for like".** A row from a species to the same species looks as if it keeps each planning unit where it is. "How the rows are read" says what such a row really offers. To keep a planning unit in itself, leave it out of the origins altogether.
- **A share where an open option would do.** `= 100 %` on a planning unit with a single option looks tidy and changes nothing but the size of the model. Keep shares for real splits.
- **A percentage typed the Excel way.** If a split behaves as if it were a hundred times too small, look at the number format of the `Quantity` cell: "Reading Equality, Quantity and Unit together" says what is read from a cell formatted as a percentage.
- **`Type` in the wrong letter case.** `period` looks right and is reported on import (WBC-018). Copy the value from a row that works.
- **Different lags for one destination.** Two rows that name the same destination with different lags are an attempt to vary the lag over time, which the worksheet cannot express. Decide on one lag for each destination; for a mixture, use two destinations as rows 41 and 42 of the example do.
- **A lag of 0 that does not hold.** A lag of 0 for a planning unit that no row selects as an origin needs a row of that planning unit's own: "The replanting lag" gives the row.
- **A lag meant for new land only.** A long lag on a row from `Bareland` is usually meant as "this land arrives late". "The replanting lag" says whose lag it becomes, and for how long. Check that this is what you want.
- **A helper column in the middle of the sheet.** An inserted column shifts everything to its right, and depending on where it lands the product may say nothing at all. Put your notes in the comments column instead.
- **The destination typed over the origin.** The origin and the destination each take two columns, side by side. Check the letters against the table in "The columns" before you fill a row by hand.

## For Claude: working on this sheet

A procedure for Claude. It applies the sections above and states no rule of its own.

### Read first

1. Read `Replanting` and `Plunits` together, each in a single read, before you answer or change anything.
2. Find the last row of data from column `B`; do not assume a fixed number of rows.

### Ask the user before a change

1. Ask what you have not been told:
    - which planning units are the current rotation and which the future rotation, and which groups on `Plunits` select the origins and the destinations;
    - whether the future rotation simply replants into itself (the recommended pattern) or needs options of its own;
    - whether land enters or leaves the estate, in which periods, and how much;
    - the lag of each destination planning unit, if it is not the default;
    - whether a split is a hard requirement (`=` with `%`) or only a possibility (`> 0 ha`).
2. Say what you are about to write, cell by cell or row by row, and wait for the user's agreement before writing, unless the procedure the user asked for says otherwise.
3. Add rows below the last row or into blank rows. Never insert a column, or a row above row 4. Leave rows that begin with `#` as they are.

### Fill the sheet from partial data

1. Like-for-like replanting everywhere: write no rows.
2. Regimes given for the future rotation: use the recommended pattern. On `Plunits`, one group for origins with attributes only on current-rotation planning units, and one group for destinations with attributes only on future-rotation planning units. Here, one row per origin attribute, reading `> 0 ha`, with `Start` 1 and `End` the last period of the model. One destination attribute may select several planning units, such as a pruned and an unpruned one; a single row then offers the choice between them.
3. A lag of 0 wanted for a planning unit of the future rotation under that pattern: no row selects it as an origin, so write the row of its own that "The replanting lag" gives.
4. Name the attributes of the origin group after everything that must stay the same from one rotation to the next, such as slope class, site quality, origin or tenure, and use the same names in the destination group.
5. A quantity, a period or a lag that is unknown: ask. Do not invent one.

### Verify after an edit

Check each of these, and every item of "What the product does not check":

1. `Type` is exactly `Period` or `Total` on every row that is read.
2. Each group in `E` and `G` is a heading in row 4 of `Plunits` or a built-in group, and each attribute in `F` and `H` appears in that group's column. `Bareland` appears only with the group `Plunit`.
3. `Start` and `End` are whole numbers, with `Start` at least 1 and not after `End`.
4. `Equality` is `>`, `<` or `=`; `Quantity` is a number, and a percentage is entered as 50 rather than 0.5; `Unit` is exactly `ha` or `%`.
5. `Lag` is blank or a whole number of 0 or more, and each destination planning unit has the same lag on every row that names it. A destination planning unit that a row gives a lag of 0, and that no row selects as an origin, has a row of its own with `Lag` 0 covering every period.
6. Every planning unit that is selected as an origin on any row has at least one option in every period of the model.
7. For one origin selection and the same periods, the `=` shares in `%` do not add up to more than 100.
8. No cell from row 4 downward shows an Excel error value.
9. Report to the user the planning units whose only destination is `Bareland`, or that have no destination at all, with what they have in common. The procedure "Check the replanting options" does this, and checks items 1, 2 and 6 as well.

### Stop and ask

Stop and ask the user when a name you need is not on `Plunits`, when two rows would contradict each other, or when the sections above do not settle a case. Do not guess.

### When to ask for the explanation

Ask for `explain_replanting` when the user asks why, or when the user wants the example told as a story.
