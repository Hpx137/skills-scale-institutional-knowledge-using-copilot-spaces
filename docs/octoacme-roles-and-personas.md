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

## Release Manager / Release Coordinator

### Role Summary
The Release Manager or Release Coordinator owns release readiness and coordinates the people, approvals, and communications needed to deploy a product safely.

### Responsibilities and Deliverables
- Maintain the release calendar, deployment checklist, and rollback plan
- Confirm environment, quality, operational, and stakeholder readiness
- Coordinate approvals and scheduled deployment activities
- Lead release communications, including status, change windows, and expected impact
- Track unresolved release blockers and post-release follow-up

### Goals and Success Measures
- Complete predictable, low-risk releases
- Reduce release delays caused by missing approvals or dependencies
- Measure deployment success, rollback frequency, and release-cycle time

### Typical Communication and Ceremonies
- Release planning and go/no-go meetings
- Release readiness reviews with QA and Operations
- Deployment status updates and post-release reviews

### Decision and Escalation Boundaries
- The Release Manager decides the operational sequence and timing within approved change windows.
- Launch or rollback authority remains with the accountable Product Manager or designated on-call approver where policy requires it.
- Escalate unresolved blockers, approval conflicts, or customer-impact risks to the Project Manager and relevant leadership promptly.

### Key Interactions
- Partners with **Project Managers** to align the release plan, dependencies, risks, and stakeholder communication.
- Works with **Developers** on deployment steps, feature readiness, rollback procedures, and known defects.
- Confirms test and quality evidence with **QA** and operational readiness with **SRE / Operations**.
- Coordinates customer-facing changes and impact messaging with **Product Managers** and stakeholders.

---

## Site Reliability Engineer / Operations Lead

### Role Summary
The Site Reliability Engineer or Operations Lead establishes availability and reliability goals and improves the team's ability to operate services safely in production.

### Responsibilities and Deliverables
- Define service-level objectives, operational readiness criteria, and escalation paths
- Review architecture and deployment practices for resilience and operability
- Improve monitoring, alerting, dashboards, logging, and incident response
- Support capacity planning, disaster recovery, and post-incident corrective actions

### Goals and Success Measures
- Improve availability, latency, and recovery targets
- Reduce incident frequency, alert noise, and mean time to recover
- Ensure operational ownership and runbooks are complete before launch

### Typical Communication and Ceremonies
- Architecture and operational readiness reviews
- SLO reviews and incident retrospectives
- On-call handoffs and capacity planning sessions

### Decision and Escalation Boundaries
- The SRE / Operations Lead defines operational standards and may recommend blocking a release when reliability criteria are unmet.
- The Product Manager or designated service owner decides whether an exception to SLO or readiness requirements is acceptable.
- Escalate recurring production risk, unresolved capacity limits, or material customer impact through the Project Manager and incident process.

### Key Interactions
- Partners with **Developers** and **Technical Leads** on observable, resilient designs and reliable runbooks.
- Works with **QA** to incorporate operational scenarios and failure testing into acceptance criteria.
- Coordinates deployment readiness and rollback support with the **Release Manager**.
- Shares security-sensitive operational risks with the **Security Lead** and delivery risks with the **Project Manager**.

---

## UX Designer / Researcher

### Role Summary
The UX Designer or Researcher represents users in planning and delivery by leading research, interaction design, and usability validation.

### Responsibilities and Deliverables
- Define research questions and conduct discovery and usability studies
- Create journey maps, wireframes, prototypes, and interaction specifications
- Validate designs against accessibility and usability requirements
- Translate findings into testable experiences and design acceptance criteria

### Goals and Success Measures
- Improve task success, usability, and accessibility
- Reduce avoidable design rework and usability defects
- Demonstrate customer evidence behind proposed product decisions

### Typical Communication and Ceremonies
- Discovery workshops and design critiques
- User research readouts and prototype validation sessions
- Design and acceptance reviews with Product, Engineering, and QA

