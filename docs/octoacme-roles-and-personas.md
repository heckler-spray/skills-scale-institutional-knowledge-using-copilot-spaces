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

## UX/Design Leads

### Role Summary
UX/Design Leads own user research, interaction and visual design, usability validation, and design-system consistency. They turn customer and business needs into usable solutions.

### Responsibilities
- Conduct or synthesize user research and usability testing
- Create interaction designs, prototypes, and visual specifications
- Define accessibility and design-system requirements
- Validate designs with users and project stakeholders
- Collaborate on trade-offs between usability, scope, and technical feasibility

### Goals
- Create accessible, consistent, and usable experiences
- Reduce rework caused by late discovery of user needs
- Validate solution approaches before full implementation

### Typical Communication
- Design reviews with Product Managers and Developers
- Research findings and prototypes shared with stakeholders
- Handoff reviews and ongoing implementation design support
- Project dependency and review planning with Project Managers

---

## QA/Test Leads

### Role Summary
QA/Test Leads define testing strategy and quality gates. They help teams build confidence that work meets functional, reliability, accessibility, and operational requirements.

### Responsibilities
- Define test plans, quality metrics, and release readiness criteria
- Build and maintain appropriate manual and automated test coverage
- Coordinate defect triage and verify fixes
- Review acceptance criteria for testability and completeness
- Assess quality risks and recommend mitigations

### Goals
- Prevent defects from reaching customers
- Make quality status visible and measurable
- Improve test coverage and feedback speed

### Typical Communication
- Test planning and acceptance-criteria reviews with Product and Project Managers
- Testability and defect-triage sessions with Developers
- Environment and verification planning with Release/DevOps Engineers
- Release-readiness reports with the delivery team

---

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts / Requirements Leads clarify business needs, capture processes and requirements, and resolve ambiguity. They ensure that proposed solutions address validated stakeholder needs.

### Responsibilities
- Document business processes, stakeholders, and requirements
- Facilitate discovery and requirements-validation workshops
- Translate business needs into clear workflows and acceptance details
- Maintain traceability between requirements and delivered outcomes
- Identify and escalate process or requirements conflicts

### Goals
- Reduce ambiguity and rework
- Ensure delivery work reflects validated business needs
- Keep requirements and decisions traceable

### Typical Communication
- Discovery sessions with stakeholders and Product Managers
- Requirements refinement and workflow reviews with Developers
- Dependency and decision tracking with Project Managers
- Acceptance and process validation with QA/Test Leads

---

## Release / DevOps Engineers

### Role Summary
Release / DevOps Engineers own deployment automation, environments, operational readiness, and the technical practices that enable safe, repeatable releases.

### Responsibilities
- Build and maintain delivery pipelines and deployment automation
- Provision and manage environments
- Define rollback, recovery, and observability expectations
- Coordinate release plans, approvals, and verification
- Integrate monitoring and operational feedback into delivery

### Goals
- Make deployments repeatable and reversible
- Improve reliability and recovery time
- Reduce manual release effort and environment-related delays

### Typical Communication
- Release planning and status coordination with Project Managers
- Pipeline, environment, and rollback reviews with Developers
- Environment, smoke-test, and verification coordination with QA/Test Leads
- Operational-readiness reviews with Security/Compliance Leads

---

## Security / Compliance Leads

### Role Summary
Security / Compliance Leads define security and compliance expectations, assess program risks, and guide teams toward controls that meet organizational and regulatory obligations.

### Responsibilities
- Perform threat, security, privacy, and compliance reviews
- Define required controls, evidence, and approval criteria
- Support risk assessment and remediation planning
- Review exceptions and escalations
- Validate that release and operational practices meet obligations

### Goals
- Prevent avoidable security and compliance exposure
- Make required controls explicit and measurable
- Resolve risks before they block or endanger delivery

### Typical Communication
- Risk and control reviews with Product Managers and Developers
- Security test and evidence planning with QA/Test Leads
- Operational-readiness reviews with Release/DevOps Engineers
- Escalations and approval tracking with Project Managers

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads define measurement plans, validate instrumentation, analyze outcomes, and communicate evidence that informs decisions.

### Responsibilities
- Define success metrics and measurement plans
- Specify and validate event instrumentation and data quality requirements
- Analyze experiments, adoption, performance, and customer outcomes
- Produce stakeholder-ready reports and recommendations
- Identify measurement gaps and data risks

### Goals
- Make outcomes observable and decision-ready
- Improve the reliability of product and delivery metrics
- Connect delivered work to customer and business impact

### Typical Communication
- Metric definitions and prioritization with Product Managers
- Instrumentation planning and implementation with Developers
- Data-quality and validation coordination with QA/Test Leads
- Reporting schedules and dependencies with Project Managers

---

## Customer Support / Success Leads

### Role Summary
Customer Support / Success Leads represent customer and operational experience. They surface recurring issues, help prepare customers for change, and communicate adoption or rollout feedback.

### Responsibilities
- Collect and summarize customer feedback and support trends
- Reproduce and prioritize customer-impacting issues
- Prepare support documentation and enablement materials
- Support rollout readiness and customer communication
- Validate that delivered solutions address real usage problems

### Goals
- Improve customer satisfaction and adoption
- Reduce issue recurrence and support burden
- Ensure customer evidence informs product and delivery decisions

### Typical Communication
- Feedback and prioritization reviews with Product Managers
- Issue reproduction and resolution updates with QA/Test Leads and Developers
- Customer communications and rollout planning with Project Managers
- Release timing and support readiness reviews with Release/DevOps Engineers

---

## Persona Interactions and Handoffs

The personas above complement the existing delivery roles rather than replacing them:

- **Initiation and discovery:** Product Managers frame outcomes, while UX/Design Leads validate user needs, Business Analysts capture requirements, Security/Compliance Leads identify obligations, and Data/Analytics Leads establish initial measures.
- **Planning and estimation:** Project Managers coordinate plans and dependencies; Developers and QA/Test Leads estimate implementation and verification work; Release/DevOps Engineers identify environment needs; and Customer Support/Success Leads represent rollout and support considerations.
- **Execution:** Developers implement, UX/Design Leads clarify experience decisions, QA/Test Leads verify quality, and Data/Analytics Leads validate measurement. Business Analysts resolve requirements ambiguity, and Project Managers maintain schedules and escalate cross-role blockers.
- **Release readiness:** Release/DevOps Engineers coordinate deployment and rollback; QA/Test Leads confirm quality gates; Security/Compliance Leads confirm required controls and evidence; Project Managers manage approvals and communications; and Customer Support/Success Leads prepare customer-facing readiness.
- **Outcome review:** Product Managers assess customer and business outcomes with Data/Analytics Leads, Customer Support/Success Leads, UX/Design Leads, and the delivery team. Project Managers facilitate retrospectives and follow through on process improvements.

Decision rights should remain explicit within each project. The Product Manager owns product trade-offs, the Project Manager owns delivery coordination, and technical, design, quality, security, and operational leads own decisions within their respective specialties. Cross-role conflicts should be recorded and escalated through the project risk or decision process.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

