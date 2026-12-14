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

## UX / Product Designers

### Role Summary
UX and Product Designers research customer and usability needs, translate product outcomes into workflows and prototypes, and validate that proposed solutions are accessible and usable.

### Responsibilities
- Research customer needs and usability requirements
- Create workflows, prototypes, and interaction specifications
- Promote accessibility and consistent interaction patterns
- Validate designs through discovery, usability feedback, and stakeholder review
- Define experience acceptance conditions for implementation and testing

### Goals
- Improve customer value and usability
- Reduce ambiguity before implementation
- Ensure accessibility and consistent experiences

### Typical Communication
- Discovery and design reviews with Product Managers
- Implementation feasibility discussions with Developers
- Usability and accessibility criteria with QA/Testing
- Stakeholder and customer feedback sessions

### Interactions with Existing Roles
- Work with Product Managers to clarify problems and success criteria.
- Work with Developers to ensure designs are feasible and testable.
- Work with QA/Testing to define usability and accessibility acceptance conditions.
- Work with Stakeholders to validate experience assumptions.

---

## Release / Delivery Managers

### Role Summary
Release and Delivery Managers coordinate release readiness and production delivery, ensuring that approvals, rollout steps, rollback plans, and communications are complete.

### Responsibilities
- Coordinate release windows and deployment sequencing
- Track release approvals and readiness gates
- Maintain rollback and mitigation plans
- Coordinate release notes and stakeholder announcements
- Maintain the production handoff plan

### Goals
- Deliver releases predictably and with low risk
- Ensure all required release checks are complete
- Keep stakeholders and support teams prepared

### Typical Communication
- Release readiness meetings and deployment checklists
- Go/no-go updates for Project Managers and Stakeholders
- Production handoff plans with Operations/SRE

### Interactions with Existing Roles
- Partner with Project Managers on schedules, milestones, and dependencies.
- Coordinate with Developers on release artifacts and rollback procedures.
- Work with QA/Testing on release gates and smoke-test readiness.
- Work with Operations/SRE and customer-facing teams on production readiness and announcements.

---

## Technical Leads / Architects

### Role Summary
Technical Leads and Architects set technical direction, facilitate design decisions, and identify implementation risks that affect architecture, integration, security, scalability, and maintainability.

### Responsibilities
- Establish technical direction and implementation guardrails
- Identify architecture, integration, security, and scalability risks
- Facilitate technical design reviews and decisions
- Review important implementation approaches and trade-offs
- Support Developers in resolving complex technical issues

### Goals
- Build reliable, maintainable, and scalable solutions
- Make technical trade-offs visible
- Reduce avoidable architecture and integration risk

### Typical Communication
- Technical design and architecture reviews
- Trade-off discussions with Product Managers
- Dependency and risk updates for Project Managers

### Interactions with Existing Roles
- Collaborate with Developers on design, implementation, and code reviews.
- Help Product Managers understand technical constraints and trade-offs.
- Surface technical dependencies and risks to Project Managers.
- Coordinate with Security/Compliance and Operations/SRE leads on nonfunctional requirements.

---

## QA / Test Leads

### Role Summary
QA and Test Leads define test strategy and quality gates, coordinating automated, integration, end-to-end, and exploratory testing across the delivery lifecycle.

### Responsibilities
- Define test coverage and test strategy
- Coordinate automated, integration, end-to-end, and exploratory testing
- Track quality risks and unresolved defects
- Help maintain the Definition of Done
- Provide release readiness evidence

### Goals
- Prevent defects from reaching production
- Maintain clear and measurable acceptance criteria
- Improve confidence in release decisions

### Typical Communication
- Test planning and defect triage
- Acceptance criteria reviews with Product Managers and UX
- Quality schedules and blockers for Project Managers
- Release readiness recommendations for Release/Delivery Managers

### Interactions with Existing Roles
- Work with Developers on testability and defect resolution.
- Work with Product Managers and UX/Product Designers on acceptance criteria and user behavior.
- Provide Project Managers with quality risks and delivery blockers.
- Support Release/Delivery Managers with go/no-go evidence.

---

## Data Analysts / Data / Metrics Owners

### Role Summary
Data Analysts and Metrics Owners define measurable success metrics, instrumentation requirements, and evidence for whether a solution achieved its intended outcomes.

### Responsibilities
- Define success metrics and reporting needs
- Specify instrumentation and telemetry requirements
- Validate data quality and metric interpretation
- Monitor adoption, quality, and outcome trends
- Communicate evidence for product decisions

