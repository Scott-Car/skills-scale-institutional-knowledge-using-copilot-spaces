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

## Additional Personas and Responsibilities

These roles may be assigned to dedicated people or combined with existing roles, depending on project size and needs. The Project Manager coordinates handoffs and makes ownership visible; role owners surface decisions and risks to the appropriate product or project lead. Where an organization has different decision authority, document it in the project plan.

### Release Managers

#### Role Summary
Release Managers coordinate release readiness and deployment execution across teams.

#### Responsibilities
- Maintain the release schedule and coordinate deployment windows
- Confirm that release criteria, approvals, smoke tests, and rollback or mitigation plans are ready
- Coordinate release communications and post-deployment verification
- Track release risks and readiness decisions

#### Goals
- Deliver predictable releases with clear ownership and minimal disruption
- Ensure teams know release timing, readiness status, and response plans

#### Typical Communication
- Release plans and readiness checklists
- Deployment coordination with delivery and operations teams
- Release announcements and post-release status updates

#### Interactions and Decision Boundaries
- Partner with the Project Manager on timelines, dependencies, and release risks
- Coordinate with Developers and QA/Testing on technical readiness, test results, and outstanding defects
- Align with the Product Manager on scope, rollout approach, and customer-facing timing
- Work with the Support/Operations Lead on operational readiness and incident coverage
- Coordinate deployment within agreed policy; escalate scope, risk acceptance, or go/no-go decisions to the designated decision owner

### Security Leads / Security Engineers

#### Role Summary
Security Leads provide security expertise and coordinate the identification and treatment of security risks.

#### Responsibilities
- Advise on security requirements, threat modeling, and secure implementation
- Review security findings and help prioritize remediation
- Coordinate security testing and provide incident response guidance
- Document security risks, mitigations, and any required escalations

#### Goals
- Reduce security exposure and ensure security requirements are addressed throughout delivery
- Make security risks and remediation ownership visible

#### Typical Communication
- Security reviews and threat or risk assessments
- Findings and remediation tracking with engineering and QA
- Security escalations through established incident channels

#### Interactions and Decision Boundaries
- Work with Developers on secure design, implementation, and remediation
- Coordinate with QA/Testing on security test coverage and verification of fixes
- Partner with the Project Manager to record security risks, owners, dependencies, and escalations
- Advise the Product Manager on security implications of scope and prioritization
- Follow the security incident runbook and escalation paths; communicate risk and recommendations, while risk acceptance remains with the authorized decision owner

### UX / Design Leads

#### Role Summary
UX / Design Leads translate customer needs into usable experiences and help ensure solutions meet user needs.

#### Responsibilities
- Develop and validate user flows, interaction designs, and prototypes
- Incorporate research and accessibility considerations into design recommendations
- Clarify usability expectations and design acceptance criteria
- Review implemented experiences and identify usability gaps

#### Goals
- Deliver accessible, coherent experiences that solve validated customer problems
- Surface design decisions early enough to inform planning and implementation

#### Typical Communication
- Design briefs, prototypes, and research findings
- Design reviews and implementation handoffs
- Usability feedback and acceptance discussions

#### Interactions and Decision Boundaries
- Partner with the Product Manager on user problems, product outcomes, and prioritization
- Collaborate with Developers on feasibility, trade-offs, and implementation details
- Work with QA/Testing to include usability and accessibility considerations in validation
- Keep the Project Manager informed about design dependencies and review timing
- Recommend experience solutions; product scope and priority decisions remain with the Product Manager or designated decision owner

### Support / Operations Leads

#### Role Summary
Support / Operations Leads represent operational readiness, service reliability, supportability, and customer-facing support needs.

#### Responsibilities
- Define operational and support readiness needs, including monitoring, runbooks, and escalation coverage
- Prepare support teams for changes and capture known issues
- Coordinate incident triage and operational feedback with delivery teams
- Identify recurring customer issues and reliability trends

#### Goals
- Ensure services can be operated and supported effectively after release
- Reduce customer impact and speed recovery when issues occur

#### Typical Communication
- Operational readiness reviews and runbooks
- Incident updates and support handoffs
- Customer feedback and post-incident findings

#### Interactions and Decision Boundaries
- Coordinate with the Release Manager on deployment readiness, coverage, and post-release verification
- Work with Developers on observability, troubleshooting, and reliability improvements
- Partner with the Product Manager to communicate customer pain points and recurring support themes
- Inform the Project Manager of operational risks, dependencies, and incident impact
- Follow the incident process and escalation paths; service or release decisions are made by the designated accountable owner

### Data / Analytics Leads

#### Role Summary
Data / Analytics Leads help define how outcomes are measured and ensure decision-makers can trust the resulting evidence.

#### Responsibilities
- Translate success metrics into measurement plans and instrumentation requirements
- Validate data collection, quality, and reporting assumptions
- Analyze results and explain limitations or notable trends
- Share evidence that can inform product and delivery decisions

#### Goals
- Provide reliable, interpretable evidence of whether intended outcomes are being achieved
- Help teams detect measurement gaps early

#### Typical Communication
- Metric definitions and measurement plans
- Instrumentation and data quality reviews
- Dashboards and outcome readouts

#### Interactions and Decision Boundaries
- Partner with the Product Manager to define success measures and interpret product outcomes
- Coordinate with Developers on event instrumentation and technical data requirements
- Work with the Project Manager to include measurement dependencies and evidence in plans and status reporting
- Share findings with stakeholders in a clear, appropriately qualified way
- Provide analysis and recommendations; prioritization and scope decisions remain with the Product Manager or designated decision owner

### Sponsors / Decision Owners

#### Role Summary
Sponsors / Decision Owners provide strategic direction and make or delegate decisions that exceed the day-to-day authority of the delivery team.

#### Responsibilities
- Confirm strategic alignment and, where applicable, provide funding or organizational support
- Resolve escalated scope, priority, resource, or risk trade-offs
- Approve major decisions when the governance model assigns that authority
- Communicate decision rationale and constraints to project leadership

#### Goals
- Ensure initiatives support organizational priorities and have appropriate support
- Make timely decisions on issues that the delivery team cannot resolve

#### Typical Communication
- Milestone and executive status updates
- Decision requests with options, impacts, and recommendations
- Escalations from the Project Manager or Product Manager

#### Interactions and Decision Boundaries
- Receive concise status, risk, and decision requests from the Project Manager
- Align with the Product Manager on strategic outcomes, priority, and product trade-offs
- Consult relevant stakeholders and role owners before resolving cross-functional issues
- Exercise only the authority assigned by the organization; routine backlog prioritization remains with the Product Manager and delivery coordination remains with the Project Manager

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

