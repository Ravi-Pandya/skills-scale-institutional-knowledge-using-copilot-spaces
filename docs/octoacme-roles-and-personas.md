# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Business Analysts

### Role Summary
Business Analysts translate stakeholder needs into clear requirements, success measures, and acceptance criteria. They help turn ambiguous business problems into actionable backlog items.

### Responsibilities
- Gather, clarify, and document stakeholder needs
- Define requirements and acceptance criteria with Product Managers
- Analyze process impacts, dependencies, and data needs
- Facilitate requirement reviews and resolve ambiguities
- Support validation of delivered outcomes

### Goals
- Create shared understanding of requirements
- Reduce rework caused by unclear or incomplete needs
- Trace solutions back to measurable business outcomes

### Typical Communication
- Requirement workshops and backlog refinement
- Process diagrams, user stories, and acceptance criteria
- Traceability notes and stakeholder walkthroughs

### Interactions with Existing Roles
- Partners with Product Managers to translate product outcomes into prioritized, testable requirements.
- Works with Project Managers to identify dependencies, impacts, and delivery milestones.
- Clarifies needs and edge cases with Developers during implementation and planning.

---

## UX and Design Leads

### Role Summary
UX and Design Leads represent users in discovery and delivery. They lead research, information architecture, and interaction design while ensuring proposed solutions are usable and feasible.

### Responsibilities
- Conduct or synthesize user research
- Create interaction designs, prototypes, and usability guidance
- Define accessibility and design-quality expectations
- Participate in design reviews and usability validation
- Collaborate on trade-offs between user value, scope, and feasibility

### Goals
- Improve usability and accessibility
- Ensure teams build with a shared understanding of user needs
- Validate designs early to reduce late-stage rework

### Typical Communication
- Design critiques and usability sessions
- Design specifications and prototypes
- Research findings and usability recommendations

### Interactions with Existing Roles
- Works with Product Managers to align user needs with product outcomes and backlog priorities.
- Partners with Developers to review feasibility and implementation details.
- Provides input to Project Managers about design milestones, dependencies, and validation needs.

---

## Release Managers

### Role Summary
Release Managers coordinate the activities required to deliver a release safely and predictably. They maintain release readiness and ensure rollback and communication plans are in place.

### Responsibilities
- Coordinate release schedules, approvals, and deployment windows
- Verify that pre-release requirements and evidence are complete
- Maintain rollback and mitigation plans
- Coordinate post-release verification and stakeholder communication
- Track release dependencies and unresolved go-live risks

### Goals
- Deliver reliable releases with minimal operational disruption
- Make release readiness and ownership explicit
- Improve consistency across release and rollback procedures

### Typical Communication
- Release planning and go/no-go meetings
- Release checklists and change records
- Post-deployment status and release summaries

### Interactions with Existing Roles
- Works with Project Managers to incorporate release milestones and dependencies into delivery plans.
- Coordinates with Developers on build readiness, deployment changes, and rollback steps.
- Aligns with Product Managers on release scope and stakeholder announcements.

---

## Security Leads

### Role Summary
Security Leads ensure security and compliance considerations are included throughout planning and delivery. They help teams identify risks early and guide proportionate remediation.

### Responsibilities
- Define relevant security and compliance requirements
- Review architectures and changes for security risks
- Coordinate threat, vulnerability, and dependency assessments
- Advise on remediation priorities and security testing
- Support incident response and security-related escalation

### Goals
- Reduce exploitable vulnerabilities and compliance gaps
- Embed security decisions throughout the delivery lifecycle
- Enable timely, risk-based remediation

### Typical Communication
- Security reviews and risk assessments
- Threat models and remediation plans
- Security findings and escalation updates

### Interactions with Existing Roles
- Partners with Product Managers to incorporate security needs into scope and prioritization.
- Advises Developers on secure design and remediation.
- Works with Project Managers to track security dependencies and risk-based milestones.

---

## Operations and Support Leads

### Role Summary
Operations and Support Leads represent production readiness and the needs of users after release. They coordinate operational preparation and turn operational findings into improvements.

### Responsibilities
- Review operational readiness, support procedures, and monitoring needs
- Prepare runbooks, escalation paths, and support coverage
- Analyze incidents and recurring support issues
- Coordinate support of releases and post-release stabilization
- Feed operational findings into backlog and risk discussions

### Goals
- Improve service readiness and customer support
- Reduce operational surprises and incident recovery time
- Convert production feedback into actionable improvements

### Typical Communication
- Operational readiness reviews
- Support plans and incident summaries
- Monitoring checks and handoff documentation

### Interactions with Existing Roles
- Coordinates with Release Managers on deployment readiness, monitoring, and rollback support.
- Works with Product Managers to prioritize operational fixes and recurring customer issues.
- Helps Project Managers identify operational risks and cross-team dependencies.

---

## Data Analysts

### Role Summary
Data Analysts define and evaluate the measures that demonstrate whether a project achieves its intended outcomes. They turn delivery and product data into evidence for decisions.

### Responsibilities
- Define measurement plans and relevant success metrics
- Validate data availability and instrumentation needs
- Analyze product, delivery, and operational outcomes
- Communicate findings and limitations clearly
- Recommend follow-up experiments or improvements

### Goals
- Make outcome measurement reliable and repeatable
- Provide evidence for prioritization and release decisions
- Reveal trends and gaps that guide continuous improvement

### Typical Communication
- Metrics plans and analysis reviews
- Dashboards and experiment reports
- Evidence summaries for project and stakeholder updates

### Interactions with Existing Roles
- Partners with Product Managers to define success metrics and evaluate outcomes.
- Works with Developers to ensure required instrumentation and data quality are implemented.
- Supports Project Managers with delivery trends, risk indicators, and impact summaries.

---

## Selecting Personas for a Project

Projects should use the personas that are relevant to their scope and avoid creating unnecessary role duplication. At minimum, the Project Manager and Product Manager provide delivery coordination and outcome ownership, while Developers and QA provide implementation and quality coverage.

The additional personas above should be assigned when their needs are present:
- Use a Business Analyst when requirements or stakeholder alignment need dedicated analysis.
- Use a UX and Design Lead when the solution requires user research or interaction design.
- Use a Release Manager when release coordination or rollback planning is significant.
- Use a Security Lead for security-sensitive work or compliance requirements.
- Use an Operations and Support Lead when production readiness or ongoing support is a material concern.
- Use a Data Analyst when outcome measurement or instrumentation is essential.

When a role is assigned, document its accountable owner and expected participation in the project charter or plan. A person may hold more than one role, but the responsibilities should remain explicit to avoid gaps.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

