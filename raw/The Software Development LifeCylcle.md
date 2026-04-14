[[IBM backend]]

1. [software engineering]: application of scientific principles to the design of software
	1. An SWE designs builds and maintains software systems by writing and testing code, consult with stakeholders and third party vendors.
	2. SWE build systems while software developers implement specific functionalities
## SDLC

1. [SDLC]:the systematic process to develop high quality software, defined phases with their own deliverables, cycle of planning, design and development, minimize risk
	1. ADVANTAGES: gives a process to follow, each faze is well defined, facilitates communication, gives an overview of the process to stakeholders, responds to changing requirements
	2. [PHASES]
		1. [Planning]: requirements are Gathered, analyze, Documented and Prioritized. We have to consider he following when planning: the users, The purpose of the Solution, The inputs and Outputs, Compliance with legal standards, Risk Identification, Quality assurance and resources to be used as well as scheduling. prototyping is used to test small ideas or show stakeholders a small sale solution for clarification. Finally an [[SRS]] (Software Requirements Specs) is compiled with all requirements, all stakeholders must agree.
		2. [Design]: the SRC is used to create the architecture, it is reviewed by the team and stakeholders, a design doc is created before the dev phase. Transforms requirements into code, breaks down requirements into a set of components
		3. [Development]: Implementation by starting the coding process once the design doc is completed, coding tasks are assigned.
		4. [[Testing]]: once coding is complete we test to make sure stability is high and meets requirements from the SRS, bugs are reported, tracked and fixed. [[Testing]]
		5. [Deployment]: tested code is released usually in an User Acceptance testing env, once costumers signed off then we release to Prod.
		6. [Maintenance]: defined any other bugs, change requirements, code enhancements, UI issues
## Common Software Engineering processes
1. 
	1. the [[SRS]] encompasses the process of collecting and documenting the set of requirements the software will adhere to, includes uses cases the software may need to implement
	2. [Code Quality]: code must adhere to maintainability Readability testability and Security, it must fulfill the intended requirements without defects. Follow coding standards, use linters and commenting the code.
	3. [testing]: process of verifying if code matches stablished requirements, identify gaps, errors, etc.
	4. [Releases]: Alpha(Early release shown to stake holders), Beta(limited release and test software, should meet are requirements), and GA (General availability), 
	5. [[Documenting]]: system documentation is geared to technical users, explains software operation, Readme files, inline comments, guides

## Software Development Methodologies:
1. 
	1. [Waterfall method]: sequential, every output of a phase is the input of the other first plan, them design, then develop etc
	2. [V-Shape]:![[Pasted image 20260209123024.png]]
		1. as waterfall it is sequential
	3. [Agile]:  Collaborative software development model over multiple short cycle, each phase is  a sprint, meaning 4 to 5 weeks long, unit testing happens on each phase to minimize failure, final space is feedback where a small sprint demo is show to stake holders, feedback the is the input for the next sprint, can handle changes easily

## Software version:
1. 
	1. identified by version numbers, they indicate when the software was released, if any change is made the version indicates so, versioning is used to keep track of new software updates and patches.
	2. [numbering]: first numbers indicates a major release of software, second refers to minor changes to a piece of software, third is for bug fixes and patches, a forth numbers is a build number or date with even less significant changes
