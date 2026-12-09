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

## Release Managers

### Role Summary
Release Managers coordinate release readiness and deployment planning so changes can be delivered safely, with clear approvals, rollback plans, and stakeholder communication.

### Responsibilities
- Maintain the release schedule, readiness checklist, and go/no-go inputs
- Coordinate deployment plans, approvals, smoke tests, and rollback or mitigation procedures
- Confirm release notes and operational communications are prepared
- Track release blockers and make readiness status visible

### Goals
- Deliver predictable releases with minimal disruption
- Ensure owners, approvals, and recovery plans are clear before deployment

### Typical Communication and Interactions
- Coordinate timelines and risks with the Project Manager
- Confirm technical readiness, test results, and rollback steps with Developers and QA/Testing
- Align support readiness and customer communications with Support or Customer Success
- Share release status and decisions with Product Managers and stakeholders

### Key Handoffs and Escalation Points
- Handoff the deployment plan, runbook, and release status to the deployment/on-call owners
- Escalate unresolved readiness, quality, or schedule risks to the Project Manager and Product Manager; escalate business-impacting go/no-go decisions to the sponsor or designated approver
- Coordinate incident response and rollback with Developers, QA/Testing, and Support when verification fails

---

## Business Analysts

### Role Summary
Business Analysts translate business needs and stakeholder input into clear, actionable requirements, process descriptions, and acceptance criteria.

### Responsibilities
- Elicit, analyze, and document business requirements and workflows
- Clarify scope, assumptions, and edge cases with stakeholders
- Draft and refine specifications and acceptance criteria with the Product Manager
- Maintain traceability between needs, backlog items, and validation outcomes

### Goals
- Ensure the team builds the right solution against a shared understanding
- Reduce ambiguity, rework, and gaps in acceptance coverage

### Typical Communication and Interactions
- Partner with Product Managers on problem framing, backlog refinement, and scope decisions
- Work with stakeholders to validate needs and resolve conflicting requirements
- Review feasibility and edge cases with Developers
- Coordinate testable acceptance criteria and examples with QA/Testing

### Key Handoffs and Escalation Points
- Hand off validated requirements and acceptance criteria to the Product Manager for prioritization and to Developers and QA/Testing for implementation and verification
- Escalate conflicting requirements, unclear decision ownership, or scope changes to the Product Manager; inform the Project Manager when these affect schedule or dependencies

---

## UX/Design Leads

### Role Summary
UX/Design Leads define user experience requirements and design solutions, maintaining consistency and validating that product experiences are usable and accessible.

### Responsibilities
- Research user needs and translate findings into journeys, flows, and design requirements
- Create and maintain interaction designs, prototypes, and design-system guidance
- Review implementation for consistency with approved designs
- Plan usability validation and incorporate findings into design iterations

### Goals
- Deliver coherent, accessible, and usable experiences
- Surface design risks early and reduce user friction

### Typical Communication and Interactions
- Align user and business outcomes with Product Managers and stakeholders
- Collaborate with Developers on feasibility, implementation details, and design trade-offs
- Partner with QA/Testing to include usability, accessibility, and visual checks in validation
- Share design decisions and changes in team planning and reviews

### Key Handoffs and Escalation Points
- Hand off approved designs, interaction details, and acceptance considerations to Developers and QA/Testing
- Escalate usability or accessibility risks to the Product Manager and Project Manager when decisions affect scope or timeline
- Bring material changes in user needs or design direction to the Product Manager for prioritization

---

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters or Delivery Leads help the team work effectively by facilitating agile ceremonies, surfacing and removing impediments, and supporting continuous improvement. The role facilitates delivery rather than owning product priorities or project approvals.

### Responsibilities
- Facilitate planning, daily coordination, reviews, and retrospectives as agreed by the team
- Help identify blockers, dependencies, and ways to improve team flow
- Support clear working agreements and visibility of work
- Follow up on retrospective actions and escalate impediments the team cannot resolve

