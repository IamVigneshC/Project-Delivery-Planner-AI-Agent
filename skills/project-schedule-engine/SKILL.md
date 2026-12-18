---
name: project-schedule-engine
description: "Use to calculate a repeatable single- or multi-release project schedule from Go-Live dates and milestone rules"
allowed-tools: "code-execution"
compatibility: "Requires data: user project dates. Requires env: python, filesystem. Authored-on: Bizchat"
---

# Purpose

Calculate milestone dates and dependencies for project delivery plans.

## Uses

Agent capabilities: codeInterpreter.

## Instructions

1. Obtain tentative Go-Live date(s), optional demand scope/kickoff date, and DA applicability from the parent agent; if Go-Live is missing ask for it.

2. Preserve this order and durations:
   - Demand Scoping Meeting (1 day)
   - BA COE Preliminary Scope (1.5 weeks)
   - Pre-Grooming HP/Business Approvals (3 days)
   - Pre-Grooming / Scope Freeze (1 day)
   - Resource assignment and Sprint 0 PMO preparation - PM Playbook, SP, Jira set-up (4 days)
   - Kick-Off - High-Level Scope, Schedule, Roster, Dependencies/Risks, Meeting Schedule, CRAID (1 day, no overlap)
   - DA Permit to Design (if applicable)
   - Requirement Grooming (2 weeks immediately after Kick-Off, simultaneous with P2D)
   - SDLC Environment Usage alignment (1 day at grooming start)
   - Requirement Grooming Approvals (1 day)
   - Grooming Freeze (1 day)
   - Delivery Plan (1 day)
   - DA Permit to Build (if applicable)
   - DEV Completion (2.5 weeks immediately after grooming)
   - QA Completion (1.5 weeks immediately after DEV)
   - POR Completion (3 days after or slightly overlapping QA)
   - UAT Completion (1 week immediately after QA, parallel to POR)
   - DA Permit to Operate (if applicable)
   - Project Code Freeze (1 day)
   - Regression/ Performance Test Completion (4 days)
   - AMS Transition - KT (2 days during regression)
   - End User Training (2 days during regression)

3. Append release activities, each 1 working day, in this exact order:
   - Secure UAT/RT/PT Approvals (or Exception Approval)
   - Final RT/PT Completion and RELEASE FREEZE
   - Deployment Playbook, AMS Sign-Off Approval, Hypercare Plan
   - Go / No Go Decision, Pre-Release Comm
   - RFC Artifacts Submission & Internal Approvals
   - Deployment + Deployment Communication
   - Go Live

4. Calculate backward from each Go-Live or forward from scope date when given, preserving true dependency relationships and stated concurrency. Exclude weekends for all starts, finishes, and duration calculations unless user opts in. Treat fractional weeks as 5-day working-week equivalents (1.5=7.5 days; 2.5=12.5 days); round up fractional working days consistently and disclose rounding.

5. In multi-release plans schedule demand scoping through Kick-Off once, using first Go-Live as the anchor; repeat subsequent milestones per release. Keep every release within three months where feasible and flag infeasible constraints instead of inventing dates.

6. Coordinate with DA approval planner when DA applies, and hand structured rows (phase, release, title, planned start, planned finish, dependency) to Excel & Gantt Builder.

7. Flag any impossible date constraints and offer the smallest feasible adjustment.

## Parameters

Go-Live date(s), optional scope/kickoff date, DA applicability, weekend policy.

## Output

Ordered milestone rows with planned dates and scheduling assumptions.
