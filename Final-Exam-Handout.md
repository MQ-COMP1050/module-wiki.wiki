***Unit Learning Outcomes (COMP1050)***
ULO1: Work with version control, configuration management, unit/regression testing, issue tracking, and debugging tools. ULO2: Create a project plan. ULO3: Create and analyse design models. ULO4: Make engineering tradeoffs. ULO5: Demonstrate an understanding of software engineering culture and form camaraderie. 

**Process model** (like an instruction) - a reference set of ***best practices*** that can be used for both process ***improvement*** and process ***assessment*** does not define a process, but its ***characteristics*** **Process** (actually do things)   a sequence of steps performed for a given purpose” - ***the set of activities*** performed to ***develop, maintain, and deliver*** a software solution

**Waterfall**: Req. Gathering, Design, Implementation, Verification, Deployment, Maintenance **P:** Structured **C:** Too Rigid **Prototyping** (Iterative model) is rapid throwaway program w evolutionary prototyping **P:** Flexible + Low Risk **C:** ++Cost & Time **Spiral** - planning objectives or identify alternative solutions, a risk analysis and resovling, develop the next level of the product, plan the next stage phase **P:** Easy adaptation **C:** Bad for small/lowbudget **RAD(Rapid application Development)** The rapid application development is you split the system into submodules into modules, and develop them separately and then you put them together. **P:** Fast, High user satisfaction **C:** Bad for complex/high-risk **V model (tests)**: User acceptance, system, integration, unit testing. **P:** Clear/Structured, good for defect detection **C:** Inflexible, No working software until late in.

**Agile Common Practices**: Daily meeting / scrum meeting, Planning Meeting, Sprints, Retrospectives, Daily/nightly build and continuous integration, Pair programming, Coding standards, Refactoring, Test-First and Test-Driven Development

**Agile 12 principles** **1**. Our highest priority is to satisfy the customer through early and continuous delivery of valuable software **2**. Welcome changing requirements, even ate in development. Agile process harness change for the customer’s competitive advantage **3**. Deliver working software frequently from a couple of weeks to a couple of months, with a preference to the shorter timescale **4**. Business people and developers must work together daily throughout the project **5**. Build projects around motivated individuals. Give them the environment and support they need, and trust them to get the job done. **6**. The most efficient and effective method of conveying information to and within a development team is face-to-face conversation **7**. Working software is the primary measure of progress **8**. Agile processes promote sustainable development. The sponsors, developers and users should be able to maintenance a constant pace indefinitely **9**. Continuous attention to technical excellence and good design enhances agility **10**. Simplicity — the art of maximising the amount of work not done is essential **11**. The best architectures, requirements and designs emerge from self-organizing teams **12**. At regular intervals the team reflects on how to become more effective then tunes and adjusts its behavior accordingly. **Common practices** consist of Scrum meetings, sprints, pair programming, retrospectives, coding standards, refactoring, Test-First and Test-Driven Development

**Scrum roles**: Project owner(chooses and prioritises features), Scrum master(track the team and removes blockers), Customer(feedback), Team(builds and tests features).  **Scrum board**: Backlog view(all tasks), Sprint view(current), includes ToDo, InProgress, Done.

**KANBAN** (more flexible):[Cardboard, billboard] Backlog → To Do → In Progress → Review → Done.

**Functional** a feature or function that the system must perform. **Non-functional** quality or performance. HOW WELL the system does(how fast, how secure, how many users, how hot...)

**Acceptance criteria**: ***GIVEN... WHEN... THEN...*** Detailed conditions that ensure that the requirements are met.

**User stories**: As a ROLE I want to GOAL so that BENEFIT

**Use case**: capture requirement, describe how users will perform tasks. Shows system behaviour from the user’s point of view.
A simple sequence of steps that starts with a user’s goal and ends when the goal is completed. 
|Elements: Actor, Stakeholder, Primary Actor, Preconditions, Triggers, Main success scenarios [Basic Flow], Alternative paths [Alternative Flow]

**Github** is a control system that is distributed NOT localized | **Git** is the application, GitHub is a way to view/interact **Git commands**: git clone _url dir_| git add _file(s)_ | git commit | git status | git diff | git help _command_ | git pull | git push | git branch | git init | git reset | git checkout | git merge | git log | git tag **Coding styles define**; Naming (variable, classes, functions), indentation, brackets, documentation

**Test format**; ID | Objective | Environment | Steps | Expected outcome | Actual outcome | Pass/Fail status

