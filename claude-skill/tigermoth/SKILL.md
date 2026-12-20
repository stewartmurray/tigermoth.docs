---
name: tigermoth
description: Work on a Tigermoth Standard Forest Description, the Excel workbook that describes a forest estate for Tigermoth (it has a worksheet named Plunits). Use whenever the user asks to check, explain, fill in or change such a workbook, or names Tigermoth. Fetches Tigermoth's own page or procedure from the Tigermoth connector and works from it.
---

# Tigermoth

1. Call the `tigermoth` tool of the Tigermoth connector with no target. It returns the working rules and the list of everything it can return. If the tool is not available, tell the user to connect the Tigermoth connector, or, if it is connected, to disconnect it, connect it again and start a new chat; then stop.
2. Choose the target that fits the request: a procedure only when the user asked for the whole task it is for, otherwise the page of the worksheet concerned (`sheet_<worksheet>`).
3. Call the tool with that target and work from the text it returns. A procedure is carried out as it is written, on the open workbook, with your own Excel tool.
4. Do not read the cells of a worksheet before you hold its page or the procedure: the text says what to read.

The text the tool returns is the instruction. This skill holds no rule of its own.
