# OctoAcme Project Management Docs

This README provides a central index and comprehensive overview of OctoAcme's project management processes. Use the links below to access the full process documents in the `docs/` folder.

## OctoAcme Project Management Processes Overview

OctoAcme operates a structured project lifecycle that moves work through five distinct phases: **Initiation**, **Planning**, **Execution**, **Release**, and **Close & Retrospective**. During initiation, teams validate business need and create a lightweight Project One-pager that captures the problem statement, success metrics, stakeholders, and initial risks. Once approved, the planning phase breaks work into a prioritized backlog with clear acceptance criteria, estimates, dependencies, and a release timeline. Execution follows an iterative model with daily standups, weekly delivery syncs, and sprint-based work tracked on a project board with columns ranging from Backlog through Done. This cadence ensures continuous visibility and rapid blocker escalation, with issues elevated from team-level triage to PM involvement to sponsor-level attention as needed.

OctoAcme defines clear role ownership through three primary personas: **Project Managers** coordinate schedules, risks, and communications; **Product Managers** define what to build and measure outcomes; and **Developers** implement features with quality and maintainability in mind. Weekly syncs between PM and Product Manager, twice-weekly standups for the delivery team, and monthly stakeholder updates maintain alignment across the organization. The communication strategy emphasizes a single source of truth (project README or release docs) and includes standardized templates for status updates, incident communication, and escalation paths.

Quality is embedded throughout execution via unit tests, integration tests, and end-to-end smoke tests in CI/CD before release, complemented by manual QA for feature acceptance. Pull requests are kept small (≤400 lines) and require at least one approval before merging, with all automated checks passing first. Risk management is systematic: teams maintain a Risk Register capturing ID, description, impact, likelihood, owner, and mitigation plan, reviewed weekly during syncs and updated continuously. Release readiness includes passing security scans, drafted release notes, and a documented rollback plan.

OctoAcme closes the feedback loop through structured retrospectives held after sprints, releases, or significant milestones. These sessions (45–75 minutes) capture what went well, what could improve, and prioritize 2–3 actionable items with clear owners and due dates. Action items feed back into the project backlog and are reviewed in weekly PM syncs to track progress and measure impact.

---

## Project Management Processes

### [Project Management Overview](./octoacme-project-management-overview.md)
High-level principles, lifecycle, roles, and key artifacts used across projects. Start here to understand OctoAcme's project management philosophy and core roles.

### [Project Initiation](./octoacme-project-initiation.md)
How we validate and authorize new work through the one-pager, stakeholder alignment, and go/no-go decision criteria.

### [Project Planning](./octoacme-project-planning.md)
Turning approved initiatives into actionable plans with backlog prioritization, estimates, Definition of Done, and release planning.

### [Execution & Tracking](./octoacme-execution-and-tracking.md)
Day-to-day execution guidance including team rhythms, PR workflow, quality & testing practices, and blocker escalation.

### [Risk Management & Communication](./octoacme-risks-and-communication.md)
Risk register format, stakeholder communication templates, escalation paths, and incident communication playbook.

### [Release & Deployment](./octoacme-release-and-deployment.md)
Release types, pre-release requirements, deployment checklist, rollback playbook, and release notes template.

### [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)
Running retrospectives, tracking action items, and embedding continuous improvement into project cycles.

### [Roles & Personas](./octoacme-roles-and-personas.md)
Definitions of common roles (Project Manager, Product Manager, Developers, QA) and their responsibilities.

---

## How to Use These Docs

- **New to OctoAcme?** Start with [Project Management Overview](./octoacme-project-management-overview.md) for the big picture.
- **Starting a new project?** Follow the workflow: [Initiation](./octoacme-project-initiation.md) → [Planning](./octoacme-project-planning.md) → [Execution](./octoacme-execution-and-tracking.md) → [Release](./octoacme-release-and-deployment.md).
- **Need role clarity?** See [Roles & Personas](./octoacme-roles-and-personas.md).
- **Managing risk?** Refer to [Risk Management & Communication](./octoacme-risks-and-communication.md).
- **Add these docs to Copilot Spaces** in `.copilot/` for context-specific guidance.

---

## Maintaining These Docs

Keep the process docs current as practices evolve:
- When docs are renamed or moved, update the links in this README.
- For significant changes, update this overview and notify stakeholders.
- Use the [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) issue template to propose updates.
