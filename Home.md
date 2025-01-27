In our project, we address the pain points and unmet needs of students within our college campus environment, while they conduct co-curricular and extra-curricular activities. We identify pains in the processes, such as the lack of organization due to conversations fragmented across multiple existing communication platforms. It results in difficulties for the users to keep track of the conversations between themselves. This also causes problems with the discoverability of relevant content (e.g. notices) which is a great overhead for the dissemination of relevant information. We also analyzed their unmet needs such as the requirement for an authentication mechanism to onboard users and the necessity of moderation (textual and visual) during interactions on the existing platforms. To tackle these issues, we propose the development of a streamlined platform for interactions on campus, maintained by the students of themselves. This platform allows us to address these challenges in our innovative ways and manage user onboarding effectively. Additionally, it enables us to automate various manual workflows throughout the college campus. In response to these pain points and unmet needs, we developed the prototype for such a platform called Campus Connect . It provides a single point of contact to all stakeholders inside the college. We also implemented the automation of a workflow request approval process for clubs, inside this prototype. To navigate through the development process and manage the complexity of project while ensuring the submission of various deliverables in due time, we adopted the Agile methodology using Kanban as the choice of Agile framework.

CONTENT CHAPTER 1: INTRODUCTION
 1.1 Background
 1.2 Challenges 
1.2.1 Pain Points
 1.2.2 Unmet Needs 
1.3 Motivation 
1.4 Problem Statement 
1.5 Objectives

CHAPTER 2: ASSESSMENT AND SURVEYS 
2.1 Clubs 
2.2 Functionalities

CHAPTER 3: DEVELOPMENT WORKFLOW 
3.1 Agile 
3.2 Kanban 
3.3 SDLC

CHAPTER 4: TECHNOLOGY STACK MERN 
4.1 Analysis 
4.1.1 Trade Studies 
4.1.2 Team Characteristics 
4.2 MERN Stack 
4.2.1 Features and Benefits 
4.3 Front End 
4.3.1 React Library for Building Modular Frontend 
4.3.2 Library vs Framework 
4.3.3 React Router 
4.3.4 Redux State Management 
4.3.5 Vite Project Setup and Build Tool 
4.4 Backend 
4.4.1 Programming Language - JavaScript 
4.4.2 Framework - Express (Node.js) 
4.5 Persistence 
4.5.1 Polyglot Persistence 
4.5.2 MySQL 
4.5.3 MongoDB 
4.5.4 NodeCache

CHAPTER 5: ARCHITECTURE & SYSTEM DESIGN 5.1 System Architecture 5.1.1 MVC Pattern 5.1.2 Modular Monolith 5.3 Components 5.3.1 Client 5.3.2 Server 5.3.3 Models

CHAPTER 6: IMPLEMENTATION 6.1 Signup and Login 6.1.1 Requirements 6.2 Development of Signup / Login Functionality 6.2.1 Auxiliary Tables 6.2.2 Connection Pooling 6.2.3 OTP Generation and Verification 6.2.4 AWS Simple Email Service 6.2.5 JWT JSON Web Token 6.3 API Flow for Signup / Login Functionality 6.4 Messaging and Chatrooms 6.4.1 Requirements 6.5 Development of Messaging and Chatrooms Functionality 6.5.1 Designing document model for Messages and Groups 6.5.2 Pagination of 6.5.3 Time Middleware 30 6.5.4 Mongo Aggregator 6.6 WebSocket Server 6.7 API Flow for Messaging and Chatrooms Functionality 6.8 Clubs & Role-Based Access Control 6.8.1 Clubs inside the campu 6.8.2 Roles inside a Club 6.9 Development of Clubs and RBAC Functionality 6.9.1 Schema for Clubs and Roles 6.9.2 Mechanism for Role-Based Access Control 6.9.3 Actions API 6.10 Media Server 6.10.1 Requirements 6.11 Development of Media Server 6.11.1 Designing document model for Files 6.11.2 Multer A Node.js middleware 6.11 API Flow for Media Server 6.12 Request Templating 6.12.1 Benefits of Request Templating 6.12.2 Requirements 6.13 Development of Request Templating Functionality 6.13.1 Request Engine 6.13.3 Designing document model for Requests 6.13.4 PDF Generator 6.13.5 Document Persistor

CHAPTER 7: CONTAINERIZATION 7.1 Why Containerize the Application? 7.2 Docker 7.2.1 Dockerfile 7.2.2 Docker Volumes 7.2.3 Docker Compose

CHAPTER 8: CONCLUSION & FUTURE SCOPE 8.1 Future Scope 8.2 Conclusion
[Campus-Connect Documentation.pdf](https://github.com/user-attachments/files/18556748/Campus-Connect.Documentation.pdf)
