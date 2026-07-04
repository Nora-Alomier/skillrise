# SkillRise — Software Architecture Design

SkillRise is a conceptual platform designed to connect unemployed individuals with companies offering short-term tasks and micro-projects, using AI-driven matching, secure escrow payments, and a rating/review system to build trust on both sides.

This repository is **not a codebase** — it is an architectural design project completed for the SE322 course at Prince Sultan University. The focus of the work is on analyzing the system's requirements and designing a sound software architecture for it: choosing an architectural style, applying design patterns, and modeling the system through multiple structural and behavioral views.

## Team

Sarah Almuhaini, Nora Alomier, Norah Aljasser, Aljoharah Alqahtani, Reema Alnasser, Reema Alhumayed

**Supervised by:** Ms. Sally Almanasra

## About the Project

SkillRise addresses two connected problems: unemployed individuals often lack ways to gain real work experience, and companies often have small tasks they can't easily outsource. The platform concept:

- Connects job seekers with companies through short-term, task-based opportunities
- Uses AI-driven matching to recommend the most compatible tasks/candidates
- Handles all payments securely through an escrow system (funds held until task approval)
- Builds trust through mutual ratings and reviews

## Documentation

The full software design documentation (Phase 5) is available in [`docs/SkillRise_SDD_Phase5.pdf`](docs/SkillRise_SDD_Phase5.pdf), covering:

1. **Introduction** — overview, purpose, scope, functional & non-functional requirements, definitions, references
2. **Architectural Representations (4+1 View Model)** — user view (use cases), logical view (class & sequence diagrams), process view (activity diagram), development view (component diagram), physical view (deployment diagram)
3. **Quality Attributes and Scenarios** — usability, security, performance, safety
4. **Architectural Style & Design Patterns** — see below
5. **Prototype** — UI mockups for job seeker and employer flows

## How We Approached the Architecture

Rather than jumping straight to code, the project focused on working through the architectural decisions that would shape the system:

- **Choosing a style:** We evaluated the system's needs — clearly separable concerns (user interaction, business logic, data management), and features like authentication, AI matching, payments, and reviews — and settled on a **Modular Layered Architecture** (Presentation → Application → Domain → Data), since it lets each layer evolve independently without breaking the rest of the system. We also layered in a **Pipes-and-Filters** pattern for step-by-step workflows like task validation, fraud checking, and matching.
- **Choosing design patterns:** We identified specific structural problems in the system and matched each to a pattern that solves it:
  - **Abstract Factory** — for creating related object *families* together (e.g., a user type paired with its matching payment gateway), keeping them consistent.
  - **Factory Method** — for centralizing how different user roles (Job Seeker, Employer, Admin) are created, so the rest of the system doesn't need to know the creation details.
  - **Observer** — for real-time, loosely-coupled notifications (e.g., notifying workers when a new task is posted).
- **Modeling the system:** We used the 4+1 View Model to represent the architecture from multiple angles (use cases, classes, sequences, activities, components, deployment), so the design could be checked for consistency and completeness against the requirements before any implementation would begin.

## Compliance Considerations

The design considers alignment with:
- PDPL (Saudi Personal Data Protection Law, 2021)
- SAMA (Saudi Central Bank) payment regulations
- NCA (National Cybersecurity Authority) security controls
- GDPR best practices

## Repository Structure

```
skillrise/
├── README.md
└── docs/
    └── SkillRise_SDD_Phase5.pdf   # Full Software Design Document
```

## License

This project was created for academic purposes as part of the SE322 course at Prince Sultan University.
