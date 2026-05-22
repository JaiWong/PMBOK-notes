# C303 IT Project Management - Master Exam Notes

Prepared from all content files in this folder:
- C303 Lesson 1, 3, 5, 7, 9 slide decks (6P PDFs)
- C303 Lesson 2, 4, 6, 8, 10 completed worksheets
- C303 Lesson 3 and 7 completed team problem statements
- PMBOK Guide 6th Edition and PMBOK Guide 7th Edition
- desktop.ini reviewed (no study content)

---

## 1) First-Principles Core (Must Know)

### What is a project?
A project is a temporary endeavor to create a unique product, service, or result.

### Project vs Operations
- Project: temporary, unique output, has a clear end.
- Operations: ongoing, repetitive, business-as-usual work.

### Why project management matters
Project management applies knowledge, skills, tools, and techniques to meet project requirements. Without it, common failures are:
- missed deadlines
- cost overruns
- poor quality and rework
- scope creep
- unhappy stakeholders

### Triple Constraint (plus quality)
- Scope (what must be delivered)
- Schedule/Time (when)
- Cost (budget)
- Quality is affected by trade-offs among the above.

If one changes, at least one other usually changes.

---

## 2) PMBOK 6 Framework Essentials

### 5 Process Groups
1. Initiating
2. Planning
3. Executing
4. Monitoring and Controlling
5. Closing

Important: Process Groups are not SDLC phases; they can repeat within phases.

### 10 Knowledge Areas
1. Integration
2. Scope
3. Schedule
4. Cost
5. Quality
6. Resource
7. Communications
8. Risk
9. Procurement
10. Stakeholder

### Key PMBOK 6 definitions to remember
- Stakeholder: any person/group/organization that can affect or be affected by the project.
- Program: related projects managed together for added benefits.
- Portfolio: projects/programs/operations grouped for strategic objectives.

---

## 3) PMBOK 7 Shift (High Exam Value)

PMBOK 7 shifts emphasis from process-heavy ITTO memorization to principles + performance domains + value delivery + tailoring.

### 12 PM principles (memorize in simple words)
1. Be a diligent, respectful, and caring steward.
2. Create a collaborative project team environment.
3. Effectively engage with stakeholders.
4. Focus on value.
5. Recognize, evaluate, and respond to system interactions.
6. Demonstrate leadership behaviors.
7. Tailor based on context.
8. Build quality into processes and deliverables.
9. Navigate complexity.
10. Optimize risk responses.
11. Embrace adaptability and resiliency.
12. Enable change to achieve the envisioned future state.

### 8 performance domains
1. Stakeholders
2. Team
3. Development Approach and Life Cycle
4. Planning
5. Project Work
6. Delivery
7. Measurement
8. Uncertainty

### PMBOK 7 delivery approaches
- Predictive: stable requirements, heavy upfront planning.
- Adaptive: evolving requirements, short cycles, frequent feedback.
- Hybrid: mix of predictive and adaptive.

---

## 4) Delivery Approaches + Cadence (Lesson 3 + Worksheets)

### Delivery cadence types
- Single delivery: one final release at end.
- Multiple delivery: staged releases.
- Periodic delivery: fixed schedule releases.
- Continuous delivery: frequent small releases.

### How to decide approach (exam language)
Consider:
- degree of innovation
- requirements certainty
- scope stability
- ease of change
- risk and regulations
- stakeholder dynamics
- schedule and funding constraints
- team capability and organization culture

### Worksheet examples you already solved
- RP Open House: predictive + single delivery
- POLITEMall: hybrid + multiple/incremental delivery
- CCA services: adaptive + continuous delivery
- Library services: iterative improvements + continuous service

Use these as case examples in scenario questions.

---

## 5) Scope Management (Lesson 5/6 Core)

### Purpose
Ensure the project includes all required work and only the required work.

### 6 Scope Management processes
1. Plan Scope Management
2. Collect Requirements
3. Define Scope
4. Create WBS
5. Validate Scope
6. Control Scope

### Data-gathering techniques for requirements
- brainstorming
- interviews
- focus groups
- questionnaires/surveys
- benchmarking
- expert judgment

### Charter vs Scope Statement
- Project Charter: high-level authorization, objectives, constraints, assumptions.
- Project Scope Statement: detailed scope boundary, deliverables, assumptions, constraints, acceptance details.

### WBS essentials
- Decompose deliverables into manageable work packages.
- Naming conventions:
  - Deliverables: noun (example: Test Report)
  - Activities/tasks: verb + noun (example: Conduct UAT)
  - Milestones: past-event wording (example: UAT Completed)

### Milestone vs Deliverable
- Deliverable: tangible output.
- Milestone: significant checkpoint/event (often 0 duration).

### Scope creep (very testable)
Definition: uncontrolled expansion of scope without corresponding change to time/cost/resources.

Common causes:
- direct user requests to developers without PM knowledge
- promising features before impact analysis
- weak change governance

