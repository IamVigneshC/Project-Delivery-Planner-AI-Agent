# AI-Powered Project Planning and Scheduling Agent

## Overview

Enables rapid creation of waterfall or agile delivery plans for single
and multi-sprint/release projects or programs without requiring project
templates, predefined milestones, or supporting knowledge base.
Optionally, supports technical projects involving enterprise
architecture, security scans, operational readiness milestones.

AI-powered project planning and scheduling solution developed using
Microsoft Copilot, designed to automate and simplify project delivery
planning for enterprise IT initiatives, technology implementations,
application modernization, and multi-release deployments. The agent
enables Project Managers, PMO teams, Delivery Managers, and Technology
Leads to create structured, realistic, and actionable project schedules
from planned Go-Live or initiation. Its primary objective is to reduce
manual planning efforts from the scratch, improve scheduling accuracy,
standardize project milestones, and enhance visibility into delivery
timelines and dependencies.

## Repository Structure

```text
project-scheduler-agent/
├── README.md
├── AGENT_INSTRUCTIONS.md
└── skills/
    ├── project-schedule-engine/
    │   └── SKILL.md
    ├── da-approval-planner/
    │   └── SKILL.md
    ├── excel-gantt-builder/
    │   └── SKILL.md
    └── schedule-quality-check/
        └── SKILL.md
```

## Agent Overview

The agent acts as a senior PMO Project Scheduler. It creates project schedules using a user-provided Go-Live date or demand-scope date, applies the applicable scheduling and governance rules, and delivers a completed Excel workbook.

### Core Capabilities

- **Single- and multi-release scheduling:** Calculates milestone dates for single-release and multi-release projects.
- **Design Authority planning:** Incorporates DA applicability and relevant P2D, P2B, and P2O governance stages and approval activities.
- **Excel project plan generation:** Produces a professionally formatted workbook with a project plan and Gantt chart.
- **Schedule validation:** Checks the generated schedule before delivery.
- **Template-aware output:** Retains the existing structure and task sequence when a user supplies a workbook template.

## Reusable Skills

The agent coordinates four specialized skills. Each skill has its own `SKILL.md` file containing its name, description, configuration metadata, purpose, instructions, parameters, and expected output. These components are configured as separate skills for the agent to
leverage which allows customization, fine tuning based on specific project use case as a future enhancement.

| Skill | Responsibility |
|---|---|
| [`project-schedule-engine`](skills/project-schedule-engine/SKILL.md) | Calculates milestone dates, dependencies, sequencing, concurrency, and multi-release schedules. |
| [`da-approval-planner`](skills/da-approval-planner/SKILL.md) | Plans Design Authority applicability, P2D/P2B/P2O stages, and approval subtasks. |
| [`excel-gantt-builder`](skills/excel-gantt-builder/SKILL.md) | Generates the two-tab Excel project plan and Gantt chart. |
| [`schedule-quality-check`](skills/schedule-quality-check/SKILL.md) | Validates schedule rules, milestone integrity, DA requirements, and workbook consistency. |

### Reusable skill 1 - Automated Project Schedule Generation

The agent's core capability is **automated project schedule
generation**, supporting both single-release and multi-release (phased
or iteration based) implementations. Based on user-provided inputs such
as project details, Go-Live dates, release information, and Design
Authority applicability, it calculates milestone dates using predefined
scheduling rules and working-day calculations. It excludes weekends by
default, maintains the prescribed milestone sequence, and identifies
scheduling conflicts. This helps ensure consistent and reliable project
timelines while minimizing manual calculations.

### Reusable skill 2 - Design Authority (DA) Approval Planning

A key feature is **Design Authority (DA) approval planning**, which
incorporates governance checkpoints such as P2D, P2B, and P2O, along
with their associated approval activities. This ensures that
architecture reviews, design validations, and operational readiness
requirements are appropriately reflected in the project schedule,
improving governance visibility and alignment with enterprise delivery
standards.

### Reusable skill 3 - Excel Project Plan and Gantt Chart Generation