### Decision and Escalation Boundaries
- The UX Designer decides the interaction approach within approved product constraints and evidence.
- Scope, priority, and customer-value trade-offs remain with the Product Manager.
- Escalate unresolved customer, accessibility, or evidence conflicts to the Project Manager and Product Manager before commitments are made.

### Key Interactions
- Partners with **Product Managers** to turn customer needs and success metrics into coherent experiences.
- Collaborates with **Developers** and **Technical Leads** on feasibility, implementation details, and technical constraints.
- Works with **QA** to define usable acceptance criteria and validate accessibility and regression scenarios.
- Shares user evidence with **Data Analysts** and stakeholders to inform prioritization.

---

## Security Lead / Security Champion

### Role Summary
The Security Lead or Security Champion provides security guidance and ensures that security risks and controls are addressed throughout delivery.

### Responsibilities and Deliverables
- Facilitate threat modeling and security risk reviews
- Recommend secure design, implementation, and operational controls
- Review security requirements, exceptions, and remediation plans
- Coordinate security validation and vulnerability follow-up

### Goals and Success Measures
- Reduce exploitable risk and prevent avoidable security defects
- Complete required security reviews within delivery timelines
- Track remediation age and recurrence of security findings

### Typical Communication and Ceremonies
- Threat modeling and security review sessions
- Risk review and remediation planning
- Security readiness checks during release and operations reviews

### Decision and Escalation Boundaries
- The Security Lead recommends controls and may identify a risk as release-blocking when policy or severity requires it.
- Risk acceptance is owned by the designated authority, not by individual Developers or the Project Manager.
- Escalate unresolved critical findings or policy exceptions through the Project Manager and accountable leadership.

### Key Interactions
- Advises **Developers** and **Technical Leads** on secure architecture and remediation.
- Works with **QA** to ensure security tests and abuse scenarios are included.
- Coordinates operational controls and incident handling with **SRE / Operations**.
- Partners with **Project Managers** and **Release Managers** to track approvals and release blockers.

---

## Data Analyst / Data Steward

### Role Summary
The Data Analyst or Data Steward defines how outcomes will be measured and validates that product and operational reporting is accurate and usable.

### Responsibilities and Deliverables
- Define metrics, measurement plans, baselines, and reporting requirements
- Validate event instrumentation, data lineage, and reporting quality
- Produce analyses and experiment readouts that support decisions
- Document metric definitions and resolve conflicting interpretations

### Goals and Success Measures
- Improve the completeness and reliability of decision data
- Establish clear, consistent success and health metrics
- Increase the use of evidence in prioritization and release decisions

### Typical Communication and Ceremonies
- Metrics planning and dashboard reviews
- Experiment readouts and stakeholder decision sessions
- Data quality triage and measurement validation

### Decision and Escalation Boundaries
- The Data Analyst owns metric definitions and interpretation within agreed data governance rules.
- The Product Manager makes product trade-offs based on evidence but does not alter measurement definitions without review.
- Escalate missing, conflicting, or unreliable data that could change commitments to the Project Manager and stakeholders.

### Key Interactions
- Partners with **Product Managers** to establish outcomes and evaluate experiments or releases.
- Works with **Developers** and **Technical Leads** to specify instrumentation and validate event design.
- Shares trustworthy quality and operational trends with **QA**, **SRE / Operations**, and stakeholders.
- Supports the **Project Manager** with evidence for status, risk, and benefit tracking.

---

## Technical Lead / Engineering Lead

### Role Summary
The Technical Lead or Engineering Lead owns technical direction for a delivery area and helps the team make coherent architecture and implementation decisions.

### Responsibilities and Deliverables
- Define and document architecture, technical approaches, and trade-offs
- Identify cross-component dependencies and technical risks
- Lead design reviews and establish engineering quality practices
- Coordinate technical planning, estimation, and delivery sequencing

