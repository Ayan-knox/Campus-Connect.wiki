
In our project, we address the pain points and unmet needs of students within our college
campus environment, while they conduct co-curricular and extra-curricular activities. We
identify pains in the processes, such as the lack of organization due to conversations
fragmented across multiple existing communication platforms. It results in difficulties for the
users to keep track of the conversations between themselves. This also causes problems with
the discoverability of relevant content (e.g. notices) which is a great overhead for the
dissemination of relevant information. We also analyzed their unmet needs such as the
requirement for an authentication mechanism to onboard users and the necessity of
moderation (textual and visual) during interactions on the existing platforms.
To tackle these issues, we propose the development of a streamlined platform for interactions
on campus, maintained by the students of themselves. This platform allows us to address these
challenges in our innovative ways and manage user onboarding effectively. Additionally, it
enables us to automate various manual workflows throughout the college campus.
In response to these pain points and unmet needs, we developed the prototype for such a
platform called Campus Connect . It provides a single point of contact to all stakeholders
inside the college. We also implemented the automation of a workflow request approval
process for clubs, inside this prototype.
To navigate through the development process and manage the complexity of project while
ensuring the submission of various deliverables in due time, we adopted the Agile
methodology using Kanban as the choice of Agile framework.
ii
LIST OF FIGURES
Fig 1.1: Workflow of a Generic Event managed by Students ..................................... 1
Fig 1.2: Stakeholders inside the campus ...................................................................... 2
Fig 2.1: Flow of Club Operations ................................................................................ 5
Fig 2.2: Year-Round Plan Approval & Funds .......................................................... 6
Fig 2.3: Planning of the Event ..................................................................................... 7
Fig 2.4: Preparing for the Event ................................................................................... 7
Fig 2.5: Data Collected on Requested Functionalities from Survey ............................ 9
Fig 3.1: Project Kanban Board ................................................................................... 11
Fig 3.2: SDLC for our project .................................................................................... 12
Fig 4.1: MERN Stack ................................................................................................. 14
Fig 5.1: Architecture Diagram for Campus Connect app .......................................... 21
Fig 6.1: Data Model for User Schema ....................................................................... 25
Fig 6.2: JWT Token Exchange .................................................................................. 27
Fig 6.3: Token Extraction in Auth Middleware ......................................................... 27
Fig 6.4: User Registration and Login API Flow ..................................................... 28
Fig 6.5: Document model for Messages and Groups ................................................. 30
Fig 6.6: Timestamp Extraction in Time Middleware................................................. 31
Fig 6.7: MongoDB Aggregation Pipleine .................................................................. 31
Fig 6.8: Real-time updates over WebSocket Server .................................................. 32
Fig 6.9: Messaging and Groups API Flow.............................................................. 33
Fig 6.10: Conceptual Model of a Club....................................................................... 34
Fig 6.11: Schema for Clubs and Roles....................................................................... 35
Fig 6.12: RBAC Mechanism...................................................................................... 36
Fig 6.13: Permitted Actions API ................................................................................ 37
Fig 6.14: Document model for Files .......................................................................... 39
Fig 6.15: Media Server API Flow ........................................................................... 40
Fig 6.16: Request Templating Mechanism ................................................................ 43
Fig 6.17: Document model for Requests ................................................................... 44
iii
Fig 6.18: Document generation using Adobe API ..................................................... 45
Fig 7.1: Dockerfile for Campus Connect application ................................................ 47
Fig 7.2: Working of Docker Volume ......................................................................... 48
Fig 7.3: Docker Compose for Campus Connect application ..................................... 49
iv
CONTENT
ABSTRACT .......................................................................................................................................... i
LIST OF FIGURES ............................................................................................................................ ii
CONTENT .......................................................................................................................................... iv
CHAPTER 1: INTRODUCTION ...................................................................................................... 1
1.1 Background ............................................................................................................................. 1
1.2 Challenges ............................................................................................................................... 2
1.2.1 Pain Points ...................................................................................................................... 2
1.2.2 Unmet Needs ................................................................................................................... 3
1.3 Motivation ............................................................................................................................... 3
1.4 Problem Statement .................................................................................................................. 4
1.5 Objectives ................................................................................................................................ 4
CHAPTER 2: ASSESSMENT AND SURVEYS .............................................................................. 5
2.1 Clubs ....................................................................................................................................... 5
2.2 Functionalities......................................................................................................................... 8
CHAPTER 3: DEVELOPMENT WORKFLOW .......................................................................... 10
3.1 Agile ...................................................................................................................................... 10
3.2 Kanban .................................................................................................................................. 10
3.3 SDLC ..................................................................................................................................... 12
CHAPTER 4: TECHNOLOGY STACK MERN ........................................................................ 13
4.1 Analysis ................................................................................................................................. 13
4.1.1 Trade Studies ................................................................................................................ 13
4.1.2 Team Characteristics ..................................................................................................... 13
v
4.2 MERN Stack .......................................................................................................................... 14
4.2.1 Features and Benefits .................................................................................................... 14
4.3 Front End .............................................................................................................................. 15
4.3.1 React Library for Building Modular Frontend ........................................................... 15
4.3.2 Library vs Framework................................................................................................... 15
4.3.3 React Router ................................................................................................................. 16
4.3.4 Redux State Management .......................................................................................... 16
4.3.5 Vite Project Setup and Build Tool ............................................................................. 16
4.4 Backend ................................................................................................................................. 17
4.4.1 Programming Language - JavaScript ............................................................................ 17
4.4.2 Framework - Express (Node.js) .................................................................................... 17
4.5 Persistence ............................................................................................................................ 18
4.5.1 Polyglot Persistence ...................................................................................................... 18
4.5.2 MySQL ......................................................................................................................... 18
4.5.3 MongoDB ..................................................................................................................... 19
4.5.4 NodeCache .................................................................................................................... 19
CHAPTER 5: ARCHITECTURE & SYSTEM DESIGN ............................................................. 20
5.1 System Architecture ............................................................................................................... 20
5.1.1 MVC Pattern ................................................................................................................. 20
5.1.2 Modular Monolith ......................................................................................................... 21
5.3 Components ........................................................................................................................... 22
5.3.1 Client ............................................................................................................................. 22
5.3.2 Server ............................................................................................................................ 22
5.3.3 Models .......................................................................................................................... 23
CHAPTER 6: IMPLEMENTATION ............................................................................................. 24
6.1 Signup and Login .................................................................................................................. 24
6.1.1 Requirements ................................................................................................................ 24
6.2 Development of Signup / Login Functionality ....................................................................... 24
6.2.1 Auxiliary Tables ........................................................................................................... 25
6.2.2 Connection Pooling ....................................................................................................... 25
vi
6.2.3 OTP Generation and Verification ................................................................................. 26
6.2.4 AWS Simple Email Service .......................................................................................... 26
6.2.5 JWT JSON Web Token ............................................................................................. 26
6.3 API Flow for Signup / Login Functionality ........................................................................... 28
6.4 Messaging and Chatrooms .................................................................................................... 29
6.4.1 Requirements ................................................................................................................ 29
6.5 Development of Messaging and Chatrooms Functionality ................................................... 29
6.5.1 Designing document model for Messages and Groups ................................................. 29
6.5.2 Pagination of Messages................................................................................................. 30
6.5.3 Time Middleware .......................................................................................................... 30
6.5.4 Mongo Aggregator ........................................................................................................ 31
6.6 WebSocket Server .................................................................................................................. 32
6.7 API Flow for Messaging and Chatrooms Functionality ....................................................... 33
6.8 Clubs & Role-Based Access Control ..................................................................................... 34
6.8.1 Clubs inside the campus................................................................................................ 34
6.8.2 Roles inside a Club ....................................................................................................... 34
6.9 Development of Clubs and RBAC Functionality ................................................................... 35
6.9.1 Schema for Clubs and Roles ......................................................................................... 35
6.9.2 Mechanism for Role-Based Access Control ................................................................. 35
6.9.3 Actions API ................................................................................................................... 36
6.10 Media Server ....................................................................................................................... 38
6.10.1 Requirements .............................................................................................................. 38
6.11 Development of Media Server ............................................................................................. 38
6.11.1 Designing document model for Files .......................................................................... 38
6.11.2 Multer A Node.js middleware .................................................................................. 39
6.11 API Flow for Media Server ................................................................................................. 40
6.12 Request Templating ............................................................................................................. 41
6.12.1 Benefits of Request Templating .................................................................................. 41
6.12.2 Requirements .............................................................................................................. 42
vii
6.13 Development of Request Templating Functionality ............................................................ 42
6.13.1 Request Engine ........................................................................................................... 42
6.13.2 Mechanism for Request Templating ........................................................................... 42
6.13.3 Designing document model for Requests ................................................................... 43
6.13.4 PDF Generator ............................................................................................................ 44
6.13.5 Document Persistor ..................................................................................................... 44
CHAPTER 7: CONTAINERIZATION .......................................................................................... 46
7.1 Why Containerize the Application?....................................................................................... 46
7.2 Docker ................................................................................................................................... 47
7.2.1 Dockerfile ..................................................................................................................... 47
7.2.2 Docker Volumes ........................................................................................................... 48
7.2.3 Docker Compose ........................................................................................................... 48
CHAPTER 8: CONCLUSION & FUTURE SCOPE ..................................................................... 51
8.1 Future Scope ......................................................................................................................... 51
8.2 Conclusion............................................................................................................................. 51
1
CHAPTER 1: INTRODUCTION
1.1 Background
Traditional methods of communication and coordination within college campuses
have often proven to be cumbersome and time-consuming. Students, clubs, and faculty
members faced challenges in staying connected and effectively communicating important
information. This lack of efficient communication often led to missed opportunities and a
disorganized campus environment. As we can observe here, for interacting with each other,
people often use a lot of different social networking platforms:
Fig 1.1: Workflow of a Generic Event managed by Students
On top of the platforms mentioned above, we also use the official VNIT website as well as
some club-managed web pages to share important information regarding any events.
2
Now let's look at the stakeholders that are actively a part of the campus.
Fig 1.2: Stakeholders inside the campus
This heterogeneity results in unorganized conversations, with the users losing track of
their exchange. On top of this, we as a college do not have any control over the user
onboarding, so there is no crude way to verify if the user is indeed who they claim to be.
1.2 Challenges
1.2.1 Pain Points
Lack of Organization:
Interactions between different entities on campus become unorganized i.e. no single
point of contact
Content Discoverability:
Campus related communications get mixed with other targeted recommendations
Absence of seamless integration:
3
A streamlined platform for interactions across the campus would facilitate seamless
and cohesive conversations
1.2.2 Unmet Needs
Lack of a proper Authentication Mechanism:
Need of an appropriate method of identity verification / validation
Textual and Visual Moderation:
Little to no content moderation in platforms used heavily as the default mode of
contact
1.3 Motivation
The motivation behind the development of Campus Connect stemmed from a desire
to address these challenges and improve the overall campus experience for everyone involved.
By providing a modern, user-friendly platform for communication and collaboration, we
aimed to streamline processes, enhance connectivity, and foster a sense of community within
the campus environment, we envisioned a campus where students, clubs, and faculty members
could easily connect and collaborate, leading to increased efficiency and a more vibrant
campus community. The Campus Connect project was designed to be the solution to these
challenges, offering a platform that would revolutionize the way campus communities
interact.
4
1.4 Problem Statement
The current methods of communication and coordination within our college campus
are outdated and inefficient, leading to various challenges and frustrations among students,
clubs, and faculty members. Formal and semi-formal campus interactions take place on
multiple social apps. Due to the absence of a unified platform, inadequate authentication, and
moderation, it results in a loss of emphasis on the content shared and a lack of control on the
content visible.
-managed platform can eliminate these issues to provide a well-
1.5 Objectives
Objective of our project is to develop and build the prototype for a self-managed
software solution for communications inside the college campus with a focus on event
management for club-based activities. This would be the first of many possible use cases for
such a self-managed platform.
5
CHAPTER 2: ASSESSMENT AND SURVEYS
2.1 Clubs
Clubs are like little communities of students who share interests or passions. Being
part of a club is not just about having fun; it's about feeling like you belong and having
opportunities to grow and learn. Clubs play a crucial role in our college life. They provide a
sense of community and belonging, help students develop leadership skills, and provide
opportunities for personal growth. One of the main objectives of a club is to organize events.
These events are a big deal; they bring like-minded people together, encourage collaborative
efforts and often help students learn new things.
Fig 2.1: Flow of Club Operations
But here's the thing: organizing events is not easy. It involves a lot of steps and
paperwork. First, the club has to come up with an idea and get approval for it. Then they have
to create a detailed plan and get it reviewed. After that comes the tricky part: getting funding
approved for the event. And that's not all; once all the planning is done, there's still a lot of
work to do to actually make the event happen.
6
The problem is, all of this is done manually, and it's very hectic and time-consuming.
This time can be used by the club members to solve more creative problems and create even
more engaging experiences for the event attendees.
Fig 2.2: Year-Round Plan Approval & Funds
Our surveys found that clubs go through a detailed process to plan and organize events.
First, club leaders create event proposals. These proposals include details like what the event
is about, how much it will cost, and how it will happen. Then, these proposals are reviewed
and approved by people like university administrators or faculty advisors.
Once the proposals are approved, club leaders work hard to get the money they need
for the event. They do this by making budget proposals, getting sponsorships, or organizing
fundraisers. They make sure everything is funded so the event can happen.
7
Fig 2.3: Planning of the Event
After getting the request for funds approved, club leaders start planning the event.
They take care of everything, from finding a place to have the event, to getting equipment and
inviting guests. They pay attention to every detail to make sure the event is an engaging
experience for everyone involved.
Fig 2.4: Preparing for the Event
8
As the event day gets closer, club members come together and take on different jobs
to make sure everything goes smoothly. They have to work round-the-clock, co-ordinating
and managing everything collectively as a team.
Based on our interactions with members of different clubs, what emerged was a clear
picture of the ideal platform: one that simplifies administrative tasks, enhances
communication, and enables greater transparency and efficiency in club management. Club
members expressed a strong desire for a centralized platform where they can effortlessly
submit event proposals, track approval workflows, and manage finances transparently. They
emphasized the need for real-time communication tools that facilitate seamless collaboration
among members and streamline decision-making processes.
We then categorized the requirements into:
Core App Functionalities - like signup/login and chatrooms, Messaging and
Chatrooms, Club based accounts.
Event management and Club activities - focus on streamlining planning, enhancing
interactions, and offering role-based access control for productivity.
2.2 Functionalities
In designing the backbone of our app, we prioritize functionalities that are
indispensable for seamless club management while ensuring productivity and user
engagement. The app's onboarding process begins with signup and login features, facilitating
easy access for members and ensuring a personalized experience. Once onboarded, members
are greeted with a diverse array of functionalities tailored to meet their needs and preferences.
Central to our app is the integration of message chatrooms, providing a dynamic
platform for real-time communication and collaboration among club members. These
chatrooms serve as vibrant hubs of interaction, where members can exchange ideas,
coordinate events, and stay informed about club activities. Additionally, clubs' profiles offer
9
comprehensive insights into each club's mission, events, and membership, empowering
students to make informed decisions about their involvement.
Our app employs role-based access control, ensuring that each member's experience
is tailored to their specific role within the club. Members serving on club committees have
access to advanced functionalities such as event request templating and administrative tools.
This role-based approach not only enhances security and privacy but also fosters a sense of
ownership and accountability among club members.
By seamlessly integrating these functionalities, we create a robust platform that serves
as the cornerstone of efficient club management and vibrant student engagement. From
streamlined communication to personalized experiences, our app empowers clubs to thrive
and flourish in their mission of creating memorable experiences for their members and the
broader university community.
Fig 2.5: Data Collected on Requested Functionalities from Survey
10
CHAPTER 3: DEVELOPMENT WORKFLOW
3.1 Agile
We decided to use the Agile development methodology for our workflow. Agile is a
flexible and iterative approach to software development that emphasizes collaboration,
adaptability, and delivering value to users in small increments.
Unlike traditional development methods that follow rigid plans and timelines, Agile
allows us to adapt and respond to changes quickly. With Agile, we can adjust our plans and
priorities based on feedback, new requirements, or unexpected challenges without derailing
the entire project. Another factor in our decision to use Agile is the size of our team. We have
a small team, which means we need a development approach that can accommodate our team's
size and dynamics. Agile is well-suited for small teams because it promotes close
collaboration, communication, and shared ownership of the project's goals and outcomes.
What is Agile Manifesto?
The Agile Manifesto is a foundational document that outlines the core values and principles
of Agile software development. It emphasizes a customer-centric, collaborative, and iterative
approach to software development, with a focus on delivering value to customers quickly and
responding to change.
3.2 Kanban
Agile frameworks are structured approaches to implementing Agile principles and
practices in software development. These frameworks provide guidelines, processes, and tools
to help teams organize their work, manage their projects, and deliver value to customers
efficiently. We chose Kanban as our Agile framework, as it is very suitable for team with a
small size like ours, where we would have to assume multiple roles often.
11
Kanban Cards -
essential component of the kanban method, a work management framework that helps
visualize work, limit work in progress (WIP), and maximize efficiency (or flow). Each
kanban card represents a single work item as it moves through various stages of
completion which are represented on either a physical or virtual kanban board.
Columns - Another hallmark of the kanban board are the columns. Each column
Work In Progress (WIP) Limits - WIP limits are the maximum number of cards that
can be in one column at any given time. A column with a WIP limit of three cannot
-
swarm on those cards and move them forward before new cards can move into that
stage of the workflow. These WIP limits are critical for exposing bottlenecks in the
workflow and maximizing flow.
Fig 3.1: Project Kanban Board
12
3.3 SDLC
The software development lifecycle (SDLC) methodology provides a systematic
management framework with specific deliverables at every stage of the software development
process. Our SDLC has the following 4 phases:
Fig 3.2: SDLC for our project
13
CHAPTER 4: TECHNOLOGY STACK MERN
4.1 Analysis
4.1.1 Trade Studies
In selecting the technology stack for our project, we conducted trade studies to
evaluate various options including the LAMP stack, Django, and MEAN stack, among others
and determine the most suitable choice. After careful consideration, we decided to adopt the
MERN stack, which consists of MongoDB, Express.js, React.js, and Node.js. This decision
was based on several factors including the flexibility and scalability offered by MERN, its
robust ecosystem of libraries and frameworks, and its suitability for rapidly developing
modern web applications. MongoDB provided a flexible and scalable database solution, while
Express.js offered a robust framework for building server-side applications. React.js, with its
component-based architecture and virtual DOM, simplified the development of dynamic and
interactive user interfaces. Finally, Node.js facilitated efficient server-side communication
and event-driven architecture.
Overall, the MERN stack emerged as the optimal choice for our project due to its
comprehensive feature set, seamless integration, strong community support, and alignment
with our team's skill set and project requirements.
4.1.2 Team Characteristics
Given the small size of our team, each member had to take on multiple roles to ensure
the smooth progress of our project. This required us to be versatile and adaptable, as we had
to switch between tasks and responsibilities as needed. Despite our limited domain experience,
we leveraged our existing knowledge to troubleshoot issues effectively. Additionally, the fact
that both frontend and backend development were done using the same language (JavaScript)
allowed us to tackle blockers more efficiently. This common language allowed seamless
communication between team members and facilitated collaboration in resolving technical
14
challenges. Additionally, our emphasis on rapid prototyping played a crucial role in the
development process. By creating scaled-down versions of our application early on, we were
able to validate ideas, gather feedback, and iterate quickly. Rapid prototyping helped us refine
our concepts, identify potential pitfalls, and validate the feasibility of our project goals.
Ultimately, it enabled us to build a solid proof of concept that laid the foundation for further
development and refinement.
4.2 MERN Stack
4.2.1 Features and Benefits
Full Stack JavaScript Development: With MERN, we can use JavaScript for both frontend
and backend development, eliminating the need to switch between different languages and
environments. This streamlines the development process and promotes code reuse and
consistency.
Fig 4.1: MERN Stack
Modularity and Reusability: React.js's component-based architecture promotes modularity
and reusability, allowing developers to create reusable UI components that can be easily
shared and reused across different parts of the application.
15
Rapid Development: By leveraging the features and tools provided by the MERN stack, we
were able to build and deploy web applications quickly and efficiently. The stack's simplicity,
flexibility, and extensive ecosystem of libraries and frameworks enable rapid prototyping and
iteration, reducing time-to-market and development costs.
4.3 Front End
4.3.1 React Library for Building Modular Frontend
For the frontend of our project, we utilized React, a JavaScript library primarily used
for building single-page applications (SPAs). React's unique architecture and features make it
an excellent choice for developing dynamic and interactive user interfaces.
React is well-suited for building SPAs, where the entire application is contained within
a single web page. In SPAs, the content is dynamically updated without requiring a full page
reload, resulting in a smoother and more responsive user experience. React achieves this by
using a virtual DOM (Document Object Model) to efficiently update the UI in response to
user interactions or changes in data. Instead of re-rendering the entire page, React only updates
the components that have changed, making SPAs fast and efficient.
4.3.2 Library vs Framework
A library at its core, is a collection of packages. Its purpose is to offer a set of
functionalities ready to use without worrying about the subsequent packages. So, a library is
what you include when you want to add some functionality to your code. It does not force any
coding style on you either.
Framework is a set of libraries. But this time, the framework does not just offer
functionalities, but it also provides an architecture for the development work. In other words
you don't include a framework. You integrate your code into it. He is the wire frame of the
project. That's why a framework forces its coding style on you.
16
4.3.3 React Router
For managing the views and navigation in our project, we used something called React
Router. It's like a map that helps us move between different pages of our website. React Router
made it super easy for us to develop our project and manage what the user sees on their screen.
With React Router, we can create dynamic pages and move between them seamlessly without
having to reload the whole page each time.
One thing we did was authenticate our routes. This means we made sure that only the
people who are logged in can access certain pages. We did this by checking if the user has a
token. If they do, they're allowed in. If not, they receive a 403 forbidden status code in the
response.
React Router provides useful hooks like useParams() and useSearchParams() that
allow us to read parameters and queries from the URL. Parameters are placeholders in the
URL that represent dynamic values, such as user IDs, club IDs, or group IDs. Queries are
additional information passed in the URL, such as search terms or filters.
4.3.4 Redux State Management
In our project, we integrated Redux to manage the state of our frontend application.
Redux is a popular library in the React ecosystem that helps us keep track of application state
in a centralized location. It provides a predictable and organized way to manage state changes,
making our application more maintainable and scalable.
4.3.5 Vite Project Setup and Build Tool
We utilized Vite for scaffolding, which is the process of setting up the initial structure
and configuration of our project. Vite is a build tool that helps developers quickly set up
modern frontend projects with minimal configuration.
17
4.4 Backend
4.4.1 Programming Language - JavaScript
For the backend of our project, we chose JavaScript as our programming language.
JavaScript, commonly known for its use in frontend web development, is also increasingly
being used for backend development. This allows us to use the same language on both the
frontend and backend, creating a more cohesive and streamlined development experience.
One of the key features of JavaScript is its support for asynchronous programming.
This means that JavaScript code can execute multiple tasks simultaneously, without waiting
for one task to finish before starting another. It is based on an event-driven architecture, where
actions or events trigger responses or callbacks. This allows developers to create responsive
and interactive applications that react to user input or system events.
Unlike some other programming languages, JavaScript is single-threaded, meaning it
can only execute one task at a time. However, JavaScript uses non-blocking I/O operations
and asynchronous callbacks to handle concurrent tasks efficiently. This allows JavaScript to
handle multiple tasks concurrently without blocking the main execution thread.
4.4.2 Framework - Express (Node.js)
Node.js is used as a runtime environment in the project. It is a runtime built on the V8
JavaScript engine, which is the same engine that powers Google Chrome. This allows us to
run JavaScript code outside of the web browser, making it possible to use JavaScript for
server-side development.
We used Express.js, which is a web application framework for Node.js. Express
provides a set of features and utilities for building web applications and APIs quickly and
efficiently. Express follows the MVC architecture pattern, which separates concerns in our
application. Models represent the data, views handle the presentation logic, and controllers
18
handle the application logic and interact with the models and views. This separation of
concerns makes our codebase more organized and maintainable.
It also simplifies routing by providing an easy-to-use router. Routes define how an
application responds to client requests. With Express, we can define routes for different HTTP
methods (such as GET, POST, PUT, DELETE) and URL paths, making it easy to handle
different types of requests.
In the model layer of our application, we used Mongoose, which is an Object Data
Modeling (ODM) library for MongoDB in Node.js. Mongoose provides a straightforward and
schema-based solution to model our application data. Which in turn interacts with MongoDB
and helps us to streamline our data management process.
4.5 Persistence
4.5.1 Polyglot Persistence
The term polyglot programming was coined to express the idea that applications
should be written in a mix of languages to take advantage of the fact that different languages
are suitable for tackling different problems. Complex applications combine different types of
problems, so picking the right language for each job may be more productive than trying to
fit all aspects into a single language. Similarly, when working on an e-commerce business
problem, using a data store for the shopping cart which is highly available and can scale is
friends which is a totally different question. We use the term polyglot persistence to define
this hybrid approach to persistence.
4.5.2 MySQL
We chose MySQL to store data about our users in an auxiliary table. MySQL is a type
of database called relational, which means it's good for organizing data into tables with rows
19
and columns. We picked MySQL for user data because it's great at managing structured data
like usernames, passwords, and other user details. Plus, MySQL has been around for a long
time and is known for its reliability and safety features.
4.5.3 MongoDB
For other types of data like messages, groups, roles, and requests, we used MongoDB.
MongoDB is a different type of database called NoSQL, which means it's good for handling
unstructured or semi-structured data. It's great for things like messages or groups because they
might have different kinds of information and can change a lot. MongoDB is flexible and can
adapt to these changes easily.
4.5.4 NodeCache
We also used NodeCache to store temporary data, like one-time passwords (OTP) and
user details that we need to access quickly. NodeCache is like a fast memory storage that's
part of our Node.js server. It's super quick at getting data, which is perfect for things we need
to access often and fast, like checking if a user entered the right OTP.
20
CHAPTER 5: ARCHITECTURE & SYSTEM DESIGN
5.1 System Architecture
5.1.1 MVC Pattern
For the MERN stack, the architectural pattern is MVC - Model, View, Controller.
Model: The model represents the data and business logic of the application. It
encapsulates the data, as well as the rules and operations that govern the manipulation
of that data. Essentially, it's where the "brains" of the application reside.
View: The view is responsible for presenting the data to the user and handling user
interactions. It's the part of the application that users see and interact with. Views are
typically designed to be user-friendly and aesthetically pleasing.
Controller: The controller acts as an intermediary between the model and the view. It
receives input from the user via the view, processes it (often by invoking methods on
the model), and updates the view accordingly. Controllers manage the flow of data
between the model and the view, ensuring that they remain decoupled and independent
of each other.
In essence, MVC promotes a separation of concerns, where each component (Model,
View, Controller) is responsible for a specific aspect of the application's functionality. This
separation makes the codebase easier to maintain, test, and modify, as changes to one
component can be made without affecting the others.
In MERN stack, the Views are managed by the React client application, while the
Models and Controllers are maintained inside the Express server.
21
5.1.2 Modular Monolith
A modular monolith is an architectural pattern that structures the application into
independent modules or components with well-defined boundaries. The modules are split
based on logical boundaries, grouping together related functionalities. This approach
significantly improves the cohesion of the system. The modules are loosely coupled, which
further promotes modularity. And being a monolith as well, the server is deployed as a single
physical deployment unit.
Fig 5.1: Architecture Diagram for Campus Connect app
22
5.3 Components
5.3.1 Client
It is the React application that manages different views for the users. This client will
forward the dynamic code that will run in browsers and display the user interface required to
interact with the system. The client has two React applications:
User Client: For users to explore the functionalities of the Campus Connect platform
Admin Dashboard: For administrators to view and approve requests, view reports, etc.
5.3.2 Server
It is the Express application that contains the following separate modules:
Base Application: For core-app functionalities such as user login/signup, messaging
and chatrooms.
WebSocket Server: For real-time updates to user clients (e.g. when the logged in user
receives a new message from somebody)
Request Engine: This is the module that enables request templating for users. Request
templating is a functionality that enables users to submit administrative requests that
require manual approval using preformatted forms based on a common request
template.
Media Server: It facilitates the exchange of media files (such as user avatar, group
profiles, custom icons) between the user client and backend server.
Creating separate modules for each specific aspect of the server eases the load on the
individual server by distributing the workload over specific routes and also enables us to
manage traffic over each module independently.
23
It also helps isolate errors in the server while debugging, while providing a more fine-
5.3.3 Models
We follow a polyglot persistence throughout the database models. It aims to combine
the best practices for different kinds of data that we will end up storing on the backend server.
The various kinds of schemas that we store and use across the backend server are:
MySQL Relational Schema:
Used for storing USER and ROLE schemas
MongoDB Document Schema:
Used for storing MESSSAGE, GROUP, CLUB, FILE and REQUEST schemas
NodeCache In-mem Datastore:
Used for storage of temporary data such as OTP for user verification,
templates, etc.
24
CHAPTER 6: IMPLEMENTATION
6.1 Signup and Login
The signup and login functionality serves as the initial user onboarding process, introducing
users to the application by enabling them to create accounts and securely access its features,
thus initiating their interaction and engagement with the platform.
6.1.1 Requirements
Separate forms for student and faculty login, to account for the differences in their
institute details formats
The registration to be done only on institute mail id, since college email addresses are
only allotted to valid members of the college.
Persist user details (like name, email, department, etc.) temporarily with OTP
generated that is sent to their email for verification.
Ability to send mail to users containing OTP verification, to verify their address during
the sign-up process.
Managing database connections in a scalable and efficient manner.
The user schema should be designed in a way that allows it to accommodate any
changes in the model without needing any downtime in the server (e.g. migrations).
It's like building a strong foundation for a big building, so it doesn't collapse when
more floors are added.
6.2 Development of Signup / Login Functionality
We started by first exhaustively mapping the user details not only for student users but
for faculty users as well. Then we proceeded to find an intersection of those attributes a set
of common properties that define a user regardless of their type
25
6.2.1 Auxiliary Tables
Auxiliary tables in relational databases serve as supporting structures to store
additional or secondary data that complements the main entities in the database schema. These
tables often contain reference data, configurations, or intermediate data for various processes
within the application. By managing such information into auxiliary tables, database designs
become more modular and easier for maintenance.
We used the following model for storing the user details inside our relational database.
Even in case of adding more details, we do not need to perform migrations on the entire user
table, just the additional tables without the need to handle the user data separately.
Fig 6.1: Data Model for User Schema
6.2.2 Connection Pooling
Connection pooling optimizes database connectivity in applications by maintaining a
pool of reusable database connections. Rather than repeatedly establishing and tearing down
connections for each database operation, we created a connection pool to manage a set of preestablished
connections, reducing overhead and improving performance. This approach
enhances scalability and resource utilization, particularly in high-traffic applications where
managing connections dynamically is crucial.
26
We created a utility module called queryExecutor that abstracts away these pooling
details, only exposing a parameter for providing the SQL query as input. We use this
throughout the server application to fire SQL queries.
6.2.3 OTP Generation and Verification
We created modules to generate OTP, that sets off a chain of operations first the
OTP is generated, user details are stored with the OTP as an object, and its key is a unique
token generated that is passed to the client. A mail is also sent to the email address provided
by the user.
When the user proceeds to verify their OTP, the client uses this token provided initially
as an identifier, which is then sent to the server to match the OTP provided with the one
generated. Upon success, the user provided details are persisted into the MySQL database.
6.2.4 AWS Simple Email Service
AWS SES (Simple Email Service) is a cloud-based email sending service designed to
help developers create applications capable of sending transactional emails effortlessly. With
SES, users can easily integrate email functionality into their applications, websites, or
services, leveraging AWS's cloud infrastructure.
We use SES in a module that abstracts away the implementation details, only exposing
parameters that specify the mail template and the destination mail address. The user receives
a personalized mail that informs them of the OTP for completing the verification.
6.2.5 JWT JSON Web Token
JWT (JSON Web Token) is a compact, URL-safe means of representing claims
securely between two parties. When a user successfully logs in, the server generates a JWT
containing specific user information (such as user ID or role) and signs it using a secret key.
This token is then sent back to the client as part of the login response. Subsequent requests
from the client must include this JWT in the Authorization header. It acts as an authentication
27
strategy. This stateless authentication mechanism enables secure and efficient communication
between the client and server without the need for server-side session storage.
Fig 6.2: JWT Token Exchange
6.2.6 Auth Middleware
Express middlewares are functions that intercept requests before they reach the route
handlers, allowing developers to modularize application logic and apply common
functionalities across multiple routes.
We created a custom middleware for our Express application, that extracts this auth
token, decrypts it using the secret key, and then appends the details as a user object to the
client sent request.
Fig 6.3: Token Extraction in Auth Middleware
28
6.3 API Flow for Signup / Login Functionality
Fig 6.4: User Registration and Login API Flow
29
6.4 Messaging and Chatrooms
Messaging and chatrooms functionality enables users to communicate in real-time by sending
text, multimedia, or other content to one another or within designated chatroom environments.
Users can engage in private conversations or participate in public chatrooms based on shared
interests or topics.
6.4.1 Requirements
Message pagination to have a fixed bound on response size for fetching messages
API
Search-as-you-type in search fields - the results show up as you type. The user
have to finish typing before seeing the results.
User-group membership check for allowing only members to send messages inside
a group
Real-time messages - when something happens in the chatroom (like someone sending
a message), everyone in the chatroom sees it right away, without having to refresh the
page.
Query responsiveness for complex joins related to groups and related message.
6.5 Development of Messaging and Chatrooms Functionality
6.5.1 Designing document model for Messages and Groups
The Group model contains a flag is_chatroom, that indicates whether it is a private
group with 2 members or a chatroom group with multiple members. This helps
streamlining the messaging functionality across both kinds of groups.
Even if we add new set of features to a group, then both kinds of groups will benefit
from it (e.g. real-time updates)
30
Fig 6.5: Document model for Messages and Groups
6.5.2 Pagination of Messages
Pagination of messages within a group chat allows users to navigate through large
volumes of messages efficiently by breaking them into manageable chunks or pages. When
implemented, users can scroll through past messages or jump to specific sections of the chat
history without overwhelming the interface with all messages at once.
Pagination enhances user experience by reducing load times and improving
responsiveness, especially in scenarios where the chat contains numerous messages. It
provides users with a structured and organized way to explore the chat history, resulting in
faster retrieval of older conversations.
We implemented a timestamp-based pagination approach, where a timestamp is
appended to the request header and used as a reference point from where a set of messages
will be retrieved whose size is equal to a pre-defined parameter called pageSize.
6.5.3 Time Middleware
This Express middleware extracts the timestamp from the header of a client request
and appends a time object to it. This middleware will now be used for every paginated API
route to define reference points for a pageSize based retrieval.
31
Fig 6.6: Timestamp Extraction in Time Middleware
6.5.4 Mongo Aggregator
MongoDB Aggregation Framework is a powerful tool for performing data aggregation
operations within MongoDB. It allows users to process and transform documents in
collections using a flexible and expressive pipeline of operations. With the Aggregation
Framework, users can perform complex operations such as filtering, grouping, sorting,
joining, and computing aggregate values.
We exploited the aggregator to perform complex joins efficiently for queries such as
what are the top pageSize groups that the requesting user is a member of, based on the most
recent message sent inside the group
Fig 6.7: MongoDB Aggregation Pipeline
32
6.6 WebSocket Server
A WebSocket is a communication protocol that provides full-duplex communication
channels over a single, long-lived connection. Unlike traditional HTTP, which follows a
request-response model, WebSocket enables bidirectional, low-latency communication
between a client (such as a web browser) and a server.
When a user client establishes a WebSocket connection with the server, it keeps the
connection open, allowing both the client and server to send data to each other at any time
without the need for repeated HTTP requests. This persistent connection enables real-time
updates, as the server can immediately push new data or notifications to connected clients
without waiting for them to request it.
Fig 6.8: Real-time updates over WebSocket Server
We implemented a dedicated WebSocket server for our application, that uses a Node.js library
called socket.io. All updates inside any group that the logged-in user is a member of, will be
received over this websocket connection real-time updates
across our application.
While REST APIs focus on the programmability of the server, WebSocket APIs target the
programmability of the user client.
33
6.7 API Flow for Messaging and Chatrooms Functionality
Fig 6.9: Messaging and Groups API Flow
34
6.8 Clubs & Role-Based Access Control
6.8.1 Clubs inside the campus
With this functionality, we finally started working on how Clubs would be modelled
and represented inside our platform. Every club has a few descriptive attributes (like name,
description, etc.). On top of this each of its members have a user-role mapping.
Fig 6.10: Conceptual Model of a Club
6.8.2 Roles inside a Club
These roles define the different activities that its members are permitted to perform
inside a club. For example, the president of a club may add new members to the club, but a
volunteer of the same club shall not. For this, we created an exhaustive list of permissions
over the different roles inside a club.
The following roles exist in any club:
Professor In-charge
President
Treasurer
Coordinators
Members
Volunteers
35
6.9 Development of Clubs and RBAC Functionality
6.9.1 Schema for Clubs and Roles
For storing information related to Clubs, we used a document model (MongoDB),
while Role related data (along with the permission string corresponding to the role) are stored
inside a relational schema (MySQL)
Fig 6.11: Schema for Clubs and Roles
6.9.2 Mechanism for Role-Based Access Control
We also needed a mechanism for efficiently checking the permissions of any user to
perform some action inside a club. It may be possible for a member to assume multiple roles,
which further increases the complexity of this check.
We came up with an elegant solution derived from how UNIX systems manage user
permissions inside the file system.
36
Fig 6.12: RBAC Mechanism
We represent every permission as a binary bit. This set of permissions is defined inside
the Role schema as a decimal representation of the collective binary bits. We call this a
permission string. permit mask . This mask only has the bit representing
its corresponding permission set to 1. When we perform a bitwise AND between the two, we
get a Boolean value either TRUE or FALSE.
As for the case when a member has multiple roles inside the club, we simply perform
a bitwise OR over all the permission strings for their roles inside that club to obtain an
elevated set of permissions. This solves our problem of efficient permission retrieval and
activity authorization.
6.9.3 Actions API
It would also be beneficial for the client to be able to figure out dynamically what
components to render inside the UI, based on the actions permitted to the user. This helps in
, to manage network traffic
better.
37
So, we came up with a designated -
rendering the club information page for the user. This API returns an explicit list of actions
that a user will be permitted to perform inside the club.
Fig 6.13: Permitted Actions API
38
6.10 Media Server
A simple dedicated media server provides basic upload and download APIs for
managing media files. Users can upload media content to the server via a designated upload
endpoint, where the server stores the files securely.
Additionally, users can retrieve media files by sending requests to the server's
download endpoint, enabling seamless access to stored content for consumption or
distribution across different applications or platforms.
6.10.1 Requirements
Upload API - a secure endpoint for users to upload media files, supporting various file
formats such as images, videos, and audio files.
Download API - a reliable endpoint for users to download media files stored on the
server. It should support efficient retrieval of files based on unique identifiers or
metadata attributes, allowing users to access specific content.
Ability to exchange files and media over REST APIs.
6.11 Development of Media Server
For the development of a dedicated media server, we focused on two main aspects:
1. Persistence of files in the database
2. Exchange of files over API
6.11.1 Designing document model for Files
Storing the files received over the upload APIs inside the MongoDB instance seemed
like an obvious choice as document databases, by their design, are build to store large
volumes of unstructured data.
39
MongoDB allows us to store files inside a schema through a native data format it
supports called BLOBs (Binary Large Objects).
BLOBs are typically represented as a stream of binary data and are used to efficiently
store and retrieve non-textual data within a database. BLOBs are commonly used in scenarios
where traditional text-based data types are insufficient for storing large multimedia files or
other binary data. They allow databases to handle a wide range of data types
Fig 6.14: Document model for Files
6.11.2 Multer A Node.js middleware
Multer is a middleware primarily used for handling file uploads in Node.js
applications. By abstracting away the complexities of file upload handling, Multer simplifies
API development. Its middleware architecture seamlessly integrates with popular web
frameworks like Express, reducing development time and effort. This streamlines the process
of implementing file upload functionality.
When a client sends a request to upload a file to a server using Multer, it typically does
so via an HTTP POST request with the Content-Type header set to multipart/form-data. This
content type allows for the transmission of binary data, such as files, along with textual data
in a single request.
40
We incorporated Multer in the design of our dedicated media server, to handle the
media exchange over a separate module. A dedicated media server can be optimized
specifically for storing, processing, and delivering media files, such as images, videos, and
audio files. By separating media-related operations from other application logic, it allows for
better resource allocation and scalability. This specialization ensures that the media server can
efficiently handle high volumes of media content and user requests without impacting the
performance of the main server handling other tasks.
6.11 API Flow for Media Server
Fig 6.15: Media Server API Flow
41
6.12 Request Templating
With the completion of the development of a dedicated media server, our team had
took upon the incremental features. First one, and the most important of the bunch, was request
templating.
Request templating refers to the creation of various request documents based on
preformatted document templates. Offering request templating functionality to student clubs
within the college provides a practical solution for streamlining administrative processes and
enhancing club activities.
6.12.1 Benefits of Request Templating
By providing preformatted templates for various requests, such as event space
reservations or funding proposals, clubs can save valuable time and effort that would
otherwise be spent drafting documents from scratch. This time efficiency not only benefits
club members but also facilitates smoother interactions with college administrators, as
standardized formats ensure clear and consistent communication. Additionally, access to
templated requests empowers club members to take ownership of their initiatives, encouraging
greater participation and advocacy for club needs within the college community.
Furthermore, request templating fosters a culture of professionalism and
accountability among student clubs. Consistent use of templates ensures that all requests
adhere to a standardized format, reducing the likelihood of errors or misunderstandings in
communication with college authorities.
Moreover, by simplifying the administrative aspects of club management through
request templating, students can redirect their focus towards creativity and problem-solving,
nurturing towards a more innovative and dynamic campus environment.
42
6.12.2 Requirements
A request registry containing a repository of all request templates
update the result of a request into some data
model, but only after the admin approves the request.
Ability to generate PDFs based on the format provided by the request template
Provision to track all requests made by a user
An admin dashboard for administrators to view and approve requests
Request tracking for users to check status of their submitted requests
6.13 Development of Request Templating Functionality
6.13.1 Request Engine
It is imperative that since the request templating functionality is such a complex
component in its own, to maintain a clear separation of concerns, and to ensure loose
coupling, that we develop the request templating system as a separate module.
And since our team jumped aboard this train of thought, we came up with the name
6.13.2 Mechanism for Request Templating
1. We have a request collection which contains all requests from users.
2. When administrator's client fetches this request, and they approve it, we expect the
updates to be reflected in some model of the database. This is achieved using our
request engine.
3. This engine contains a registry containing the TYPE - to identify the request,
TEMPLATE - that contains the body of the request, HANDLER - that stores the
43
function to fulfill the request and PARAMS - to store the actionable data from the
request.
4. When the request is approved, the engine will destructure its data into the parameters.
Then these parameters will be injected into the handler. This handler is invoked to
complete or fulfill the request. The requesting user will also be notified once the
process completes.
Fig 6.16: Request Templating Mechanism
6.13.3 Designing document model for Requests
The data model for Requests is non-relational, and hence, it will be stored in a
MongoDB collection. It also contains a template field which indicated the type of request
this is, and this template will be stored in the request registry. The data for this request is a
JSON object, and MongoDB supports storage of JSON objects in the native data format called
44
Fig 6.17: Document model for Requests
6.13.4 PDF Generator
The data captured for the request template is taken from the form created dynamically
in the user client based on the template structure. For generating a PDF document from the
user provided input .
Inside the document template for a request, we have placeholders that match the param
fields in the
to replace the placeholders with their
corresponding data. This processed document is provided as a Data Stream which can then be
consumed to obtain the actual generated PDF document.
6.13.5 Document Persistor
Leveraging the existing infrastructure for media and file exchange, we store this
doc_id field of
the request model.
45
For persisting this file as a BLOB, we wrote a small utility function, that converted the
as a BLOB to our MongoDB File collection.
Fig 6.18: Document generation using Adobe API
46
CHAPTER 7: CONTAINERIZATION
7.1 Why Containerize the Application?
Containerizing our web application holds significant benefits across various facets of
deployment and scalability. To start, containers offer a streamlined approach by bundling our
application together with its dependencies. This ensures consistency across different
environments, bridging the gap between .
Containerization also solves the "it works on my machine" issue, as containers promote
easier collaboration among developers and minimize deployment errors.
Moreover, the beauty of containers lies in their versatility. Once packaged into these
standardized, lightweight units, our application gains the freedom to roam across a variety
of infrastructures, be it on-premises servers, cloud platforms, or hybrid environments. This
flexibility extends to scaling operations as well. With containers, we can effortlessly spin up
or down instances of our application to meet changing demand, optimizing resource allocation
and reducing operational costs along the way.
Beyond these practical benefits, containerization also brings a sense of security and
stability to our application ecosystem. By isolating each container in its own environment, we
create a protective barrier against potential vulnerabilities and conflicts. Containers sandbox
the runtime, by only exposing ports needed for APIs / data exchange. This not only
safeguards our application against security breaches but also ensures that any hiccups in one
container won't bring down the entire ship.
Plus, with precise control over resource allocation, we can fine-tune the performance
of our application components, delivering consistent user experiences even during peak traffic
hours or resource-intensive tasks.
47
7.2 Docker
Docker is a powerful tool for containerization that simplifies the way we develop,
deploy, and manage applications. At its core, Docker allows developers to package their
applications and all its dependencies into a standardized unit called a container. These
containers can then be easily shared, deployed, and run consistently across different
environments, from development laptops to production servers and cloud platforms.
7.2.1 Dockerfile
We start by specifying the build for the containers using a text file called the
Dockerfile. A Dockerfile is declarative. It describes the desired state of the containerized
environment, specifying the dependencies, configuration, and steps needed to build the
container image. When you build a Docker image using a Dockerfile, you're essentially
declaring how the image should be constructed rather than imperatively specifying each
individual action.
Fig 7.1: Dockerfile for Campus Connect application
48
7.2.2 Docker Volumes
Docker containers are great for shipping and deployment of code on a wide variety of
systems and environments. But if we were to store data like we do in our project, we require
the data to be durable across containers i.e. if new containers are spun up and old ones need
to be brought down, then the data must persist across their various instances. If we store all of
our data in the containers, then stopping the containers will kill their runtime effectively
losing all of our precious data.
Docker tackles this issue using volumes. Docker volumes provide a way to persist data
generated by and used within Docker containers. They offer a method for storing data
separately from the container's filesystem, ensuring that the data persists even if the container
is stopped or removed.
Fig 7.2: Working of Docker Volume
7.2.3 Docker Compose
Docker Compose is a tool provided by Docker that simplifies the process of defining,
managing, and orchestrating multi-container Docker applications. It allowed us to describe
our application's infrastructure, including services, networks, and volumes, using a declarative
YAML file. With Docker Compose, we can define the relationships and configurations
between different containers within your application, making it easier to set up and manage
49
complex environments. It automatically handles tasks such as container creation, network
configuration, and volume mounting, etc. according to the defined configuration.
Fig 7.3: Docker Compose for Campus Connect application
50
Creating a Docker compose enabled our team to significantly reduce the efforts
required to set up and configure the projects on our local environments. The entire Campus
Connect application can be initialized and spun up along with containerized instances of all
databases required and the volumes they will use to persist data beyond the container lifespan.
To manage database initialization for the MySQL database, we added an initialization
script - init.db, that also contains the table schemas, right into the Docker compose file.
51
CHAPTER 8: CONCLUSION & FUTURE SCOPE
8.1 Future Scope
Campus Connect is an initiative by the members of our team to mark the start of a selfmanaged
streamlined platform for communications and process automations across the
campus of VNIT. With the project concluded, we have built the base infrastructure required
for such a platform to be operational.
We also provided an implementation for automating the request approval process for clubs
using request templating functionality. The rest of the functionalities collected from the
surveys can be implemented further, simplifying various workflows throughout the college.
Some suggested improvements/ capabilities that can enhance the experience of this
application:
1. Message moderation using NLP
2. Chatbot integrations for users
3. Data analytics on anonymously collected data such as what topics are students
currently interested in - can create powerful actionable insights for our college such
as modifying the existing academic curriculum to also cater to the students areas of
interest
4. Deployment of containerized server on bare metal servers or provisioned clusters
8.2 Conclusion
In conclusion, our project has been a journey of innovation and collaboration, and rigorous
exercise of observation, analysis, strategization, implementation, resulting in the successful
development of the prototype for Campus Connect. Throughout the project, the
implementation of Agile and Kanban methodologies played a crucial role in guiding our
52
development process and ensuring the successful delivery of our working prototype. Agile
methodology enabled us to adapt quickly to changing requirements and priorities, allowing us
to respond effectively to feedback and iterate on our product. By breaking down our project
into manageable tasks and working in short iterations, we were able to stay flexible while
ensuring timely completion of our deliverables. Similarly, Kanban provided us with a visual
framework for managing our workflow and ensuring steady progress.
In this project, we successfully completed core functionalities and established a basic
infrastructure, demonstrating the feasibility of our concept using a working prototype. We
have implemented features such as user registration, messaging, chatrooms, and club
management, laying the groundwork for future development.
Our thesis project has not only provided us with valuable insights and learning experiences in
software and systems development, but has also laid a strong foundation for us as individuals
about to enter into the software industry.