### Goals
- Enable sustainable, collaborative delivery
- Improve transparency and reduce delays caused by unresolved blockers

### Typical Communication and Interactions
- Coordinate day-to-day team ceremonies with Developers and QA/Testing
- Work with the Product Manager to ensure backlog items are understood and ready
- Align milestones, dependencies, and escalations with the Project Manager
- Share improvement opportunities and outcomes with the delivery team

### Key Handoffs and Escalation Points
- Hand off delivery progress, impediments, and dependency updates to the Project Manager and Product Manager
- Escalate blockers requiring cross-team authority or resourcing to the Project Manager
- Refer priority or scope decisions to the Product Manager; do not make those decisions on the Product Manager's behalf

---

## Security Leads

### Role Summary
Security Leads define and advise on security requirements, assess security risks, and help teams build and release systems securely.

### Responsibilities
- Identify applicable security requirements and threat scenarios
- Advise on secure design, implementation, and testing practices
- Review security risks, findings, and proposed mitigations
- Coordinate security reviews and verify that required findings have owners and follow-up plans

### Goals
- Reduce security risk while enabling safe delivery
- Ensure security concerns are identified, tracked, and addressed before release

### Typical Communication and Interactions
- Work with Developers on secure implementation and remediation
- Coordinate security testing and findings with QA/Testing
- Maintain risk visibility with the Project Manager and advise the Product Manager on security-related trade-offs
- Consult the Release Manager on security readiness and release blockers

### Key Handoffs and Escalation Points
- Hand off security requirements and review findings to Developers and QA/Testing with severity, owner, and remediation guidance
- Escalate critical vulnerabilities or suspected security incidents immediately through the security incident runbook and to Security on-call
- Escalate unresolved release-blocking risks to the Release Manager, Project Manager, and designated security approver; do not substitute for the formal security incident process

---

## Support or Customer Success Leads

### Role Summary
Support or Customer Success Leads prepare customer-facing and operational teams for changes, coordinate feedback, and help ensure support needs are addressed before and after release.

### Responsibilities
- Assess support impact and readiness needs for planned changes
- Prepare support guidance, FAQs, and escalation routes
- Coordinate customer communications with the appropriate product and release owners
- Gather and summarize customer feedback and recurring issues after release

### Goals
- Enable a smooth customer experience during launches and incidents
- Ensure support teams have timely, accurate information and clear escalation paths

### Typical Communication and Interactions
- Work with Product Managers to understand customer impact and expected outcomes
- Coordinate deployment timing and release communications with Release Managers
- Share operational questions and observed issues with Developers
- Provide readiness and customer feedback updates to stakeholders and Project Managers

### Key Handoffs and Escalation Points
- Hand off support materials, known issues, and escalation contacts to support teams before release
- Route product feedback to the Product Manager and technical defects or incidents to Developers and the incident/on-call process
- Escalate customer-impacting operational risks to the Release Manager and Project Manager; follow the incident communication process for active incidents

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads define how outcomes will be measured, ensure reporting needs are understood, and analyze performance after delivery.

### Responsibilities
- Translate product outcomes into measurable metrics and reporting requirements
- Define instrumentation and data-quality needs with engineering teams
- Establish baselines and dashboards where appropriate
- Analyze post-release results and communicate findings and limitations

### Goals
- Make product decisions more evidence-informed
- Ensure teams can reliably assess whether an initiative achieved its intended outcomes

### Typical Communication and Interactions
- Define success measures with Product Managers and stakeholders
- Coordinate instrumentation and data availability with Developers
- Align measurement timing and reporting needs with Project Managers
- Work with QA/Testing to validate event tracking and data quality

### Key Handoffs and Escalation Points
- Hand off metric definitions, instrumentation requirements, and validation steps to Developers and QA/Testing
- Provide post-release analysis to the Product Manager and Project Manager for outcome review and planning
- Escalate missing, unreliable, or privacy-sensitive data concerns to the Product Manager and appropriate data, privacy, or security owner before drawing conclusions

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