### Goals and Success Measures
- Maintain an understandable, maintainable system and delivery path
- Resolve technical dependencies early and reduce avoidable rework
- Improve engineering quality, reliability, and review effectiveness

### Typical Communication and Ceremonies
- Technical design reviews and architecture discussions
- Sprint planning, estimation, and dependency workshops
- Code and operational readiness reviews

### Decision and Escalation Boundaries
- The Technical Lead decides implementation approaches within approved scope and architectural constraints.
- Product priority and externally committed scope remain with the Product Manager and Project Manager.
- Escalate material cost, timeline, or reliability trade-offs that cannot be resolved within the team.

### Key Interactions
- Partners with **Developers** on implementation design, code quality, and technical mentoring.
- Aligns delivery feasibility and dependencies with **Project Managers**.
- Translates customer and business priorities with **Product Managers** into sustainable technical plans.
- Coordinates with **SRE / Operations**, **Security**, and **QA** on non-functional and release readiness requirements.

---

## Support Lead

### Role Summary
The Support Lead represents customers and operational feedback, helping teams prepare for releases and close the loop on issues after launch.

### Responsibilities and Deliverables
- Aggregate customer and support-impact signals
- Prepare knowledge bases, support scripts, staffing plans, and escalation guidance
- Track known issues, release impact, and customer follow-up
- Coordinate incident communication and post-release feedback

### Goals and Success Measures
- Improve first-contact resolution and release readiness
- Reduce unresolved known issues and repeat support demand
- Shorten feedback loops from customers to delivery teams

### Typical Communication and Ceremonies
- Release preparation and support-readiness reviews
- Known-issue triage and incident updates
- Customer feedback reviews with Product and delivery teams

### Decision and Escalation Boundaries
- The Support Lead determines support response processes and prioritizes support-enablement work within operational capacity.
- Product severity and customer-commitment decisions are escalated to the Product Manager or designated incident authority.
- Escalate safety-critical, widespread, or material customer-impact issues through the incident and Project Management processes.

### Key Interactions
- Partners with **Product Managers** to communicate customer outcomes, common issues, and backlog evidence.
- Coordinates with **Developers** on known defects, fixes, workarounds, and incident follow-up.
- Works with **Release Managers** to prepare support teams and communicate expected release impact.
- Shares customer impact and recurring themes with **QA**, **SRE / Operations**, and stakeholders.

---

## Business Analyst / Business Owner

### Role Summary
The Business Analyst or Business Owner clarifies business requirements and process impacts and aligns stakeholders on scope and success criteria.

### Responsibilities and Deliverables
- Elicit and validate business and process requirements
- Document stakeholder needs, process changes, assumptions, and impacted groups
- Define scope boundaries and measurable business outcomes
- Support stakeholder alignment, change adoption, and readiness

### Goals and Success Measures
- Clarify requirements before implementation begins
- Increase stakeholder and process adoption
- Demonstrate measurable business outcomes and process improvements

### Typical Communication and Ceremonies
- Requirements and process workshops
- Scope and stakeholder reviews
- Readiness, benefit, and adoption check-ins

### Decision and Escalation Boundaries
- The Business Analyst identifies business impacts and options; the accountable Business Owner approves business scope and adoption decisions.
- The Product Manager owns product prioritization; the Project Manager owns delivery planning and governance.
- Escalate conflicting stakeholder needs or decisions outside agreed authority to the sponsor and Project Manager.

### Key Interactions
- Aligns scope and success measures with **Product Managers** and **Project Managers**.
- Works with **UX Designers** to validate process and user impacts.
- Gives **Developers** and **Technical Leads** clarification on business rules and edge cases.
- Partners with **Support Leads**, **Data Analysts**, and stakeholders on adoption, reporting, and benefit validation.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Projects do not need every persona; assign the relevant roles based on project scope and organizational structure.
- When multiple personas are assigned to one person, preserve explicit decision authority and escalation paths.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

