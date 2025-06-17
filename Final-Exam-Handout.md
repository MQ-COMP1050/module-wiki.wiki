- Software Engineering (SE) is the systematic application of engineering principles to develop software in a reliable and efficient manner.
### SDLC (SOFTWARE DEVELOPMENT LIFE CYCLE)

**Process model** (like an instruction)
- a reference set of ***best practices*** that can be used for both process ***improvement*** and process ***assessment*** does not define a process, but its ***characteristics***

**Process** (actually do things)   a sequence of steps performed for a given purpose”
- ***the set of activities*** performed to ***develop, maintain, and deliver*** a software solution

### Models

**Waterfall**: Requirement Gathering, Design, Implementation, Verification, Deployment, Maintenance

**Prototyping** (Iterative model) is rapid throwaway program w evolutionary prototyping
 
**Spiral** - planning objectives or identify alternative solutions, a risk analysis and resovling, develop the next level of the product, plan the next stage phase

**RAD(Rapid application Development)** The rapid application development is you split the system into submodules into modules, and develop them separately and then you put them together.

**V model (tests)**: User acceptance, system, integration, unit testing

### Agile 12 Principles  
**1**. Our highest priority is to satisfy the customer through early and continuous delivery of valuable software **2**. Welcome changing requirements, even ate in development. Agile process harness change for the customer’s competitive advantage **3**. Deliver working software frequently from a couple of weeks to a couple of months, with a preference to the shorter timescale **4**. Business people and developers must work together daily throughout the project **5**. Build projects around motivated individuals. Give them the environment and support they need, and trust them to get the job done. **6**. The most efficient and effective method of conveying information to and within a development team is face-to-face conversation **7**. Working software is the primary measure of progress **8**. Agile processes promote sustainable development. The sponsors, developers and users should be able to maintenance a constant pace indefinitely **9**. Continuous attention to technical excellence and good design enhances agility **10**. Simplicity — the art of maximising the amount of work not done is essential **11**. The best architectures, requirements and designs emerge from self-organizing teams **12**. At regular intervals the team reflects on how to become more effective then tunes and adjusts its behavior accordingly.



**Common practices** consist of Scrum meetings, sprints, pair programming, retrospectives, coding standards, refactoring, Test-First and Test-Driven Development

**Scrum roles**: Project owner(chooses and prioritises features), Scrum master(track the team and removes blockers), Customer(feedback), Team(builds and tests features).  

**Scrum board**: Backlog view(all tasks), Sprint view(current), includes ToDo, InProgress, Done.

**KANBAN** (more flexible):[Cardboard, billboard] Backlog → To Do → In Progress → Review → Done.

### Requirements
**Functional** a feature or function that the system must perform.

**Non-functional** quality or performance. HOW WELL the system does(how fast, how secure, how many users, how hot...)

**Acceptance criteria**: ***GIVEN... WHEN... THEN...*** Detailed conditions that ensure that the requirements are met.
**DoD** AC is part of dod. Establishes the criteria user story must meet, To be ready for release and deployment, Checklist, acceptance gate
Element: Acceptance Criteria Met, Unit Tests Passed, Code Reviewed, Product Owner Acceptance

**User stories**: As a ROLE I want to GOAL so that BENEFIT

**Use case**: capture requirement, describe how users will perform tasks. Shows system behaviour from the user’s point of view.
A simple sequence of steps that starts with a user’s goal and ends when the goal is completed. 
Elements: Actor, Stakeholder, Primary Actor, Preconditions, Triggers, Main success scenarios [Basic Flow], Alternative paths [Alternative Flow]

**Structure**: Theme = the big picture goal→ Made up of multiple Epic → Each Epic contains multiple Stories -> subtasks

### Version Control

**Github** is a control system that is distributed NOT localized | **Git** is the application, GitHub is a way to view/interact

**Git commands**: git clone _url dir_| git add _file(s)_ | git commit | git status | git diff | git help _command_ | git pull | git push | git branch | git init | git reset | git checkout | git merge | git log | git tag

Debugging methods; hand tracing | Using print statements | Debugger

Coding styles define; Naming (variable, classes, functions), indentation, brackets, documentation

Test format; ID | Objective | Environment | Steps | Expected outcome | Actual outcome | Pass/Fail status

Acceptance testing; tests if a system meets customer expectations | System testing; Comprehensive testing of functional and non functional requirements | Integration testing; Tests combination of individual modules to form larger sub systems | Unit testing; tests individual program units such as functions or methods, in isolation

Test Driven Development (TDD) is writing a test to fail, write the minimum code, run all tests, refactor code

Definition of Done (DoD; Criteria to determine whether a task is actually completed | Defined by the team 

**System** = Is divided into subsytems - **Subsystem** = Can be divided up into packages - **Package** = divided up into classes - **Class** = functionality divided into different methods - **Distrubuted system** = is divided into clients and servers.

Testing Techniques: Black-box testing: input/output only without knowing internal code - White-box testing: internal logic (if, loops) 

### Key Testing Types 
Unit testing: tests smallest units (funcs/methods) - Integration testing: tests module interactions - System testing: tests full system vs requirements - Acceptance testing: does system meet user needs? - Regression testing: new changes/break anything?

**Testing artifacts** Test case: specific scenario - Test suite: group of cases - Test data: input values - Test config: how to run tests - Test result: pass/fail output

### Code Coverage Types 
Line: have all lines run at least once? - Branch: have both true/false paths run? - Path: all code paths incl. loops/branches? - Function: was each function called? - Condition: did each part of complex conditions (e.g. A && B) run both T/F?

**Code Review types** Peer Review = team review - Pair Programming = devs code together

### Unit Learning Outcomes (COMP1050)
ULO1: Work with version control, configuration management, unit/regression testing, issue tracking, and debugging tools. ULO2: Create a project plan. ULO3: Create and analyse design models. ULO4: Make engineering tradeoffs. ULO5: Demonstrate an understanding of software engineering culture and form camaraderie. 