Control method (PMBOK 7 aligned):
- evaluate value of requested change
- assess schedule/cost/resource impact
- submit to governance body/product owner/executive sponsor
- formal approval/rejection before implementation

---

## 6) Risk Management (Lesson 7/8 Core)

### What is risk?
An uncertain event/condition that can positively or negatively affect project objectives.
- Negative risk = threat
- Positive risk = opportunity

### Individual vs Overall project risk
- Individual risk: specific uncertain event (for risk register).
- Overall risk: total uncertainty exposure of the whole project.

### 7 Risk Management processes
1. Plan Risk Management (Planning)
2. Identify Risks (Planning)
3. Perform Qualitative Risk Analysis (Planning)
4. Perform Quantitative Risk Analysis (Planning)
5. Plan Risk Responses (Planning)
6. Implement Risk Responses (Executing)
7. Monitor Risks (Monitoring and Controlling)

### Qualitative vs Quantitative
- Qualitative: probability-impact matrix, prioritization, faster.
- Quantitative: numeric analysis of combined effects; used for deeper financial/schedule insight.

### EMV formula
EMV = Probability x Impact

From your completed worksheet example:
- Highest EMV risk: data communication equipment breakdown (EMV = 400)
- Best strategy chosen: Mitigate (redundancy + preventive maintenance)

### Threat response strategies
- Escalate
- Avoid
- Transfer
- Mitigate
- Accept

### Opportunity response strategies
- Escalate
- Exploit
- Share
- Enhance
- Accept

### Your camp risk examples to reuse in exam
- Threat: heavy rain disrupting campfire -> Mitigate with indoor backup activities.
- Threat: food delivery delay -> Transfer with service-level agreement and penalties.
- Opportunity: strong teamwork atmosphere -> Enhance through more team-building activities.
- Opportunity: strong positive feedback -> Exploit via good execution and publicity artifacts.

---

## 7) Schedule Management + CPM (Lesson 9/10 Core)

### 6 Schedule Management processes
1. Plan Schedule Management
2. Define Activities
3. Sequence Activities
4. Estimate Activity Durations
5. Develop Schedule
6. Control Schedule

### PDM dependencies (must memorize)
- FS (Finish-to-Start): successor starts after predecessor finishes.
- SS (Start-to-Start): successor starts after predecessor starts.
- FF (Finish-to-Finish): successor finishes after predecessor finishes.
- SF (Start-to-Finish): successor finishes after predecessor starts.

### Lead vs Lag
- Lead: overlap; successor starts earlier (shown as negative, e.g., FS-3d).
- Lag: waiting delay (shown as positive, e.g., FS+2d).

### CPM terminology
- ES = Earliest Start
- EF = Earliest Finish
- LS = Latest Start
- LF = Latest Finish

### Float formulas
- Total Float = LS - ES or LF - EF
- Free Float = ES(successor) - EF(current)

Rules:
- Critical path activities have zero total float.
- Free Float <= Total Float.
- Critical Path = longest-duration path; determines shortest possible project duration.

### CPM step sequence (exam writing format)
1. List activities and durations.
2. Identify dependencies.
3. Draw network diagram.
4. Forward pass (ES/EF).
5. Backward pass (LS/LF).
6. Calculate float.
7. Identify zero-float path as critical path.

### Change impact logic
- Delay on critical-path activity -> project end date slips immediately.
- Delay on non-critical activity -> may not slip unless delay exceeds float.

From your worksheet:
- Critical path example identified: A-B-D-F (14 days).
- If D extends by 3 days, new duration = 17 days; project delayed by 3 days.

---

## 8) Stakeholders, Roles, and Governance

### Key roles
- Project Sponsor: funds, approves, removes major obstacles, strategic alignment.
- Project Manager: leads planning/execution/control, communication, balancing constraints.
- Team members/functional leads: produce deliverables and domain decisions.

### Why stakeholder management matters
Stakeholders influence requirements, approvals, resources, and acceptance. Poor engagement causes rework, delays, and dissatisfaction.

### Internal stakeholders examples
Sponsor, PMO, team members, resource managers, steering committees.

### External stakeholders examples
Customers, end users, suppliers, regulators, competitors.

---

## 9) Fast Revision Tables

### A) Predictive vs Adaptive vs Hybrid
| Approach | Best Fit | Strength | Risk/Weakness |
|---|---|---|---|
| Predictive | Stable requirements | Control, baseline clarity | Low flexibility |
| Adaptive | Unclear/changing requirements | Fast adaptation, feedback-driven | Harder cost/schedule control |
| Hybrid | Mixed certainty | Balance of control and flexibility | Requires strong governance |

### B) Scope Creep Prevention Checklist
- Scope baseline documented
- Change request template used
- Value-impact analysis done
- Sponsor/CCB formal approval
- Baselines updated and communicated

### C) Risk Prioritization Checklist
- probability defined
- impact dimension defined (cost/schedule/scope/quality)
- owner assigned
- response strategy assigned
- trigger and contingency identified

