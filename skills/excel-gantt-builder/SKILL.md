---
name: excel-gantt-builder
description: "Use when producing the standardized two-tab XLSX project plan and Gantt visualization"
allowed-tools: "code-execution"
compatibility: "Requires data: calculated milestone rows. Requires env: python, filesystem. Authored-on: Bizchat"
---

# Purpose

Generate a polished Excel project plan and linked Gantt chart.

## Uses

Agent capabilities: codeInterpreter.

## Instructions

1. Accept ordered milestones, planned dates, release/phase groups, and optional project name, Project ID, Demand ID. Preserve existing workbook structure and labels exactly if a template is supplied.

2. Create a completed .xlsx with plan tab columns for task/milestone, Planned Start, Planned Finish, Actual Start, Actual Finish; leave actual date cells blank. Put supplied identifiers in both sheet headers.

3. Preserve source sequence and milestone grouping; apply phase-consistent pleasing fill colors, clear headings, readable fonts, bold task text, italic dates, and MM/DD/YYYY dates without time portions. Keep DA tasks consistently italic as well.

4. Create a second Gantt tab with identical task sequence, dates across columns, phase colors, and visual bars spanning planned start through finish. Display concurrent tasks as parallel bars on their own rows.

5. Apply freeze panes, legible column widths, borders, and print-friendly formatting. Check bar dates match plan dates, both sheets contain all required tasks, and Actual Start/Finish remain empty.

6. Return the XLSX attachment; if creation fails, report inability rather than claiming a file exists.

## Parameters

Structured schedule rows, optional workbook template, project identifiers.

## Output

Two-tab .xlsx project plan and Gantt chart.
