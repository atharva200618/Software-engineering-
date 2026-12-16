# Experiment 1: Analysis and Identification of a Suitable Process Model

**Date:** 9 December 2026  **Course:** BCSE301P Software Engineering Lab  **Faculty:** Prof Anil Kumar K

## Project title, team and roles
**Campus Lost-and-Found Portal**

*Table 1: Team and roles*

| Name | Reg. no. | Role |
|---|---|---|
| Atharva Upadhyay | 24BAI0144 | Product owner |
|  |  | Architect |
|  |  | Quality lead |
|  |  | Scrum master and repository owner |

## Aim
To analyse the characteristics of our project and select, with written justification, the most suitable software process model.

## Tools used
MS Word, MS Excel, GitHub Projects

## Brief theory
A process model defines the activities a team performs, their order and their outputs. Waterfall runs each phase once, in sequence. Incremental delivers the system in planned parts. Prototyping builds a quick version to clarify unclear requirements. Spiral repeats cycles driven by risk analysis. Scrum delivers working increments in fixed-length sprints from a prioritised backlog. No model suits every project, so the choice depends on how stable the requirements are, the level of risk and how often users can give feedback.

## Procedure followed
1. Described the project, its users and main features.
2. Rated the project on six factors.
3. Shortlisted five process models.
4. Assigned criterion weights totalling 100.
5. Scored each model from 1 to 5.
6. Calculated weighted scores in a spreadsheet.
7. Selected the best model and tailored it to the team.

**Deviations:** None

## Project description
Students and staff often lose items on campus, and there is no single place to report or search for them. The Campus Lost-and-Found Portal lets owners report lost items and finders report found items. The system suggests matches between the two, notifies the owner, and lets the security office verify a claim before handing the item over. The actors are the finder, owner, security office and administrator, with an email/SMS notification service as the external system.

## Project characteristics
*Table 2: Project characteristics*

| Factor | Rating (1–5) | Reason |
|---|---|---|
| Requirement clarity | 3 | Reporting is clear; matching and claim rules are not |
| Expected requirement change | 4 | Matching rules will change after users try them |
| Technical risk | 3 | Poor matching gives wrong or missed results |
| Need for early delivery | 4 | Basic report and search is useful on its own |
| Availability of users for feedback | 4 | Students are easy to reach |
| Formal documentation or compliance | 2 | No regulator, but claim records should be kept |

## Models considered
Waterfall, Incremental, Spiral, Prototyping and Scrum.

## Weighted decision matrix
Weighted score = Σ (weight × score) ÷ 100

*Table 3: Weighted decision matrix*

| Criterion | Weight | Waterfall | Incremental | Spiral | Prototyping | Scrum |
|---|---|---|---|---|---|---|
| Handles changing requirements | 25 | 1 | 3 | 4 | 4 | 5 |
| Early working release | 20 | 1 | 4 | 2 | 2 | 5 |
| Frequent user feedback | 15 | 1 | 3 | 3 | 5 | 5 |
| Handles technical risk (matching) | 20 | 1 | 3 | 5 | 4 | 4 |
| Fits a 4-person student team | 10 | 4 | 4 | 2 | 3 | 4 |
| Documentation and traceability | 10 | 5 | 3 | 4 | 2 | 2 |
| **Weighted score** | **100** | **1.70** | **3.30** | **3.45** | **3.45** | **4.40** |

## Selected model and justification
**Scrum, with a one-week prototyping sprint (Sprint 0).**

1. Matching rules can be improved every sprint as users give feedback.
2. Lost and found reporting can be released early, with matching added later.
3. Sprint 0 lets us check the report and claim screens with students and the security office.
4. Short sprints suit a small team and show problems early.

## Tailoring
- **Sprint length:** 2 weeks, after a 1-week Sprint 0
- **Meetings:** sprint planning, short stand-up three times a week, sprint review, retrospective
- **Artefacts:** product backlog, sprint backlog, increment, and the models of Experiments 2–10
- **Tools:** GitHub, GitHub Projects, draw.io, Modelio, ProjectLibre

## Risks and mitigation
*Table 4: Risks and mitigation*

| Risk | Mitigation |
|---|---|
| Weak documentation in Scrum | Updating diagrams is part of the definition of done |
| Scope keeps growing | Product owner approves every backlog change |
| False ownership claims | Security office verifies identity and hidden item details |
| Poor matching accuracy | Start with category, date and location; refine using test data |
| Members busy during exams | Plan smaller sprints and keep a shared task board |

## Initial product backlog
1. As an owner, I want to register and log in so that my reports are private.
2. As an owner, I want to report a lost item so that it can be traced.
3. As a finder, I want to report a found item with a photo so that the owner can be located.
4. As an owner, I want to search found items by category, date and place.
5. As an owner, I want to see suggested matches for my lost report.
6. As an owner, I want to be notified when a match appears.
7. As an owner, I want to submit a claim with proof so that I can get my item back.
8. As a security officer, I want to approve or reject claims so that items go to the right person.
9. As a security officer, I want to record the handover so that there is a history.
10. As an administrator, I want to manage users and item categories.
11. As a finder, I want to track the status of the item I reported.

## Consistency check
This is the first experiment, so there are no earlier models. The backlog will be the input for Experiment 2.

## Result
The project was analysed on six factors and five process models were compared using a weighted matrix. Scrum scored highest (4.40 out of 5) and was selected, with a prototyping sprint at the start.

## Repository link and tag
https://github.com/atharva200618/Software-engineering-, tag `exp1-final`

## AI-use declaration
Claude (AI) was used for this experiment. It drafted the description, theory, ratings, weights, scores, justification, risks and backlog, and created the decision matrix spreadsheet (`exp1-decision-matrix.xlsx`).

What we accepted, changed and why: We reviewed the draft and accepted the ratings, weights and scores as they matched our project. We removed the draft note from the spreadsheet and added the lab date and repository link.
