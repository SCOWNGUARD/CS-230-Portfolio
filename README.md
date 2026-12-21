# CS 230 Portfolio: The Gaming Room

This repository contains the completed software design document prepared for
The Gaming Room, along with a reflection on the design work and the decisions
behind it.

**Artifact:** [Gaming Room Software Design Document](./CS_230_Project_Three_Software_Design_FINAL.pdf)

## Reflection

### Client and Software Requirements
The Gaming Room was the client for this project, and Creative Technology
Solutions acted as the developer. The company owned a game called Draw It or
Lose It, in which teams compete to guess a puzzle while the application displays
clues from a large library of stock drawings. The game ran only as an Android
application, and the client wanted a web based version that could serve every
platform from a single application. The design proposed a single central game
service that runs on a server, which players reach through a web browser on
Windows, Mac, Linux, or a mobile device. The core requirements were support for
one or more teams per game, multiple players per team, unique game and team
names, a single game instance in memory enforced through unique identifiers,
and secure delivery over the web.

### Strengths in Developing the Documentation
The documentation translated the client's requirements into a clear and
maintainable object oriented design. A shared Entity base class gave Game, Team,
and Player a single identifier and name so that the same code was not repeated
across three classes, the Singleton pattern ensured that only one GameService
could exist in memory, and the Iterator pattern enforced unique names by
searching each list before a new object was created. The document also presented
these decisions to two different audiences, offering the client a plain language
overview while giving the development team the precise class structure, UML
diagram, and design patterns needed to build the application.

### Value of the Design Document in Development
Establishing the architecture, the class relationships, and the design patterns
before writing code provided a dependable blueprint. Modeling the domain in UML
clarified how Entity, Game, Team, Player, and GameService relate to one another
and exposed where established patterns, such as Singleton and Iterator, would
satisfy specific requirements. Mapping these pieces first reduced guesswork and
produced a more organized and intentional prototype.

### Area for Revision
If I revised one part of the work, I would strengthen the Evaluation section.
The comparison of Mac, Linux, Windows, and mobile platforms is thorough, but it
is presented as dense prose inside a table, which makes the final
recommendation harder to trace back to the evidence. I would add a short scoring
summary that rates each platform against cost, hosting suitability, security,
and required expertise, so that the recommendation to host on a Linux server is
supported by a clear side by side result rather than paragraphs the reader must
weigh on their own.

### Interpreting and Implementing User Needs
I interpreted the user's needs by focusing on how a player actually experiences
the game. A player expects to join from any device, without installing an
application, and to see the same drawing and the same timer at the same moment
as everyone else so that play stays fair. Those needs shaped the design directly,
leading to a client and server model, a server maintained clock delivered over a
persistent connection, and central storage of games, teams, and players so that
names and identifiers remain unique. Considering user needs is essential because
software that ignores them fails regardless of how sound the engineering is. The
purpose of the design is to serve the people who use the product.

### Design Approach and Future Strategies
My approach began with the requirements, moved to a set of design constraints,
and then to a domain model that captured the classes and their relationships.
From there I identified the object oriented principles and design patterns that
resolved each requirement, evaluated the available operating platforms, and
recommended hosting on a Linux server with a relational database for persistence
and HTTPS for secure communication. In future projects I would keep analyzing
requirements before committing to a design, diagram the system early with UML,
prototype the critical pieces to test my assumptions, and compare architectural
trade offs in a structured way before building.