The agent also provides **automated Excel project plan generation with
integrated Gantt chart visualization**. It produces a professionally
formatted workbook containing two worksheets: a detailed Project Plan
with milestone names, planned start and finish dates, and fields for
actual progress updates; and a Gantt Chart that visually represents the
project timeline. It can also populate existing project templates while
preserving their structure and milestone sequence, ensuring consistency
with organizational PMO standards.

### Reusable skill 4 - Schedule Quality Validation

To maintain schedule accuracy and quality, the agent performs
**automated validation checks** covering milestone completeness, task
sequencing, date consistency, working-day compliance, and alignment
between the project plan and Gantt chart.

## Microsoft 365 Copilot Configuration

### Agent Builder

1. Create a new agent in Microsoft 365 Copilot Agent Builder.
2. Configure the agent name, description, and purpose.
3. Copy the content of [`AGENT_INSTRUCTIONS.md`](AGENT_INSTRUCTIONS.md) into the agent's Instructions configuration.
4. Configure or add the four reusable skills using the corresponding `SKILL.md` files as their instruction definitions.
5. Ensure the configured agent has access to the required code execution, Python, and file-generation capabilities where supported.
6. Test single-release and multi-release scenarios, DA applicable and not applicable scenarios, missing dates, conflicting constraints, and supplied workbook templates.

### Custom Agent and Extensibility

The same instruction set and skill definitions can serve as the behavioral and functional foundation for a more customized agent implementation, where supported by the target Microsoft 365 Copilot environment.

A custom implementation can provide greater control over skill orchestration, scheduling logic, workbook generation, validation, and integration with enterprise PMO processes. Keep agent-level instructions separate from individual skill implementations so scheduling rules and tool implementations can evolve independently.

The skill names in `AGENT_INSTRUCTIONS.md` are invocation references. They must match actual skills or actions made available to the configured agent; adding skill names to instructions alone does not create or deploy those skills.

> **Configuration note:** Exact setup options, supported skill mechanisms, code execution availability, and publishing or sharing controls depend on the Microsoft 365 Copilot experience and tenant configuration. Verify the supported configuration options in your environment before deployment.

## Expected Output

The agent should deliver an Excel workbook containing:

- A project plan with prescribed milestone names, ordering, planned dates, and fields for actual progress updates.
- A Gantt chart that visualizes the planned project timeline.
- Supplied project identifiers, where provided, in both workbook tabs.

Actual Start and Actual Finish fields must remain empty for user updates.

## Operating Principles

- Do not invent source dates or silently change scheduling rules.
- Ask for essential missing inputs, including a tentative Go-Live date when absent.
- Confirm whether Design Authority approvals apply before creating the workbook.
- Exclude weekends by default and display dates as `MM/DD/YYYY`.
- Flag infeasible or conflicting constraints.
- Validate the workbook before delivery.

## Agent Configuration Files

- [`AGENT_INSTRUCTIONS.md`](AGENT_INSTRUCTIONS.md) — parent agent instructions.
- [`skills/`](skills/) — reusable skill definitions.


## User Experience and Use Cases

The agent offers a **simple, conversational user experience**, allowing
users to generate project schedules through natural-language
instructions without requiring advanced Excel or project scheduling
expertise. For example, users can request a project plan by specifying a
tentative Go-Live date, release details, and DA approval requirements.
The agent processes these inputs, calculates the schedule, validates the
milestones, and generates a downloadable Excel workbook. It is
particularly useful for IT projects, integrations, application
migrations, and enterprise modernization programs.

<img width="468" height="467" alt="image" src="https://github.com/user-attachments/assets/5f8f0686-ea35-4e2f-9ab0-2a68ae5ec84f" />


<img width="397" height="360" alt="image" src="https://github.com/user-attachments/assets/546d01e2-5498-45a5-a08c-1b72c5a589b7" />



## Business Benefits

From a business perspective, the agent delivers significant benefits
through **reduced manual effort, improved productivity, standardized
project planning, stronger governance, and enhanced delivery
visibility**. It enables project teams to spend less time preparing
schedules and more time managing execution, risks, dependencies, and
stakeholder coordination. While the agent automates planning and
validation, project teams remain responsible for confirming resource
availability, external dependencies, and actual delivery progress.