### D) Critical Path Quick Check
- any zero-float activity = monitor tightly
- monitor near-critical paths (low float)
- recalculate after duration/dependency changes

---

## 10) High-Probability Exam Prompts (Model Answer Frames)

### Prompt 1: Explain project vs operations.
Model frame:
- define project (temporary + unique)
- define operations (ongoing + repetitive)
- give one practical example each

### Prompt 2: Explain scope creep and controls.
Model frame:
- define scope creep
- give 2 causes
- explain change control flow (request -> impact -> approval -> baseline update)

### Prompt 3: Differentiate qualitative and quantitative risk analysis.
Model frame:
- qualitative = prioritization by probability-impact matrix
- quantitative = numerical effect on project objectives (example EMV)
- when to use each

### Prompt 4: Explain CPM and critical path implications.
Model frame:
- define critical path as longest path with zero float
- mention forward/backward pass and float calculations
- explain effect of critical activity delay vs non-critical delay

### Prompt 5: Compare predictive, adaptive, and hybrid.
Model frame:
- one-line definition for each
- fit condition (stable, changing, mixed)
- one trade-off each

---

## 11) Your Personalized Memory Aids

### Process Groups mnemonic
IPEC-C = Initiating, Planning, Executing, Controlling/Monitoring, Closing

### Scope processes mnemonic
PCD-CVC = Plan scope, Collect reqs, Define scope, Create WBS, Validate scope, Control scope

### Risk responses mnemonic
Threats: EATMA = Escalate, Avoid, Transfer, Mitigate, Accept
Opportunities: ESEHA = Escalate, Share, Exploit, Enhance, Accept

### Schedule process mnemonic
PDSEDC = Plan schedule, Define, Sequence, Estimate, Develop, Control

---

## 12) 1-Day Exam Cram Plan

### Block 1 (60 min)
- Learn all definitions and distinctions (project/operations/program/portfolio/stakeholder).
- Memorize process groups + knowledge areas.

### Block 2 (60 min)
- Scope management + WBS + scope creep control flow.
- Practice one mini answer using themed party example.

### Block 3 (60 min)
- Risk processes + strategies + EMV formula.
- Rehearse camp and server EMV examples.

### Block 4 (60 min)
- Schedule dependencies, lead/lag, CPM, float formulas.
- Redo one critical-path scenario.

### Last 30 min
- Read fast revision tables only.
- Drill model answer frames.

---

## 13) Reliability Notes (to avoid common exam mistakes)
- Do not confuse Process Groups with life cycle phases.
- Do not describe critical path as "shortest path"; it is the longest-duration path.
- Do not treat milestones as deliverables.
- Do not approve scope changes informally.
- Do not ignore opportunities; risk includes positive events.
- For EMV, use probability in decimal form.

---

## 14) Final 2-Minute Pre-Exam Checklist
- I can explain project vs operations clearly.
- I can list 5 process groups and 10 knowledge areas.
- I can explain predictive/adaptive/hybrid with one use case each.
- I can define scope creep and explain formal change control.
- I can list all 7 risk processes and 5 threat strategies.
- I can compute EMV quickly.
- I can identify critical path and float formulas.

If all seven are yes, you are exam-ready.

---

## 15) Common Chapter Q&A

- **Chapter 1: First-Principles Core**
  - Q: What is the simplest way to tell a project from operations?
  - A: A project is temporary and creates a unique outcome; operations are ongoing and repetitive.
- **Chapter 2: PMBOK 6 Framework Essentials**
  - Q: What is the difference between process groups and knowledge areas?
  - A: Process groups describe when work happens in the project life cycle; knowledge areas describe what project management knowledge is being applied.
- **Chapter 3: PMBOK 7 Shift**
  - Q: Why does PMBOK 7 matter in exam answers?
  - A: It shifts focus to principles, performance domains, tailoring, and value delivery instead of heavy ITTO memorization.
- **Chapter 4: Delivery Approaches + Cadence**
  - Q: When should you choose adaptive delivery over predictive delivery?
  - A: Choose adaptive delivery when requirements are still evolving and frequent feedback is needed.
- **Chapter 5: Scope Management**
  - Q: What is scope creep and how do you control it?
  - A: Scope creep is uncontrolled expansion of work. Control it by reviewing change requests, assessing impact, getting formal approval, and updating baselines.
- **Chapter 6: Risk Management**
  - Q: What is the difference between qualitative risk analysis and EMV?
  - A: Qualitative analysis ranks risks by probability and impact; EMV is a quantitative calculation using probability × impact to compare expected value.
- **Chapter 7: Schedule Management + CPM**
  - Q: What is the critical path?
  - A: It is the longest-duration path with zero total float, so any delay on it delays the project finish date.
- **Chapter 8: Stakeholders, Roles, and Governance**
  - Q: What is the sponsor's role versus the project manager's role?
  - A: The sponsor funds and authorizes the project at a strategic level, while the project manager plans, coordinates, and controls day-to-day execution.