## Roles in SWE
1. [Scrum Master]: Ensure Team and individual success, focused on communication between all team members
2. [Stake Holder]: Define project requirements
3. [Sys Architect]: Design, describe and communicate architecture to members, inner structure of software
4. [UX]: user experience, make software intuitive and robust enough, how the user interacts with the software
5. [Developer]: implement architecture, incorporate specs
6. [QA engineers]: ensure product quality, write and execute test cases
7. [Site Reliability engineer/OPS/SRE]: tracks and communicates incidents, automate systems procedures and processes
8. [product manager]: has the vision of end user and end requirements, leads efforts, ensure product provides value to costumer
9. [tech writer]: writes documentation on end user for a non technical audience
## Application Developer tools
1. [[CI/CD]]: continuous integration and continuous deployment, lets dev send frequent changes, needs a build automation server.
2. [Build Tools]: transform code to binaries, important for project with many inter connected projects, automates tasks like downloading dependencies, compiling, packaging and running tests.
3. [packages]: bundle all necessary files for installation for user
4. [package managers]: locate download and install software from a repository, manages dependencies ton ensure package is installed with all requirements.
## Software stacks
1. as a minimum requires a Presentation layer, a logic and a data (so UI, Backend,  Database) but may also need a security layer and orchestration layer, or virtualization
2. [python-django]: large scale fast changing apps
3. [ruby on rails]: great for Json and XML data transfer
4. [LAMP]: linux, apache, MySQL, PHP -- loosely couple as changing the stack is easy
5. [MEAN]:  MongoDB, Express.js, Angular.js, Node.js -- all use js, open source, fast development
6. [MERN]:  MongoDB, Express.js, React.js, Node.js --
7. [MEVN]:  MongoDB, Express.js, Vue.js, Node.js --Vue is newer so doesn't have a lot of reusability
## interpreter vs compiled
1. [interpreted]: needs to be interpreted by an app or a web browser, it is translated to machine code, called scripting langs
2. [Compiled]:  You run on the PC, packaged into an exe
## software design and Architecture
1. Design and documentation takes place during the design
2. Architecture is the organization of the system
3. serves as a BP for devs
4. fundamental structs and behaviors 
5. Structural components and behavioral attributes are documented
	1. models and diagrams or UML are used
6. [structural elements] are modules and sub modules, they should be cohesive -> same components are grouped together, and loosely coupled -> changes between a component group does not effect other components
7. [Behavioral Models]: Describe what a system does but does not explain how,  communicate behavior. --plan out features in advance, easy communication between technical and non tech audiences 
###### many artifacts may be created during this phase
 1. [SDD]: collection of technical specs, design consideration such as assumptions, dependencies, constraints, objectives, methodologies.
 2. [Architectural Diagrams]: may show components, interactions, constraints, confines, [[architectural patterns]]
 3. [[UML diagrams]]: visually communicate structures and behaviors
	 1. [Interaction Diagrams]: shows relation
# Object Oriented Analysis and Design
[OOAD]-> Object oriented Analysis and Design: used when a system can be modeled via interaction with objects. [[UML diagrams]] can b used to show static and structure behavior in systems
OOAD allows for devs to work on different applications at the same time
1. Object are individual instances of a class that have attributes and actions they can take.
2. classes are blueprints for objects - >  [[class Diagrams]]
## Component based Architecture
--reusable, independent, replaceable, extensible, encapsulated, non-context specific
1. Decompose design into logical components
2. higher level abstractions than objects
3. Defines composes and implements loosely couple independent components so they work together to create an app
## Service oriented Architecture
1. [Services]: deployed independently and reused by many systems, has an unique always running instance.
2. loosely coupled services that communicate over a network, support the building of distributed systems that deliver services to other apps
3. a [Distributed Service] refers to multiple services located on different machines, services the coordinate interactions via a communication protocol such as HTTP
4. it appears to the end-user as a single coherent system
## Distributed system architectures
1. [Client Server]
2. [Three-tier]
3. [Peer to peer]
4. [Microservices]
## Application Environment
1. all required technologies including hardware, networking infrastructure needed to run an application
2. There are 3 main pre-prod environments: Dev, QA, Staging, staging is as close as possible to production but not meant for general users.
3. [Production Environment]: has the whole solution stack and is User Ready, takes load and non-functional requirements into consideration like: security, Scalability and reliability.
4. for [production environment]: we have [on-premise] - (resides in-house, has greater control of the app, org is responsible, more expensive than cloud).
## deployment components
1. [Firewall]: monitors in-between traffic in interior to exterior networks and vice versa, blocks data on a set of security rules
2. [Load balancer]: distribute traffic efficiently across servers, prevents server overload, 
3. [Web/App servers]: software or machines that provide resources, data, or applications to a client whereas a web server delivers web pages, images, files, and videos to client. responds in HTTP from a browser. and [APP] server provides the apps to the client and runs the app. stores data and determines how data is crated
4. [Proxy server]: server that lives between 2 tiers and handles requested between the tiers. used for load balancing, system organization, caching. firewall, encryption, scanning for malware.
5. [Database]: collection of related data stored on a computer, a [DBMS] controls de DB by exposing users and other programs to its connection  