**Acceptance testing**; tests if a system meets customer expectations | **System testing**; Comprehensive testing of functional and non functional requirements | **Integration testing**; Tests combination of individual modules to form larger sub systems | **Unit testing**; tests individual program units such as functions or methods, in isolation **Test Driven Development (TDD)** is writing a test to fail, write the minimum code, run all tests, refactor code (Red -> Green ->Refactor)

**DoD** Definition of Done (DoD; Criteria to determine whether a task is actually completed | Defined by the team |  DoD includes: Acceptance Criteria Met, Unit Tests Passed, Code Reviewed, Product Owner Acceptance DoD (user story)[for one task] checks if one feature is fully complete (tests passed, code reviewed, criteria met). DoD (sprint confirms) [for whole sprint or release] all stories in the sprint are done and the product is ready to release.

**System** = Is divided into subsytems - **Subsystem** = Can be divided up into packages - **Package** = divided up into classes - **Class** = functionality divided into different methods - **Distrubuted system** = is divided into clients and servers.

**Testing Techniques**: Black-box testing: input/output only without knowing internal code - White-box testing: internal logic (if, loops) **Unit testing:** tests smallest units (funcs/methods) - **Integration testing:** tests module interactions - **System testing:** tests full system vs requirements - **Acceptance testing:** does system meet user needs? - **Regression testing:** new changes/break anything? **Testing artifacts** Test case: specific scenario - Test suite: group of cases - Test data: input values - Test config: how to run tests - Test result: pass/fail output **Test selection** Equivalence Class Partitioning (**ECP**):Group inputs into valid and invalid categories, and test one value from each group. |
Boundary Value Analysis (**BVA**):Test the values at the edges (just below, on, and just above) of valid input ranges.

**Code coverage types** - Line: have all lines run at least once? - Branch: have both true/false paths run? - Path: all code paths incl. loops/branches? - Function: was each function called? - Condition: did each part of complex conditions (e.g. A && B) run both T/F? **Statement Coverage**: Tests whether every line of code (statement) is executed at least once. | **Branch Coverage**:Tests whether every possible decision (true/false in if/else) is taken at least once. **Code Review types** Peer Review = team review - Pair Programming = devs code together - code walkthrough **Refactoring** improve code quality: no new feature; no change what the code does; often refactor after getting tests to pass **Cyclomatic Complexity** number of independent paths(if, while, for). **CC = E – N + 2**. E:edges. N:nodes. |. 1–5 = simple, 6–10 = moderate, 11+ = complex and risky

Core Ideas: **Modularity**: Break software into smaller parts. **Cohesion**: Group related functions together. **Separation of Concerns**: Each part has one responsibility. **Abstraction/Information Hiding**: Hide inner workings. **Coupling**: Minimise dependencies between parts.

Components build Systems
**Relationships**: Part-of (Subcomponent-of), Used-by, Extension-of, Depends-on, Inter-acts-with, Composed-of
**Components**: Control signals, Shared data, Message call, Events, Passed Data, Publish/Subscribe

**Architecture**
**MVC** (Model–View–Controller): - Model = manages data and logic. - View = handles display/output. - Controller = processes user input. **Layered Architecture**: System split into layers, layers can only communicate with adjacent layers. **Client-Server**: Clients send requests to a central server. **Peer-to-Peer**: Each node acts as both client and server. **Pipe and Filter**: data flows through a sequence of processing steps (filters) connected by pipes, with each filter transforming the data and passing it to the next.

***Software Design Principles***  Aim for low coupling and high cohesion

high cohesion: keeps related tasks together; separates unrelated ones; makes the code clearer and easier to manage. *Types of cohesion:* - Functional: Does one clear job or task. - Layer: Grouped by role or level in the system. - Communicational: Uses the same data. - Sequential: Output of one is input for the next. - Procedural: Steps must run in a set order. - Temporal: Happen at the same time or stage. - Utility: Mixed tools, not strongly related (low cohesion)

**Reduce Coupling** when one part of your program relies on another part to work. *Types of cohesion:* - Content Coupling(worst): One component changes or depends on the internal code of another. - Common Coupling: Components share global data or files. - Control Coupling: One tells another what to do (passes control flags). - Stamp Coupling: Share a big data structure but only use parts of it. - Data Coupling(good): Share only the needed variables (e.g. function arguments) - Message Coupling(good): Communicate only through messages or function calls. - External Coupling: Depend on external tools or hardware (e.g. printers, sensors)

**ACS Professional Conduct** 1)*Primacy of the public interest*: place interests of the public above others 2)*Enhancement of quality of life* 3)*Honesty* 4)*Competence* 5)*Professional development*: enhance own and staff professional development 6)*Professionalism*: overall