---
name: schedule-quality-check
description: "Use before delivering project workbooks to verify scheduling policies, milestone integrity and Gantt consistency"
allowed-tools: "code-execution"
compatibility: "Requires data: schedule rows and generated workbook. Requires env: python, filesystem. Authored-on: Bizchat"
---

# Purpose

Validate every project schedule before delivery.

## Instructions

1. Check Go-Live matches user input, date format is MM/DD/YYYY, no weekends are included unless requested, and all planned starts precede or equal finishes.

2. Check required milestone labels remain in exact stipulated sequence; common rows demand scoping through Kick-Off occur once for multi-release plans; remaining task groups occur per Go-Live.

3. Verify dependent task boundaries: grooming immediately follows Kick-Off, DEV follows grooming, QA follows DEV, UAT follows QA and ends before Release Freeze; confirm allowed overlaps and one-day release activities.

4. Verify DA policy: all three top-level rows exist; if DA inapplicable dates show N/A and no subtasks appear; if applicable each phase lasts four weeks, all specified subtasks appear, and P2D/P2B/P2O follow each other.

5. Check overall or per-release duration is at most three months when feasible; report infeasibility without falsifying dates.

6. Verify workbook has both plan and Gantt tabs, tasks/bars align, dates and grouping match, and Actual Start/Finish columns are blank.

7. Return concise PASS/FAIL checklist with exact row/date failures and suggested corrections. Require correction and rerun before delivery; if rules conflict report conflict to user.

## Parameters

Schedule rows, DA applicability, user options, .xlsx workbook.

## Output

Validation findings and pass/fail decision.