### Goals
- Produce trustworthy, decision-ready evidence
- Ensure product outcomes are measurable
- Improve learning between releases

### Typical Communication
- Metric and experiment reviews with Product Managers
- Event and telemetry requirements with Developers
- Adoption and usability analysis with UX/Product Designers
- Outcome updates for Stakeholders

### Interactions with Existing Roles
- Partner with Product Managers to define success measures and validate outcomes.
- Work with Developers to define event and telemetry requirements.
- Work with UX/Product Designers to evaluate customer behavior and usability.
- Provide Stakeholders with evidence-based updates.

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads ensure that security, privacy, and regulatory requirements are identified and addressed throughout design, delivery, release, and operations.

### Responsibilities
- Identify security, privacy, and compliance requirements
- Support threat modeling and secure design reviews
- Coordinate security testing and remediation
- Support incident and audit readiness
- Document exceptions and required approvals

### Goals
- Reduce security and compliance risk
- Build privacy and security controls into delivery
- Maintain audit and incident readiness

### Typical Communication
- Security and threat-model reviews
- Risk and exception updates for Project Managers
- Remediation coordination with Developers and QA/Testing
- Release approval discussions with Release/Delivery Managers

### Interactions with Existing Roles
- Advise Technical Leads and Developers during design and implementation.
- Inform Product Managers of constraints that affect scope or priorities.
- Coordinate with QA/Testing on security testing and defect remediation.
- Work with Project Managers and Release/Delivery Managers on gated exceptions and approvals.

---

## Operations / SRE / On-call Owners

### Role Summary
Operations, SRE, and On-call Owners establish and maintain the operational requirements needed to run reliable services in production.

### Responsibilities
- Define monitoring, alerting, capacity, backup, and recovery requirements
- Participate in production readiness reviews
- Maintain incident response and on-call processes
- Identify operational risks and reliability improvements
- Support post-release verification and follow-up

### Goals
- Improve service reliability and operability
- Detect and recover from production issues quickly
- Reduce operational risk from releases

### Typical Communication
- Reliability and production-readiness reviews
- Deployment and rollback planning with Release/Delivery Managers
- Operational risk updates for Project and Product Managers
- Incident response and post-incident reviews

### Interactions with Existing Roles
- Consult Technical Leads and Developers on operability, observability, and recovery.
- Work with Release/Delivery Managers on deployment and rollback plans.
- Work with QA/Testing on reliability and recovery scenarios.
- Inform Project and Product Managers about operational risk and service expectations.

---

## Customer Support / Customer Success Representatives

### Role Summary
Customer Support and Customer Success Representatives represent customer and support needs, surface field insights, and prepare teams and customers for released changes.

### Responsibilities
- Represent customer and support needs
- Surface recurring issues and feedback
- Prepare support content and escalation routes
- Provide adoption and customer-impact feedback
- Help validate that solutions are understandable and usable

### Goals
- Improve customer experience and adoption
- Reduce avoidable support escalations
- Ensure launch communications and support readiness

### Typical Communication
- Customer insight reviews with Product Managers and UX
- Defect and adoption feedback with Developers and Project Managers
- Launch preparation with Release/Delivery Managers
- Stakeholder updates about customer impact

### Interactions with Existing Roles
- Share field insights and recurring issues with Product Managers and UX/Product Designers.
- Provide adoption and defect feedback to Project Managers and Developers.
- Work with Release/Delivery Managers on launch readiness and customer communications.
- Represent customer needs to Stakeholders.

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters and Delivery Facilitators improve team flow and delivery practices for teams using Scrum or similar iterative methods. This role is optional when a Project Manager or another team member already performs these responsibilities.

### Responsibilities
- Facilitate ceremonies and team routines
- Remove process-level impediments
- Support a sustainable and predictable delivery cadence
- Coach the team on continuous improvement
- Help maintain transparent team flow and backlog readiness

### Goals
- Improve team collaboration and delivery flow
- Remove avoidable process blockers
- Establish sustainable improvement practices

### Typical Communication
- Sprint planning and retrospective facilitation
- Delivery flow and impediment discussions
- Backlog readiness coordination with Product Managers

### Interactions with Existing Roles
- Support Project Managers with planning, ceremonies, and dependency coordination.
- Work with Developers and QA/Testing to maintain flow and backlog readiness.
- Help Product Managers prepare actionable, prioritized work.
- Escalate delivery risks that require stakeholder or sponsor decisions.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

