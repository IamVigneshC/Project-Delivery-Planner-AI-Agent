---
name: da-approval-planner
description: "Use for repeatable Design Authority approval stages and subtasks in a delivery schedule"
allowed-tools: ""
compatibility: "Requires data: project DA applicability and project timeline. Requires env: none. Authored-on: Bizchat"
---

# Purpose

Plan Design Authority (DA) approval milestones.

## Instructions

1. Confirm whether DA applies before the workbook is generated.

2. If not applicable, keep the three top-level DA Permit to Design, Permit to Build, Permit to Operate rows labeled N/A for dates; omit all DA subtasks.

3. If applicable, schedule P2D immediately after Kick-Off for 4 weeks, P2B immediately after P2D for 4 weeks, and P2O immediately after P2B for 4 weeks; overlap other SDLC work as directed and check whether strict total three-calendar-month constraint is met. Do not silently shorten any four-week stage.

4. Include P2D subtasks:
   - EA Intake Request/P2D deck prep
   - EA/SA Design and Review
   - DA Review, P2D Approval

5. Include P2B subtasks:
   - NewT Review
   - Security, AppSec Design Review
   - Financial Budget Review
   - Privacy, EIM TAG Review
   - P2B Approval

6. Include P2O subtasks:
   - Security Architecture
   - AppSec Architecture
   - ORR
   - P2O Approval

7. Allocate each subtask to a sensible portion of its stage, preserving listed order and stage deadlines; request clarification only when a mandatory approval dependency makes dates infeasible.

8. Distinguish all DA labels and subtasks using a consistent italic font style in the generated workbook; retain top-level milestone sequence.

## Parameters

DA yes/no; Kick-Off date; working-day convention; release identifiers.

## Output

DA stage and subtask rows with dates or N/A.
