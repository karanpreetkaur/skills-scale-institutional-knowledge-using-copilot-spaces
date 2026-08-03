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

## Engineering Lead / Tech Lead

### Role Summary
The Engineering Lead provides technical leadership, guides architecture decisions, and ensures the delivery team maintains engineering quality and velocity.

### Responsibilities
- Own technical architecture and design decisions
- Review and approve significant pull requests and design docs
- Identify, assess, and escalate technical risks
- Mentor and unblock developers
- Collaborate with the Project Manager on scope and timeline feasibility

### Goals
- Deliver technically sound, maintainable solutions
- Reduce technical debt and improve system observability
- Enable developer productivity through clear guidance and tooling

### Typical Communication
- Technical design reviews and architecture discussions
- Daily standups and sprint planning
- Async code review and PR comments

### Interaction with Existing Roles
- Works closely with **Developers** to provide guidance and unblock technical issues
- Partners with the **Project Manager** to assess feasibility and surface risks to timelines
- Aligns with the **Product Manager** on technical trade-offs and constraints

---

## UX / Design Lead

### Role Summary
The UX/Design Lead owns the user experience vision for the project. They ensure features are usable, accessible, and aligned with customer needs, and act as the design authority during planning and delivery.

### Responsibilities
- Define UX goals and design requirements from product specs
- Produce wireframes, prototypes, and final design assets
- Participate in sprint planning, reviews, and demos
- Conduct or coordinate usability testing
- Review front-end implementations against design specs

### Goals
- Deliver a consistent and high-quality user experience
- Reduce rework by catching design misalignments early
- Advocate for accessibility and inclusive design

### Typical Communication
- Design reviews and feedback sessions with developers
- Weekly alignment with Product Manager on priorities
- Demo presentations and user testing readouts

### Interaction with Existing Roles
- Collaborates with **Product Managers** to translate product requirements into design specs
- Works with **Developers** to ensure implementations match approved designs
- Shares usability findings with the **Project Manager** for backlog and planning consideration

---

## Security & Compliance Reviewer

### Role Summary
The Security & Compliance Reviewer ensures that all project deliverables meet security standards and applicable compliance requirements before release.

### Responsibilities
- Conduct security reviews of features and infrastructure changes
- Validate CI security scan results before release sign-off
- Maintain and evolve the security incident runbook
- Respond to and coordinate security incidents in partnership with on-call
- Advise on regulatory and compliance requirements

### Goals
- Prevent security vulnerabilities from reaching production
- Ensure compliance posture is maintained across projects
- Enable rapid and informed incident response

### Typical Communication
- Pre-release security review sign-off
- Incident communication and blameless retrospectives
- Periodic security briefings for the delivery team

### Interaction with Existing Roles
- Partners with the **Engineering Lead** to assess security posture of architecture decisions
- Coordinates with the **On-Call / Incident Responder** during security incidents
- Advises the **Project Manager** on compliance-related risks in the risk register

---

## Support / Customer Success Representative

### Role Summary
The Support/Customer Success Representative brings the customer perspective into the project lifecycle, ensuring releases account for real-world usage patterns and customer needs.

### Responsibilities
- Surface customer pain points and feature requests to the Product Manager
- Review and contribute to release notes and user-facing documentation
- Participate in retrospectives to share customer feedback
- Coordinate internal readiness for upcoming releases

### Goals
- Reduce customer-impacting issues post-release
- Improve the quality and clarity of user-facing documentation
- Build a feedback loop between customer insights and the product backlog

### Typical Communication
- Pre-release reviews and release note walkthroughs
- Monthly stakeholder updates
- Retrospectives and post-incident reviews

### Interaction with Existing Roles
- Feeds customer insights directly to **Product Managers** for backlog prioritization
- Collaborates with the **Project Manager** on stakeholder communication plans for major releases
- Works with the **On-Call / Incident Responder** after incidents to assess customer impact

---

## On-Call / Incident Responder

### Role Summary
The On-Call/Incident Responder is responsible for monitoring production systems and executing the incident response and rollback procedures when issues arise.

### Responsibilities
- Monitor production dashboards and respond to alerts
- Execute the rollback and incident playbook as defined in the Release & Deployment guide
- Communicate incident status to stakeholders per the Incident Communication template
- Lead or contribute to blameless post-incident retrospectives
- Ensure monitoring and alerting are configured before new releases

### Goals
- Minimize mean time to detection (MTTD) and mean time to resolution (MTTR)
- Maintain production reliability and system health
- Capture learnings from incidents to prevent recurrence

### Typical Communication
- Real-time incident channels and status updates
- Post-incident reports and retrospectives
- Pre-release readiness checks with Engineering Lead

### Interaction with Existing Roles
- Works with the **Engineering Lead** on pre-release readiness and post-incident root cause analysis
- Coordinates with the **Security & Compliance Reviewer** on security incidents
- Reports incident summaries to the **Project Manager** for risk register updates and stakeholder communication

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
