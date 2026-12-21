# CS 230 Portfolio: The Gaming Room

This repository contains the completed software design document prepared for
The Gaming Room, accompanied by a reflection on the design process and the
decisions behind it.

**Artifact:** [Gaming Room Software Design Document](./Gaming_Room_Software_Design_Document.pdf)

## Reflection

### Client and Software Requirements
The Gaming Room was the client for this project. The company had developed a
game titled "Draw It or Lose It," in which players compete in teams to identify
an image before time expires. The game originally ran only as an Android
application, and the client wanted it redesigned as a web application capable of
running across multiple platforms, including Windows, macOS, Linux, and mobile
devices, from a single codebase. The core requirements included support for
teams composed of multiple players, enforcement of unique names for every game,
team, and player, a constraint allowing only one active game instance in memory
at any time, and an architecture able to scale within a distributed web
environment.

### Strengths in Developing the Documentation
The documentation effectively translated the client's requirements into a clear
and maintainable object oriented design. A shared Entity base class allowed
Game, Team, and Player to inherit common attributes rather than duplicating
code, the singleton pattern guaranteed that only one game instance could exist,
and the iterator pattern ensured that names remained unique across all entities.
Equally important, the document communicated these technical decisions clearly
to two distinct audiences: the client, who required a plain language overview,
and the development team, who required precise implementation detail.

### Value of the Design Document in Development
Establishing the architecture, class relationships, and design patterns before
writing any code provided a dependable blueprint for implementation. Modeling
the domain in UML clarified the class hierarchy and revealed where established
design patterns would resolve recurring problems. This preparation reduced
rework and produced a more organized and intentional codebase.

### Area for Revision
If I were to revise one portion of the work, I would strengthen the evaluation
of development environments and the accompanying platform recommendation. I
would expand the comparison of operating platforms to address cost, security,
and scalability in greater depth, presenting the trade offs in a structured
format so that the recommendation to pursue a web solution is supported by
concrete evidence rather than a general summary.

### Interpreting and Implementing User Needs
I interpreted the user's needs by focusing on the actual experience of the
player, who expects to access the game from any device, without installation,
and to encounter consistent behavior regardless of operating system. That
priority led directly to the recommendation of a web based client/server
solution. Considering user needs is essential because software that overlooks
them will ultimately fail, however sound its underlying engineering may be. The
purpose of the design is to serve the people who use the product.

### Design Approach and Future Strategies
My approach began with a careful analysis of the requirements, followed by the
construction of a domain model, the identification of appropriate design
patterns, and an evaluation of platforms against those requirements. In future
projects I would continue to analyze requirements before committing to a design,
diagram the system early using UML, prototype critical components to validate
assumptions, and assess architectural trade offs systematically before
implementation.
