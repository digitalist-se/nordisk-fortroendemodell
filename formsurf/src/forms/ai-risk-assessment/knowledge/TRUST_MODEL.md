---
title: The Trust Model version 2.0
---


Agency for Digital Government

The Trust Model Version 2.0

SIMS - Project Based Product Development

November 15, 2024

Client from DIGG:
Mats Snäll, mats.snall@digg.se

Supervisor from MIUN:
Roger Olsson, roger.olsson@miun.se

Students:
Nikki Wolgers, Master of Computer engineering, niwo2000@student.miun.se
Theo Kemell, Master of Computer engineering, thke1700@student.miun.se
Fredrik Arnberg, Master of Industrial Engineering and Management, frar1701@student.miun.se
Hosam Zayeti, Bachelor of Computer Engineering, hoza2100@student.miun.se
Daniel Kifle Negash, Bachelor of Computer Engineering, dane2200@student.miun.se



Contents

1 Introduction 6
1.1 Background . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
1.2 Competitors . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
1.3 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
1.4 Scope of Work . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
1.5 Goals . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7

2 Theory 8
2.1 Programming Languages . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8

2.1.1 HTML . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
2.1.2 CSS . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
2.1.3 PHP . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
2.1.4 JavaScript . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8

2.2 GitHub . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
2.3 Database . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8

2.3.1 ER-diagram . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
2.3.2 UML . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
2.3.3 XAMPP . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
2.3.4 Contabo . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
2.3.5 SQL . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9

2.4 Other Tools . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
2.5 The EU AI Act . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
2.6 GDPR . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 10

3 Method 11
3.1 Scrum . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 11
3.2 SWOT-analysis . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 11
3.3 MoSCoW . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 11
3.4 Personas . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
3.5 Stakeholder Map . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
3.6 Concept Map . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
3.7 Use Case Diagram . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
3.8 Usability and User Testing . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13

3.8.1 User Experience Questionnaire . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14
3.8.2 Qualitative User Test . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14

3.9 Testing using AI . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14
3.9.1 AI Act Categorisation Test . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 15
3.9.2 Time Efficiency Test . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 15

4 Pre-Study 16
4.1 The Current Solution . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 16
4.2 Requirements Capturing . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 16

4.2.1 MoSCoW . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 16
4.2.2 Meeting with the client . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 16
4.2.3 NABC . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 17
4.2.4 Personas . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 17

4.3 SWOT-Analysis . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 17
4.4 Requirements analysis . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 18

4.4.1 Pugh’s Matrices . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 18
4.4.2 Front-End . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 22
4.4.3 Back-End . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 22

4.5 Chosen Approach . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 22
4.5.1 Pugh Prototype Choice . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 22
4.5.2 Pugh Storage Choice . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 22
4.5.3 Pugh Website Creation Choice . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 23
4.5.4 Front-end Choice . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 23
4.5.5 Back-end Choice . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 23

1



4.6 Verification of AI Systems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 23
4.7 Literature Study . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 24

5 Implementation 25
5.1 Database . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 25

5.1.1 Remote Server . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 25
5.1.2 Structure of the Database . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 25
5.1.3 Functionality of the Database . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 26

5.2 The Website . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 26
5.2.1 Layout of Folders . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 26
5.2.2 Header and Footer . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 27
5.2.3 Page of Index . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 27
5.2.4 Page of Guidelines . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 27
5.2.5 Page of Search . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 27
5.2.6 Page of Form . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 28
5.2.7 Page of Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 28

5.3 Reasoning Behind Questions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 29

6 Result 33
6.1 Testing . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 33

6.1.1 Quantitative Usability Test . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 33
6.1.2 Qualitative User Test . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 35
6.1.3 Evaluation of AI Act Categorisation using LLM’s . . . . . . . . . . . . . . . . . . . 36
6.1.4 Time Efficiency Test . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 37

6.2 Logic of the Form . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 37
6.3 Product Discovery . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 38

6.3.1 Pretotype . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 38
6.3.2 Mockup . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 38
6.3.3 Types of Stamps . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 40

6.4 Final Product . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 41

7 Discussion 46
7.1 The Work Within the Group . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 46
7.2 Analysing the Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 46

7.2.1 Quantitive Usability Tests . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 46
7.2.2 Qualitative User Tests . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 46
7.2.3 Evaluation of AI Act Categorisation using LLM’s . . . . . . . . . . . . . . . . . . . 47
7.2.4 Time Efficiency Test . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 47

7.3 Challenges and Limitations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 48
7.3.1 Personas . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 48
7.3.2 Task Dependency . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 48

7.4 Future Work . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 48
7.4.1 API . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 48
7.4.2 Prompting . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 48
7.4.3 AI model . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 49

8 Conclusion 50

References 51

A The User Experience Questionnaire 53

B Questions from the Trust Model Version 1.0 54

C Questions to the Trust Model Version 2.0 59

D Personas 68

E Prompts AI Categorisation Test 74

2



F Prompts AI Time Efficiency Test 75

3



Abstract

This project focuses on improving DIGG’s Trust Model to better assess and certify AI systems in public
administration, ensuring they meet the high standards of transparency, accountability and compliance
with EU regulations such as the AI Act and GDPR. Through the development of Trust Model 2.0, we
implemented a user-friendly digital framework that evaluates AI systems against key criteria such as
transparency, data protection, and fairness. The new model introduces an dynamic question flow that
adjusts based on each system’s risk level, significantly reducing the time required for assessments while
improving the quality of insights provided. Testing revealed that these updates increased both usability
and classification accuracy, enabling public sector organizations to more efficiently determine an AI
system’s alignment with ethical and regulatory standards. By supporting DIGG’s mission to promote
responsible AI, this improved model fosters greater public trust in AI-driven decision-making processes.

4



Acknowledgements

We want to thank Mats Snäll for his engagement and involvement in this project. We are also grateful
towards the Nordic team, Mats Franzén and IBM who gave us valuable thoughts and feedback.

We would also like to thank our supervisor, Roger Olsson, who has been very supportive and helpful
throughout the project.

A final thanks to everyone that participated in the user testing process.

Contributions

Student Sections Project Responsibilities
Nikki Wolgers 1, 1.1,

2.2, 2.3.2, 2.3.3, 2.4,
3.1, 3.2, 3.8.1,
4.1, 4.4.2,
5.1.2, 5.2.2, 5.2.3, 5.2.1, 5.2.5,
5.3,
4.2.4, 6.1.1, 6.2, 6.3, 6.4,
7.2.1, 7.2.4,
Appendix: A, B, C, Figure: 30

Mockups, the search page, structure of the
form (Theo did most of this), css styling of
the webpage, design of database (UML dia-
gram), logic of the from (choice of questions),
produced and analysed results (user tests, AI
prompts etc.)

Fredrik Arnberg 1.5,
2.5,
3.3, 3.6, 3.7, 3.9
4.2, 4.4.1, 4.2.2, 4.6 4.7,
6.1.2, 6.1.3 6.1.4, 6.3,
7.2.2,
Appendix: B, C, Figure: 29, Ab-
stract

Logic of the from (choice of questions), pro-
duced and analysed results (user tests, AI
prompts etc.), market plan

Hosam Zayeti 2.1.1, 2.1.2, 2.1.3, 2.1.4,
4.5.5,
7.4.2, 7.4.3,
Figure: 32, Figure: 33,

Theo Kemell 1.4,
2.2, 2.3.2, 2.6,
3.4, 3.5,
4.4.1, 4.4.2, 4.5.4,
5.1.3,
5.2.1, 5.2.6, 5.2.7,
4.7, 6.3,
7.2.3, 7.2.4, 7.3, 7.4.1,
8,
Appendix: B, C, E, F, Figure: 28

Mockups, programming structure of the from,
back-end connection with front-end, qr-code,
downloadable pdf, logic of the form (choice
of questions), design of stamps, produced and
analysed results (user tests, AI prompts etc.)

Daniel Kifle Ne-
gash

1, 1.1, 1.2 1.3,
4.3,
5.3, 5.1, 5.1.1,
2, 2.3, 2.3.4,
3, 3.3,
4.4.3,
Figure: 31

Contabo VPS (Virtual Private Server), back-
end connection and configuration. Search and
analysis of Competitors

All 4.2.3 MoSCoW, SWOT, concept map, stakeholder
map.

5



1 Introduction

As the creation of Artificial Intelligence (AI) is exponentially growing it is becoming a greater part of
today’s society. Companies, governments and public administration are all investing in the development
of AI tools. These tools are used for making important decisions both within organisations but also in
decision making concerning civilians. This implies that civilians has to trust the results of these AI’s.

This project supports DIGG’s (Swedish Agency for Digital Government) initiative to establish a
trust model for AI systems used in public administration. The model aims to provide a transparent and
reliable framework for evaluating AI tools, so that both government agencies and citizens can trust the
results these systems produce. Through a dynamic web-based form that assesses AI models based on key
criteria such as transparency, ethics, and reliability, this model enhances accountability in AI supported
decision-making process. By offering clear user-friendly interface, it will help organisations build public
trust in AI-driven services.

1.1 Background

Laws and regulations for AI systems is slower than their current development. Today there is no easy
solution on how to examine these systems. DIGG has a mission from the Swedish Government to provide
a framework that can strengthen the use of AI in a responsible and transparent approach [1]. DIGG’s
current solution is called The Trust Model Version 1.0.

The first version of the Trust Model, while innovative has revealed some limitations that need to
be addressed. The current model lacks certain dynamic elements and doesn’t fully account for AI’s
rapid evolution. It doesn’t yet have the capabilities to evaluate AI systems comprehensively or handle
the complexities or associated with emerging AI technologies. Issues such as bias, transparency and
accountability are only partially addressed, leaving room for significant improvement.

1.2 Competitors

In Europe, countries such as the Netherlands and Germany are actively developing frameworks and algo-
rithms to regulate and improve transparency in AI, particularly within public sectors. The Netherlands
has introduced a framework known as The Algorithms register, which allows public sector organisations
to document the algorithm they use. It’s designed to enhance transparency, accountability, and public
trust in AI systems by making it easy for citizens to review and understand the applications of various
algorithms in government services. The Dutch government sees this as an essential step toward ensuring
algorithms meet ethical and legal standards, aiming for public trust in AI applications within sectors
like healthcare, education, and public administration [2].

Similarly, Germany has implemented a frameworks to regulate AI, focused on transparency, risk
management and ethical considerations. The German AI strategy emphasizes transparency and oversight,
requiring organisations to evaluate algorithmic impacts on privacy and human rights, similar to the EU’s
AI act. Germany works closely with European regulations, ensuring that AI systems especially high-risk
ones are documented and meet robust standards to safeguard public values and rights [3].

1.3 Purpose

The purpose of this project is to evaluate the needs and requirement of the Trust Model for AI applications
in public administration and to develop an innovative, user-friendly system for assessing AI systems’
reliability and trustworthiness. The goal is to create a tool that makes AI models more accessible for
public organisations and citizens, while meeting the evolving regulatory standards for AI in Sweden.

The focus of this project is to explore how AI tools can be assessed for transparency, ethical use, and
reliability through a structured evaluation platform. By creating a simplified, web-based solution, we
aim to support DIGGS’s initiative to ensure safe and responsible AI usage in governmental services.

Additionally, the project aims to raise awareness among public organization about current AI reg-
ulations. We will implement, develop and test features to improve user experience, such as converting
free-text answers in to yes/no and multiple-choice answers. The trust model will issue a stamp of approval
to indicate if an AI system meets the required standards. This stamp will clearly show whether the AI
is compliant or if adjustment are needed to align with EU AI act, particularly focusing on transparency.

The main focus will be on creating an adaptable evaluation of the trust model that reduces time and
complexity for users while upholding the core principles trust and transparency in AI governance.

6



1.4 Scope of Work

Due to the restricted amount of time the team had to create a functioning prototype some parts were
deemed as non essential or simply too complicated work. Thus a few assumptions are being made to
simplify the teams workload to a more manageable level. They are the following:

• The team trusts that all users will write truthfully about their AI, since the team doesn’t have any
sophisticated way to manage falsehoods.

• The team won’t create their own questions but will only follow the regulations and rules within
the EU and the Nordic region.

• Neither will the team assist in giving suggestions in what functions or methods are used for a
”good” AI model. Since the form’s function is only to see if the AI is within certain parameters
and not on how to improve upon them if they are found lacking.

These assumptions were deemed useful to shorten the work and to keep a steady overview of the project,
instead of bogging down on non important details like security or details about what model having what
algorithms for best functionality.

1.5 Goals

The goal of the project is to create an improved webpage that aids the public sector in registering AI
systems, and guiding them on understanding the AI Act. Additionally, the goal is to help the general
public understand the legislations of AI systems and help them find registered AI systems in an open
database.

The measurable goals for this project are:

• Efficiency in filling out the form, where the aim is to reduce the average time spent filling out forms
compared to version 1.0 (From DIGG [1]).

• Correct classification of the Trust Model, where the goal is to achieve correct classification on a
minimum of 80% of the AI models used in the Trust Model.

• Give suggestions on how the company (DIGG) can improve on the product looking forward.

7



2 Theory

This chapter provides the theoretical framework necessary to understand the project.

2.1 Programming Languages

2.1.1 HTML

HTML (Hypertext Markup Language) is the standard language for creating web pages. It provides the
basic structure of a webpage, allowing the embedding of content such as text, images, videos, and links.
HTML elements are the building blocks of all websites.

2.1.2 CSS

CSS (Cascading Style Sheets) is used to control the visual appearance of a webpage, including lay-
out, colours, fonts, and spacing. It allows for separation of content (HTML) from design and enables
responsive design techniques, making websites adaptable to various screen sizes and devices.

2.1.3 PHP

PHP (Hypertext Preprocessor) is a server-side scripting language used to create dynamic web pages. It
enables interactions with databases, form handling, session management, and more. PHP scripts are
executed on the server, and the resulting HTML is sent to the client’s browser.

2.1.4 JavaScript

JavaScript is a versatile, client-side scripting language used to add interactivity to websites. It allows
for dynamic content updates, form validation, animations, and event handling without needing to reload
the webpage.

2.2 GitHub

GitHub is a developer platform that allows the storage of created code and has version management for
each update of that code. It is a common tool used in projects with multiple developers which allows a
smooth development process that is great at handling conflicts. [4]

2.3 Database

Databases are essential for storing and managing data in web applications. In this project, a relational
database ’MySQL’ was used to store user information and other data essential for the functionality of
the website. SQL (Structured Query Language) was employed for querying and managing the data.

2.3.1 ER-diagram

An Entity-Relationship (ER) diagram is a visual representation of the database structure. It illustrates
the relationships between different entities in the system, such as users, products, or orders. Entities
are objects or concepts, represented as rectangles, while relationships are shown as diamonds connecting
entities. Attributes, which describe the properties of entities, are shown as ovals. ER diagrams help to
design a database by clearly defining the entities, their attributes, and how they relate to one another,
ensuring efficient database structure and management.

2.3.2 UML

Unified Modeling Language, UML, is a visual model language developed by Rational Software in 1994.
UML is used for visualizing the design of a system in a universal and easy to understand structure. The
structure is made up of tables with attributes, attributes between different tables can be connected with
lines representing relations. [5]

8



2.3.3 XAMPP

XAMPP is a free installable Apache distribution containing MariaDB, PHP and Perl [6]. This program
provides a simple way to set up a local server environment and is used for local web development and
testing. With XAMPP, developers can run and test PHP-based applications without needing to configure
a remote server.

The package also includes phpMyAdmin which is a user-friendly web interface for managing MariaDB
(MySQL) databases. This tool makes it easier to create, modify, and manage databases locally. The
developer has to navigate to localhost/phpmyadmin/ where all local databases can be managed.

2.3.4 Contabo

A Virtual Private Server (VPS) is An online server from Contabo that provides a virtualized, dedicated
platform for hosting websites, applications, and databases. It operates in an isolated environment,
offering users more control than shared hosting, with features like root access, custom configurations,
and dedicated resources for reliable performance. Users can connect the VPS vis SSH for Linux, or
Remote Desktop for Windows. It’s ideal for centralizing project files, securely managing data, and
configuring backups as needed, making it a flexible and secure hosting option.

2.3.5 SQL

SQL is standard programming language used to manage and manipulate databases. SQL allow developers
to query, insert, update, and delete data in relational databases. it is widely used with databases like
MySQL, PostgreSQL, and MariaDB to handle large datasets efficiently. SQL includes commands such
as SELECT, INSERT, UPDATE, and DELETE to interact with the data [7].

2.4 Other Tools

Following is a list of tools and applications that has been utilized during the project.

• Figma is a interface design website where interactive mockups can be created [8].

• Miro is an online whiteboard where a whole team can work together simultaneously. [9]

• The platform named Notion is a tool used to structure the team and the project. It has various
features such as time plan, check-lists, function to split the work between members etc. [10]

• Discord is a communication application. A Discord server can be used to organise messages,
resources, updates and information shared between group members. [11]

• A Google Drive map can be used to collect all different online documents, power points, sheets etc.
in one place. It its easily accessible by all group members.

• This project involves a design of a website. In order to be inclusive and visualize information
clearly, the colour combinations had to be chosen carefully. A website called Color Contrast
Tool is used to determine how great the contrast is between two colours. [12]

2.5 The EU AI Act

The European Union’s Artificial Intelligence Act (AI Act) is a regulatory framework that is aimed at
governing the development, deployment and use of AI within the EU. Its main goal is to ensure that AI
technologies are safe, transparent and aligned with both human and democratic values. [13]

Background to the AI Act
In 2021 the EU Commission proposed the AI Act as part of a wider strategy, with the idea to position
Europe as the global leader in trustworthy AI. The AI Act still to this day undergoes regulatory efforts
such as the General Data Protection Regulation (GDPR), which aims to build a safe and fair digital
environment. [13] The AI Act is very ambitious, since it tries to balance innovation and economic growth
with essential protections around human rights, safety and ethics.

The AI Act uses a risk-based classification system and a set of principles that aim to protect against
the misuse of AI while also promoting its benefits. One key component of this framework is to use a
risk-based classification. The AI Act classifies AI systems into three risk levels: unacceptable, high and

9



low. This structure of risk levels allows for separated regulations depending on the potential impact and
harm associated with each system: [14]

• Unacceptable Risk: Systems that are forbidden, such as those violating fundamental rights (e.g.,
social scoring by governments).

• High Risk: Systems that are subject to strict regulatory requirements, including those in critical
sectors like healthcare, law enforcement, and transportation.

• Low Risk: Systems with fewer requirements but which must still meet basic transparency obliga-
tions.

Another core component of the AI Act is to make AI systems more transparent, especially in high-
risk systems. It requires documentation on how AI systems make decisions, allowing the stakeholders to
understand and, if necessary, challenge outcomes. [14]

Human oversight is also a key component, especially for high-risk AI systems. It requires mechanisms
for human oversight, to prevent autonomous decisions that could harm either individuals or society. This
idea is something that aligns with the idea that humans should be in control of critical decisions. [14]

Additionally, organisations deploying AI must implement accountability measures to address potential
harms. It is also necessary to use high-quality data, especially for high-risk systems. This is key for
reducing bias, improve accuracy and minimize the risk of harmful outcomes. [14]

2.6 GDPR

The General Data Protection Regulation was implemented 25 may 2018 and governs the transfer and
usage of personal information and privacy. The law affects all organisations that process data from EU
citizens. Regardless if the organisation itself is located in the EU. [15]

The law sets a few principles that have to be followed, these include but are not limited to:

• Organisations must obtain clear consent to be allowed to gather personal and sensitive data.

• Organisations must inform users how their data is collected, stored and used.

• Strong measures to protect data should be implemented by an organisation that hold sensitive
information.

This law is important due to its strict regard for privacy and general data usage for private informa-
tion. Many countries outside of the EU have similar regulations to GDPR, like the United Kingdom and
Canada, thus affecting their economic area which in turn will spread the restrictions almost world wide.
Therefore it should be considered in most cases when it comes to cybersecurity and privacy.

10



3 Method

This chapter describes the methods used throughout the project to ensure a structured project, through
analysis and effective decision-making.

3.1 Scrum

Scrum is an agile method for structuring the progress of a project [16]. This will be a support for the
team to work effectively together. The Scrum method introduces sprints, which will be the length of a
week. At the beginning of each sprint the group will have a longer meeting to decide what tasks have to
be done during this sprint and who will perform the tasks. Every workday there will be short meetings
where each group member says what they have done, will do and what they struggle with. This way,
everyone in the team gets an update on how the project is going.

The main three pillars of scrum is to be transparent within the team, be able to inspect all steps
in the process to identify problems in an early state and finally if there are any unexpected changes
affecting the project, the team must be able to adapt. Transparency enables inspection and inspection
enables adaptation. The most important about a Scrum Team is their ability to adapt when they learn
something new.

3.2 SWOT-analysis

SWOT is a procedure to analyse and foresee potential struggles and opportunities before a project.
SWOT stands for Strengths, Weaknesses, Opportunities and Threats, see Figure 1. The main reason for
choosing this method is that we can early on identify difficulties.

Figure 1: Template for SWOT-analysis [17]

Strengths are internal factors that provide an advantage to the project. Weaknesses are internal
factors that can hinder progress or make the project vulnerable. Opportunities are external factors
that the project can leverage to its advantage. Threats are external factors that pose risk to the project.

3.3 MoSCoW

MoSCoW is a prioritization framework that help categorise project requirements into four distinct cat-
egories: Must have, Should have, Could have and Won’t have. This approach ensures that the project
team focuses on delivering the most critical elements of the project while also providing a clear under-
standing of which features or tasks can be de-prioritized if necessary.

The following table summarizes the prioritization of requirements according to the MoSCoW method.
The categories are: Must have, Should have, Could have, and Won’t have.

11



Category Description

Must have These are the critical requirements that the project cannot succeed with-
out. They are non-negotiable and must be delivered.

Should have These are important but not essential requirements. If time permits, they
will be included.

Could have These are desirable but lower-priority features that would be nice to have
if time allows.

Won’t have These are out-of-scope or low-priority items that will not be included in
this project.

By using MoSCoW, we will be able to prioritize development efforts effectively, ensuring that critical
requirements are met while managing time and resources more efficiently. This method can also provide
clarity and alignment between stakeholders regarding which features were essential and which should be
excluded.

3.4 Personas

Personas are fictional characters created by the group to handle a great variation of potential customers.
Each persona has basic personal information (name, age, etc) but they also include some key charac-
teristics that changes their approach and the required solution to be handled. These are: challenges,
objectives, and behaviour.

• Challenges - Tasks that the customer is unable to do or self inserted restrictions.

• Objectives - what the customer is set out to do

• Behaviour - how the customer behaves with the product, how much knowledge they have of it.

Each of the previous categories sets up certain rules that the team later have to follow and see if the
product is satisfying and usable by the multiple varying personas created.

This method is key when evaluating a products flexibility and adaptability to handle a wide range of
different type of users and their differing requirements.

3.5 Stakeholder Map

A stakeholder map is a visual representation of what parties have a ”stake” or interest in the success or
usage of the product. The party that is integral and seen as the target user is centred in the middle of
the map, with parties with a lesser stake expanding from the middle. With the outer rim representing
the users that have minimal interest in but still might be affected by the product.

This method is used to see what parties are most likely going to be using the tool. Additionally
what key players one should take into consideration when creating the product so to be easiest to use
for the those with highest stake in the product. The map also indicates what parts of the product one
should focus their time and efforts on to appease any parties that have high interests in the success of
the product.

3.6 Concept Map

A Concept Map is a visual tool used to organise and represent knowledge. It helps outline the rela-
tionships between key concepts in a project to provide a clear overview of how different elements are
connected. This method is useful for understanding complex systems by breaking them down into smaller
components instead.

The main elements of a Concept Map are:

• Concepts: These are the main ideas or components that are relevant to the project. Each concept
is typically represented by either a labelled note or a box.

• Links: Concepts are connected by lines or arrows that represent the relationships between them.
These links help show how one concept influences or is related to another.

12



• Labels on Links: In some instances the connections between concepts may also include descriptive
labels, which further clarifies the relationship.

Using a Concept Map provides a structured way to visualize how different parts of the project relate
to each other. It gives a better understanding of the system’s structure by showing how individual
components interact, overlap, or depend on one another. This method also helps in identifying gaps,
redundancies, or critical dependencies, which can then be addressed during the phases further on in
the project process. Concept Maps also promote collaborative thinking by allowing team members and
stakeholders to engage with the project structure in a more accessible and interactive way.

3.7 Use Case Diagram

A Use Case Diagram is a visual representation that shows the interactions between users (or actors) and
the system being developed. This methods helps identify and clarify the system’s functional requirements
by illustrating how users interact with the various features of the system.

The Use Case Diagram consists of three key components. Actors represent the users or other
systems that interact with the system being developed. Actors can be human users or external systems
that exchange data with the project. Use Cases are specific interactions or tasks that actors can
perform within the system. Each use case defines a piece or functionality that delivers value to an actor.
Relationships are what the Use Case Diagrams shows between the actor and use cases, as well as
between different use cases themselves. These relationships can be associations, extensions or inclusions
which represents interaction, optional or additional behaviours and shared functionality.

By utilizing Use Case Diagrams, we will be able to model the systems functionality in a structured and
clear way. This method helps clarify the roles of different actors and ensures that all required interactions
are captured and understood early in the project process. It will also help facilitate discussions with
stakeholders and between project team members, ensuring that the system will meet the stakeholders
needs by focusing on how users would practically interact with it.

3.8 Usability and User Testing

Usability and user testing are important components of design and development, especially in systems
where user experience is an important factor in achieving project goals. These testing methods help
identify areas where a system can be improved, making sure that it not only functions correctly but also
aligns with user expectations and needs.

Usability testing is used to evaluate the effectiveness, efficiency and user satisfaction of the Trust
Model’s dynamic form and web interface. The testing includes a combination of quantitative and quali-
tative approaches to provide an assessment of user interaction with the system.

Two types of usability tests are implemented, a quantitative usability test and a qualitative user
test. The quantitative test involves participants using the website for a set duration (5-10 minutes) and
subsequently rating various aspects of usability, such as practicability, comprehensibility, and aesthetic.
Ratings are then collected on a seven point Likert scale, covering a total of 26 aspects to provide insights
into the user preferences and pain points in the product. See Section 3.8.1. The qualitative user test
assigns users specific tasks, such as filling out a form and locating information within the guidelines
page. During this process observations are made to understand the approach of the user to each task
to identify points of confusion and gather constructive feedback for improvement. Feedback highlights
areas where users needs clarification or encountered obstacles.

Usability Testing
Usability testing focuses on evaluating how effectively, efficiently, and satisfactorily users can interact
with a system. Its goal is to identify usability issues that might prevent users from achieving their goals
and to measure how the system performs in terms of user satisfaction.

User Testing
While usability testing focuses on ease of use and effectiveness, user testing focuses on evaluating the
overall experience users have with the system. This includes gathering feedback on user needs, satisfac-
tion, as well as aligning the system with user expectations. User testing provides a greater understanding
of how users perceive the system and where it fits in their workflow.

13



3.8.1 User Experience Questionnaire

The user experience questionnaire is a quantitative usability test provides a wide range of usability
aspects [18]. Those are:

• Attractiveness - Overall impression of the product. Do users like or dislike it?

• Perspicuity - Is it easy to get familiar with the product and to learn how to use it?

• Efficiency - Can users solve their tasks without unnecessary effort? Does it react fast?

• Dependability - Does the user feel in control of the interaction? Is it secure and predictable?

• Stimulation - Is it exciting and motivating to use the product? Is it fun to use?

• Novelty - Is the design of the product creative? Does it catch the interest of users?

The founders of the questionnaire also created an Excel-Sheet used for analysing the result. There are
26 questions in the questionnaire, each mapped to one of six key usability aspects. Each aspect receives
an overall grade based on the individual scores of the associated questions.

The Excel-Sheet calculates results such as the mean value, standard deviation and variance. The tool
uses a scale between -3 and +3 in order to grade the results. Results with values between -0.8 and +0.8
indicate a neutral evaluation on the corresponding scale, values greater than +0.8 indicate a positive
evaluation, and values less than -0.8 indicate a negative evaluation.

Although they present the scale between -3 and +3, the authors express concerns regarding the usage
of this scale. In practical applications, only values within a limited range are typically observed. This is
because calculating averages across individuals with diverse opinions and response tendencies (such as
avoiding extreme answer categories) makes it highly unlikely to encounter values above +2 or below -2.
Therefore, the authors recommend using a scale between -2 and +2.

3.8.2 Qualitative User Test

In the qualitative user test we had two iterations that were tested. The tasks in each test remained
the same but the trust model was adjusted after the feedback from the first test, resulting in that the
model for the second test to have slight adjustments and improvements. The tasks in each test were the
following:

• Task 1: Find an AI - Can you see when Transportstyrelsens ”Flight AI” was registered, and what
is its URL?

• Task 2: Search Bar - Can you find all four organisations that have ”tr” in its name?

• Task 3: Guidelines - On the website, can you find more information about low-risk AI models?

• Task 4: Filling the Form - Complete the form for a hypothetical (or real if possible) AI, no answer
is wrong!

To see all the questions to the Trust Model Version 2.0, check Appendix C
During the tasks we, as a group, took notes when observing the user and gained feedback after the
completed tasks from the user as well.

3.9 Testing using AI

This section provides information of the two tests done using AI models like ChatGPT, Claude and
Copilot to provide measurable results.

14



3.9.1 AI Act Categorisation Test

This test involves using Large Language Models (LLMs) to evaluate and categorise AI systems in risk
levels that are defined by the AI Act. Through prompting (see E LLMs are directed to generate hypothet-
ical AI systems and assign them risk categories high, low or unacceptable. This categorisation enables a
comparative analysis of AI classification from LLM outputs with the Trust Model 2.0, to cross-validate
the results again each other.

In this test, LLMs like ChatGPT, Claude, and Copilot offer varied perspectives in automating the
classification of AI systems by simulating risk assessments. The risk levels are labeled as ”H” for High-
Risk, ”L” for Low-Risk, ”U” for Unacceptable-Risk, and ”N” for Non-Option. The ”Non-Option” label
is used in cases where the LLM determines the risk level of an AI system on its own, without being
directed to assign it a specific category according to the AI Act.

3.9.2 Time Efficiency Test

In this test the chosen LLM is supplied with PDFs containing the question formats and response types
from both the original model (From DIGG) and the updated version (Trust Model 2.0). After processing
the inputs the LLM generated theoretical results based on the provided prompts. (See Appendix F

15



4 Pre-Study

This chapter reviews the research and preparatory work done prior to the implementation of the system.

4.1 The Current Solution

Digg has a mission from the Government of Sweden to promote the public administration’s ability to
use AI with the aim of strengthening Sweden’s welfare and competitiveness [19]. The current solution
created by Digg involves a simple form where public administrations can fill in information about their
AI, see the Trust Model [20]. Thereafter a PDF is created including all information given by the user
and the PDF can be downloaded. Finally the user is given a ”quality stamp” which shows they have
completed the Trust model. One of the main problems with this solution is that there is no restrictions
or criteria the user has to fulfil in order to get the quality stamp. In other words, you could technically
not fill in the form, download an empty file and still get the quality stamp. The result is that the current
stamp has no value. The solution is also missing a record of those who got the stamp.

4.2 Requirements Capturing

For the requirements capturing, we have held several meetings and exchanged emails with the company
to understand their expectations. We asked key questions and had discussions about the functionality
they were looking for, as well as what the main priorities of the project should be.

4.2.1 MoSCoW

After the first few meetings we concluded on applying the MoSCow method to capture and prioritize
the requirements of the project, see Table 1.

Must have
• Include an open register
• Incorporate the AI Act into the model
• A dynamic form
• Human centered design
• Make the form shorter
• A certificate for the process

Should have
• Update AI guidelines on their web page
• Adaptable model for machines
• Categorised answers
• A stamp for the user

Could have
• Point system for the questions for risk as-
sessment

• All answers saved (in database?)
• Colour changing categories
• API for IBM
• Responsive to mobile devices

Won’t have
• Suggestions for improvements of the AI
• Personalized answers
• Data protection (Encryption)
• AI copilot or similar

Table 1: MoSCoW Prioritization

4.2.2 Meeting with the client

To start of the project there was a initial meeting with the client, DIGG. At the meeting there was a
briefing of the task at hand. From the meeting it could be concluded that the project included the public
administrations and the general public as the target audience for the project.

During the first meeting the secrecy agreement was also signed, making both the client and the
project team to not share information with anybody else but the client, project team, and teachers of
MIUN that were included in the course.

16



4.2.3 NABC

AI is one of the most trending technologies, but most people don’t trust it. An example of this is from a
case in Göteborg, where the public administration used AI to assign schools to children based on location,
ignoring road availability, which led to traffic issues and upset parents. The administration refused to
acknowledge the problem and refused to show their work, causing distrust between them and the public.

NEED
This project addresses a significant need for transparency in AI systems used by public administrations,
as demonstrated by the example from Göteborg. This situation reveals a critical gap, because public
trust in AI is ruined when the decision-making processes are not transparent, and it leads to govern-
ment accountability becoming increasingly questionable. The need then is to establish transparency for
the public to understand AI operations and some sort of mechanism for governments to transparently
document and share their AI usage in a way that is clear.

APPROACH
To address this issue, this project develops a web-based form designed specifically for public administra-
tions to share details about their AI system. This form serves as an interface for gathering important
information about the AI systems, ensuring compliance with guidelines such as the AI Act is docu-
mented and accessible. The project puts priority on a transparency focused database that both stores
these records, and also makes them publicly accessible. It also provides a certification for the registered
AI, similar to the ”Svanen” eco-label, that acts as a indicator of quality, safety and ethical standards.

BENEFIT
The proposed solution offers multiple benefits, particularly in growing public trust by creating a trans-
parent environment around AI usage. The solution aims to restore confidence in AI systems by ensuring
that citizens have access to relevant information, and making decision-making processes visible. This
approach also improves regulatory compliance and sets a standard for AI transparency within public
administrations. Through these benefits, the project aims to create a more trustworthy and structured
interaction between AI systems and the public.

COMPETITION
In terms of competition, there little to none that focuses on AI transparency within the public sector.
This project fills a essential gap by providing an open registry for AI systems in the public sector.

4.2.4 Personas

Three main types of users were identified. Firstly, someone who wants to complete the form. The main
needs of this person is efficiency (e.g., filling in the form fast) and direct feedback (e.g., explanations to
why their AI-system did not get approved).

Second type of user is someone who wants to read more about the already registered AI-systems.
Their prime requirements is a search function where they can view AI-systems of different public admin-
istrations. Another principle is to promote transparency, this leads to the purpose of a downloadable pdf
containing all answers from the form. There is also a need for displaying the risk level of the AI-system.

Finally, the third type of user is someone who wants to read more about the AI act and the different
risk levels. This person might be a developer of AI-systems and needs to know what guidelines must be
considered.

In this project six different personas were created to make a fictive image of the target audience that
the project is aimed towards. See all information of the personas in Appendix D.

4.3 SWOT-Analysis

The following table summarizes the analysis of Strengths, Weaknesses, Opportunities, and Threats ac-
cording to the SWOT framework.

17



Category Description

Strengths Our strengths include curiosity design knowledge, data expertise, and
flexibility with agile thinking. These qualities help us innovate and adapt
to changing environments efficiently.

Weaknesses Our weaknesses are distance between team members, lack of legal train-
ing, inexperience, and a limited budget. These factors present challenges
by limiting our resources, expertise and the efficiency of our processes, all
of which need improvement to ensure project success.

Opportunities The rise of AI, new solutions, collaboration opportunities with IBM, and
an engaged customer base provide excellent prospects for expanding and
refining our project.

Threats Competitors, changes in regulations, or unforeseen challenges in the envi-
ronment are potential threats that could negatively impact the project’s
success. Additionally limited time for development, lack of data from pre-
vious models, and the rapidly evolving nature of AI are significant threats
we must address to remain competitive and prevent falling behind.

4.4 Requirements analysis

This chapter presents a comparison of solutions to address the various project requirements.

4.4.1 Pugh’s Matrices

The Pugh Matrix in this analysis uses a weighting system to compare different design options against
key criteria. Weights are assigned to each criterion based on their importance to the project objectives
and the weight typically ranges from -3 to +3 where -3 indicates a bad score, 0 a neutral score and
+3 is a good score. This approach allows the criterion’s impact to be measured, which leads to more
data-driven decisions.

Weight Distribution Rationale
In the designing of weight distribution, the most important criteria, such as transparency and user-
friendliness were assigned higher weights. These priorizations ensured that the chosen solution matched
with the project goals. Lower weight were given to less important aspects such as adaptability and
future scalability to focus more on immediate project needs.

18



Table 2: Pugh matrix showing the comparisons of the different solutions regarding the different proto-
types of the new version of the AI Trust Model

Following are the explanations of the chosen values for each criteria for Table 2.

1. Time consuming to use

This criterion refers to how time consuming it is to complete the AI Trust Model process as a
user. With the AI model getting a score of -1 means it is not time consuming to use compared to
the other models. Since the weight is negative it will be awarded in a positive value for the total.
The dynamic form has a advantage over the static form being adaptable depending on the user’s
answers, which in return should result in less questions answered.

2. Difficult to create

This criterion is about the difficulty to create the model for us in the project team. If the model is
too difficult to create we will probably have challenges in completing the project within the given
time-frame. Here the static form scored a -1 meaning it is easy to create compared to the other
solutions.

3. Requires data

This criterion indicates if the model has a need for pre-existing data to be able to function correctly.
This is usually seen as training data for AI models to train on.

4. Adaptability (changes depending on answer)

This criterion shows if the model can change and adapt their answers depending on the users input.
This is useful when there is a need to minimize the amount of queries answered, since only the
relevant questions brought forth.

5. Reliable answers

This criterion assesses if the system will give the same answer after repeating the same inputs
multiple times. It indicates if the system has an innate randomness within its process that can

19



change how often a model answers the same thing twice. Randomness is useful when conversing
with a user but less good when specified data is needed.

6. Scalability

This criterion refers to the system’s capacity to expand be developed upon. Both the solutions ”AI
model” and ”Dynamic form” score a +1 here, indicating they both can be scaled up in the future.

Table 3: Pugh matrix showing the comparisons of the different solutions regarding the storage of AI’s
that can be used in the new AI Trust Model

Following are the explanations of the chosen values for each criteria for Table 3.

1. Transparency

The evaluation shows that registering ”only acceptable AIs” or ”all AIs” provides higher trans-
parency, as users and stakeholders would have more visibility into which systems meet certain
ethical or performance standards. Not registering any AIs results in a negative score due to the
lack of oversight and, of course, transparency.

2. Storage Needed

This criterion refers to the data storage required to maintain records of registered AIs. Our eval-
uation indicates that registering ”only acceptable AIs” minimizes storage needs, while registering
all AIs increases the demand for storage space. Not registering eliminates this requirement, but
that comes at the cost of losing valuable information.

3. Can Be Used for Future Improvements

This criterion assesses the system’s ability to use past data for improvements. Both the ”register
with only acceptable AIs” and ”register with all AIs” options score positively, as keeping track of
AIs allows for future insights, adjustments, and iterations. Not registering AIs prevents learning
from previous systems, which hinders long-term improvement.

20



4. Bloat Attack

A bloat attack refers to the overloading of a system with unnecessary or excessive data, which can
compromise performance. Registering all AIs scores the highest in terms of risk here, while limiting
registration to only ”acceptable AIs” reduces the risk of such attacks. Not registering avoids this
risk entirely but sacrifices accountability.

5. Scalability

Scalability refers to the system’s capacity to grow and handle increased loads, such as more AI
systems being registered. Both ”register with only acceptable AIs” and ”register with all AIs”
score good here, as a registration system can usually be scaled. Not registering AIs provides no
benefit in terms of scalability, as there is no system to scale. See Table 4.

Table 4: Pugh matrix showing a few web page building methods that the group suggested for the
prototype

The following are explanations of the different values in table 4

1. Time to learn This section refers to how long it would take for the members to learn the chosen
method.

2. Server heavy This criterion assesses if the chosen method could be heavy for the server to handle.

3. Restrictions during usage This criterion assesses if the chosen method would have restrictions
or limitations, like only including a set amount of functions to use when building a web page.

4. Difficult to use This criterion assesses if the method will be challenging to use when building the
web page, if the tool is complicated and difficult to understand or handle.

5. Needs internet access to work This criterion assesses if the method has constant or regular
requirements to have internet access. This is important since members aren’t always connected
and this could hamper programming speed if there is a bad connection.

21



4.4.2 Front-End

The Front-end is typically used when talking about the look, design and feel of the the service. This
includes any sort of UI Programming and the Functions that are handled when interacting with the UI.
The storage and retrieval of information on the other hand is ”Back-end”. The front end options that
have been discussed were the following:

• Server side - A method where most functions and calculations are handled by the server, This
makes it easier for user with very simple computers, but will have increased usage of server power.

• Static HTML - the opposite of server side, most functions will be handled by the the users computer
instead of the server.

• CMS - ”Content Management System” is a non-programming method of creating a website that
makes the process ”drag and drop” focused, e.g. Figma. This process is slightly limiting and
usually requires internet, but is very easy to use.

4.4.3 Back-End

To further expand on the development of the system, the back-end of the system is responsible for
handling data storage, processing and communication between the front-end and database. We explored
several options for both the server-side programming language and the database management system.
The back-end options that have been discussed are the following:

• Python (Django) - provides a high-level framework with built in features like security and scalability.

• PHP - is used for server-side logic as it provides a robust and secure environment for handling
requests and communicating with the database. PHP’s flexibility allows us to efficiently process
user inputs and manage server-side like data retrieval, form validation and secure transactions.

• MySQL - is used for storing and manage the data, due its reliability and compatibility with PHP.
MySQL allows us to maintain structured data, ensuring that all information is easily accessible
and properly organised.

4.5 Chosen Approach

4.5.1 Pugh Prototype Choice

The chosen approach that the group decided to go with was a dynamic form that users would have to
fill. Due to its dynamic nature, it should be less time consuming to use comparatively to a static form.
It should also require less time and effort to create than an AI model. The greatest reason as to why AI
models wasn’t used was because the group has little to no data available that the AI could train on. The
dynamic nature of the prototype chosen will hopefully improve the user experience with shorter answers
needed and an easier time for the user to understand the questions and why the questions are relevant
for the current model that is being tested.

4.5.2 Pugh Storage Choice

After evaluating different options for how we should manage the storage and registration of AI systems,
we decided to use the ”register only acceptable AIs” method. This decision was made through our
analysis using the Pugh Matrix (Table 3), where we compared different approaches based on certain
key factors such as transparency, storage requirements, potential for future improvements, risks of bloat
attacks, and scalability.

Registering only acceptable AIs offers a solution that ensures transparency without managing ex-
cessive data, which would occur if we registered all AIs. This choice also helps optimize storage, as it
only focuses on AIs that meet the ethical and performance standards. By doing so, we avoid unneces-
sary storage costs and system inefficiencies while still gathering enough useful data to allow for future
improvements.

The decision also reduces the risk of a bloat attack which overloads the system with unnecessary or
even harmful data, which would be more likely if we registered all AIs. At the same time, the system also
remains scalable, capable of growing and adapting as needed, without compromising its performance or
security.

22



4.5.3 Pugh Website Creation Choice

After evaluating the choices available on the pugh matrix (see table 4) the team quickly detected that a
large part of the group already has some efficiency when using static HTML, any new type of methods
would then take time to implement and become comfortable for the team to use. The choice made helps
with being able to work separately, since a GitHub repository was already made, a base HTML file
can easily be transferred between members without the need for any constant connection or database
service. With the current solution the team can hopefully work efficiently without the need for constant
communication or having to check for server availability.

This decision will also give freedom to users that are adept with web programming and doesn’t get
limited with restrictive templates. A common issue in CMS that the team doesn’t want to deal with.

4.5.4 Front-end Choice

As the prototype chosen is mainly an advanced web application form that dynamically changes its
content, HTML was then the natural programming choice as the main tool to create simplistic web
content that can change in a dynamic manner, see Table 4. CSS would then be used for the look of the
prototype so that the prototype has a similar design as to the Webb page it is built into. JavaScript
will be used to handle the dynamic part, where the form will change the coming questions depending on
what has already been answered.

4.5.5 Back-end Choice

The choice for the back-end of this project is based on several key considerations, including how the
system will handle data, integration with the front-end, and ensuring reliability and security.

Data Handling and Storage: The back-end will need to efficiently handle structured data from
form submissions that assess AI trustworthiness. A SQL-based database will be chosen because it is ideal
for managing structured data and will allow for robust querying and data retrieval. This choice ensures
that all form data is stored securely and can be easily accessed when needed. Additionally, SQL offers
strong data integrity, which is crucial for ensuring that the data submitted by organisations remains
accurate and reliable.

Ease of Integration: The back-end will be built using PHP which will work smoothly with the
front-end, which will be built using HTML, CSS, and JavaScript. This means that when users submit the
form, the back-end will easily receive, process, and store the data without issues. The goal is to ensure
a smooth connection between the front-end and back-end, so everything works seamlessly together.

Reliability and Maintenance: The back-end will be chosen for its reliability, meaning it will run
smoothly and without frequent issues. It will be built in a way that ensures it can be easily maintained,
so any problems can be quickly fixed, and updates or changes can be made without causing disruptions
to the system.

In summary, the back-end system will be carefully chosen to meet the project’s requirements, ensuring
that it is capable of handling structured data, scaling as needed, integrating smoothly with the front-end,
and providing secure and reliable performance over time.

4.6 Verification of AI Systems

To specify whether the AI system is accepted or denied, the AI Act and GDPR guidelines is utilized as
cornerstones for the development of the verification for the Trust Model 2.0.

Each AI system is assessed against key criteria based on AI Act and GDPR standards, making sure
ethical and data protection standards are met. The Trust Model focuses on the following:

• Transparency: High-risk systems must clearly document how they make decisions, so that the
outcomes can be verified, traced and if needed, challenged. The model requires these systems to
explain their processes for accountability.

• Bias Mitigation: To lower the risk of discrimination, the Trust Model checks that the AI systems
are trained on diverse, representative data to help prevent biased outcomes that could affect certain
groups.

• Data Privacy: AI systems must comply with GDPR, which means that data is protected and only
used with user consent. The model also includes questions to ensure systems implement good
privacy protections.

23



• Human Oversight: The model requires that high-risk systems allow for humans to intervene in
critical cases to make sure that humans can control decisions with high impact on rights or safety,
which the AI Act requires.

For example, in question 11 of our Trust Model 2.0 where it says ”Does the AI system involve social
scoring (ranking of individuals based on their behaviour, characteristics, or traits)?”, we have set up a
functionality where the AI system is deemed Unacceptable Risk if it does it. This assessment ensures
that high risk and unacceptable risk systems are identified, and adjusted with the rules of the AI Act.

4.7 Literature Study

A literature review was conducted as part of this project. Initially, a preliminary analysis is carried
out to gain an understanding of the project’s subject. Following that, information was collected from
a range of sources. For example we gathered information about the AI Act and EU legislation on AI
systems, see sections 2.5 2.6. The following articles and documents were reviewed and some were used
as a foundation to the project:

• The Netherlands and AI Regulation [21]

• Quality Tools for Public Administration, Finland [22]

• The EU AI Act [23], [24]

• ForHumanity Center Website [25]

• AlgorithmWatch (Vision, Mission, and Values ) [25]

• Artificial Intelligence Act Project [26]

• Artificial Intelligence Act on Substack [27]

Some of the articles shown here were gathered through discussion with DIGG and the Nordic coop-
eration they have with Finnish and Norwegian partners. For example, information about the Quality
Tools for Public Administration [22] was given to us by a person from the Nordic cooperation.

24



5 Implementation

5.1 Database

5.1.1 Remote Server

An online server VPS (Virtual Private Server) from Contabo is purchased to act as a centralized platform
for hosting both our project and its associated data. The decision to opt for a Contabo server was driven
by the need to have a shared environment where all team members could remotely collaborate, manage
project updates and store data in MySQL database. This setup allows us to streamline development
processes ensuring that everyone has access to the most up-to-date version of the project and its data at
any given time.

The first step in setting up our Contabo VPS involved configuring it to handle web traffic and serve
our project files. Apache is installed as the web server to handle incoming HTTP and requests, and
MariaDB (MySQL) as the database management system to store our project data. Once the basic
server infrastructure was up and running, our project code is deployed to the /var/www/html directory,
which is the default location for serving web content.

Git is also configured on the server to allow continuous integration with our GitHub repository.
This ensures that any changes made by team members can be seamlessly updated on the server. Each
member of the team works on their local machine, making changes of the project, which are then pushed
to GitHub. On the server side, using git pull to pull the latest updates from the repository. This process
ensures the server is always synchronized with the latest version of the project, allowing the team to
work collaboratively without worrying about version conflicts or outdated code.

5.1.2 Structure of the Database

In order to visualise the structure of the database a ER-diagram was created, see Figure 2. It displays
two entities and their attributes. The entities in the database are ORGANISATION and AI, where AI
is a week entity. The relation between these entities are that each organisation can create one or more
AI-systems.

Figure 2: ER-diagram of database

Based on the ER-diagram, an UML was created see Figure 3. The ER-diagram is more detailed
because of the data type specification.

25



Figure 3: UML diagram of database

5.1.3 Functionality of the Database

The database implementation uses a class called Connect, which encapsulates the connection to the
MySQL database ”DIGG”.

Its main function will be connecting to the database and performing record insertions into its tables.
1. Creation of Connection: The connect() function in the Connect class creates a new connection

to the database using PHP’s MySQL library. The connection details server name, username, password,
and database name.

2. Inserting Data into the AI Table: The ”insertIntoAiTable()” function enables the insertion of
records into the AI table. This function accepts the parameters ”ID”, ”ORGANISATION ID”, ”NAME”,
”URL”, ”VERSION”, ”STAMP”, ”CREATED DATE”, and ”ANSWERS”. The function executes the
query and returns true if the insertion is successful.

3. Inserting data into the ”Organisation” Table ”insertIntoOrganisationTable()” is declared in the
same manner as ”insertIntoAiTable()”, but this time it operates on the Organisation table. It accepts
”ID”, ”ORGN NR”, and ”NAME”.

The communication with the database was handled with PHP code with two main folders,”Connect.php”
where all connections and SQL queries would be made and ”db functions.php” which acted as an in-
between variable checker that would insert variable data properly and insert NULL where no data was
available. This was done to ensure firstly that the core functions in the first folder would be easily
understandable and secondly letting the second folder act as a storage for all the available functions for
the programmer. The ”connect” folder could hold functions that used other recursive functions.

All communication with these folders were done with JavaScript fetches, these sent in objects filled
with varying variables depending on what type of function was needed. The ”db functions” file would
then sort these into the needed function to the then executed in ”connect”.

The Connect class provides basic database operations, such as Create, Update, Delete, and Retrieve,
which support data management for both AI and Organisation tables.

The only function that doesn’t use this structure is the PHP function in the search file. This is due
to it changing the URL to hold parameters instead, overlooking JavaScript during this occasion. This
was because of the fact that a URL with specified parameter can access whichever indexed element the
user wants. This was then used for QR - code scanning.

5.2 The Website

This section will have all the relevant information used for the creation of the prototype, its many
functions and the design choices implemented to further improve user experience.

5.2.1 Layout of Folders

There are five main pages on the website; index, guidelines, search, form and result, see Figure 4.

26



1 | create.php

2 | guidelines.php

3 | index.php

4 | result.php

5 | search.php

6 |---css
7 | style.css

8 ----includes

9 | calculate_functions.js

10 | connect.php

11 | create_functions.js

12 | db_functions.php

13 | pdf_functions.php

14 | questions.json

15 | search_functions.js

16 ----pdf-kod <-(library)

17 |
18 ----templates

19 footer.php

20 header.php

Figure 4: The Basic structure of our folders

Superfluous files like library contents have been removed from the figure to give an easier understand-
ing of the structure. The main code base was done in the includes folder wherein each file holds the
necessary functions for the five main files.

5.2.2 Header and Footer

The header and footer of the website was inspired by DIGG’s own website. The goal was to imitate
DIGG’s layout as much as possible in order for our product to be experienced as authentic.

5.2.3 Page of Index

The first page of the webpage includes three options the user can choose between: read guidelines, a
search function and to register their AI with a form. Each options lead the user to a new page of the
website.

The page also includes general information about the usage and thoughts behind the stamp and its
importance.

5.2.4 Page of Guidelines

The content of the guidelines page was assigned the lowest priority and is intended to be a space where
DIGG can later input their own text. As a placeholder, the current text on this page was generated by
ChatGPT and serves only to contribute to the visual layout and structure of the webpage, rather than
providing final content.

5.2.5 Page of Search

The main function of this page is to be able to search for an organisation and their stored AI-systems.
Firstly, a search-list was implemented that fetches all organisations from the database and displays them
in a scrollable register. There is a search function that gives the user a possibility to search for a specific
organisation.

When an organisation is chosen from the list then the id of the organisation will be saved in the URL.
This way of saving the choice of organisation can be used when viewing their AI-systems. This is also
utilized in other parts of the website, see Section 5.2.7.

All AI-systems from a certain organisation is listed next to the search-list. In order to achieve this,
the saved id of the chosen organisation in the URL is used to write a query to the database. Only the

27



AI-systems with an organisation id matching the saved id will be displayed. Each AI-system can also be
clicked on in order to reveal more information such as the level of risk its been assigned, the date it was
registered and all answers from the form can be downloaded.

5.2.6 Page of Form

The main use of the form page is to create a dynamic form for users to write in their answers in a quick
and precise manner as possible.

The Forms first function is to read all the data in the file ”questions.json” which contains a large
array with all the available elements for the form. Each element in the array has multiple subcategories
such as ”type” explaining what kind of question it is (Boolean , drop-down or multi choice question).
Other variables available are ”category” which sorts the element into a specified category of the form
depending on the nature of the question. Many more extra variables were included that helped with how
the question should be formatted, e.g., dynamic functionality, extra info and the different options that
will be available. See Figure 5.

1 {

2 "question": "Can you ensure the data is not misused?",

3 "category": "3",

4 "type": "dropdown",

5 "id": "19A",

6 "backgroundColor": "lightyellow",

7 "linked": "",

8 "linkActivation": ["0", "0", "0"],

9 "risk": [["HX", 0]],

10 "stamp": "0",

11 "readmore": "Data storage methods must comply with GDPR and the AI Act",

12 "options": [

13 "Own servers",

14 "From third parties",

15 "On the user's device",

16 "We do not store any data",

17 "None of the above"

18 ]

19 }

Figure 5: JSON example question

The data is then used to create the needed html elements. Additionally each category will change
colours if the user is on the specific category in the form.

When submitting the form, organisation data is sent with a ”fetch” command to the file ”db functions”.
When completed, the same process is done for the submitted AI information. Finally, answers are saved
as JSON format in the session (memory that will disappear when closing the browser tab) for usage in
coming calculations. The user is the sent to the results page where the risk of the AI model will be
calculated.

There is also a near identical page to the ”page of form”. Which is only a slightly modified version
where the data critical to database functionality is omitted. Thus no data will be stored in the record.
This enables users to try out the form before they register their AI.

5.2.7 Page of Results

Calculations are made immediately When arriving to the page ”results.php”. These calculations are
done by once again reading the aforementioned ”questions.json” and creating arrays that store the id for
each question that has a specific risk category. ”U” stands for unacceptable, and immediately removes
any chances for the AI to be accepted, ”H” stands for high risk, which will set extra requirements and
restraints upon the AI to be accepted. The third category, ”HX” is used when the user is already deemed
high risk and will only then be seen as unacceptable.

28



With these values, the model can be sorted into high/low risk and also make the AI model not gain
a stamp if it does not follow specified restrictions.

The page also shows the amount of questions answered, this amount changes if dynamic questions
were answered in the previous page. A QR-code can also be generated that, when scanned, will bring
the user to its registered AI model in the ”search” file. This so that people can easily access the site
without the need to navigate around unnecessarily.

5.3 Reasoning Behind Questions

The main goal was to downsize the form and have fast-answered questions. One of the key improvements
was reducing free-text questions, which in version 1.0 made the form time-consuming. Most of the
questions were transformed into multiple-choice and yes/no formats.

The first step was to go through all 59 questions from the Trust Model Version 1.0 [1]. In this
process, questions were either removed, changed or unchanged. Lots of discussion and arguments took
place and the final decisions can be found in Appendix B. Our arguments were based on the relevance
and importance of the question when referring to the AI act.

In the Trust Model Version 1.0 there were in total nine categories that divided the 59 questions.
With the new set of 30 questions, the group decided to create five new categories each containing a set
of questions, see Figures 6, 7, 8, 9, 10. Afterwards, ChatGPT was used to assist in finding correlations
between the questions. These results were taken into account when forming the categories.

Figure 6: Category of general information

Figure 7: Category of law

29



Figure 8: Category of security

Figure 9: Category of model and performance

30



Figure 10: Category of transparency

When a base structure of the form was created the next step was to map the connection between the
AI Act and the questions. Figure 11 illustrate the whole structure of all relations to the AI act, GDPR,
laws and articles.

Figure 11 also demonstrate what questions are mandatory (blue circle), what answer should result
in an AI being ”high risk” (orange circle), and what answer should result in an AI being ”unacceptable
risk” (red circle). One can also observe a combination of the orange and red circle. This symbolizes a
question becoming a ”unacceptable risk”-question if the AI-system has been determined to be a high
risk.

31



Figure 11: The correlation between the questions and AI act, get the full image with high quality in [28].

32



6 Result

This chapter holds all the results from the project presented.

6.1 Testing

In the following chapter the results of the testing is shown.

6.1.1 Quantitative Usability Test

In the quantitative usability test the User Experience Questionnaire was used, see section 3.8.1. 15
people participated in the study and are all anonymous. The mean value for each question from the
questionnaire can be seen in Figure 12. Figure 13 displays the mean value from Figure 12 on the scale
-3 to 3.

Figure 12: Values for all 26 questions and what aspect category they belong in

The mean value for each category are listed in Table 5. Figure 14 is a visual representation of the
values in Table 5.

33



Figure 13: Mean value of each aspect from Figure 12 (Visual representation)

Category Mean value

Attractiveness 1,289
Perspicuity 1,217
Efficiency 1,533
Dependability 0,917
Stimulation 0,717
Novelty 0,850

Table 5: Mean values for each aspect category

Figure 14: Mean values from Table 5 for each usability aspect (Visual representation)

34



6.1.2 Qualitative User Test

Feedback and observations from User 1 in the first qualitative user test were the following:

• On Question 1 we should add a descriptive text to ”Registration Number” since it was slightly
unclear for User 1 what it should contain.

• On Question 5 there can be multiple answers that fits in, for types of AI.

• If you had not been knowledgeable within the subject of AI and AI legislation it would have difficult
to complete the form.

• When completing the form it would be preferable to be able to go back and edit the form, instead
of having to redo the process again. The current button result.php page does not have all data,

• ”Read More” not visible enough, easy to go unnoticed. Would be great with something like an
”info” icon to make it easier for the user to notice.

• On Question 5, may be easier to simplify ”Question Answering Model” to ”Chat-bot” to make it
easier to understand what it is. May also be beneficial to have examples of the different models, so
for example, clicking Natural Language Models can show examples of different NLP’s as ChatGPT.

• For the stamp-obligatory questions it may be useful to have an argumentative text to why it is
obligatory, or why answering yes/no (depending on question) results in the AI getting denied.

• When answering ”wrong” it may be beneficial to have a red text explaining why that answer is
bad or resulting in a denied AI.

• On Question 13 we should clarify what the risks are for the categories (High-/Unacceptable-/Low
Risk).

• Add the category ”Text Analysis” on Question 5 since it’s a growing method for AI’s used by
companies. Could also add in a few more categories.

• On Question 25 there would be preferable to also have ”Accuracy Score” to choose from in the
performance metrics.

• On Question 24 both Yes and No was correct for user 1 when doing the test, and if both are correct
for some AI’s it may not be useful to have in the form.

• On Question 24 it is unclear what the questions means - we should clarify that it is about random-
ness/temperature.

• On Question 29 we need to either remove or update the function for it in regard to denying the
AI or not since it incorrectly can deny AI’s that are non-High Risk. In case for User 1 we suspect
it incorrectly denied his AI even though that question should only be denying AI’s that are High
Risk if answering incorrectly, and his was not a High Risk AI.

• May be beneficial to have a toggle at the start of the form that makes the form you fill in register
in the database or not. You can then fill in the form to test your AI if you would want to.

Feedback and observations from User 2 in the first qualitative user test were the following:

• User 2 wants the house icon to be clickable, with navigations going to the starting page

• There was too much text covering the ”Guidelines” page. Suggestion was to have the information
about the AI Act guidelines to expand when clicking on them, giving the ”Guidelines” page a
cleaner look.

• Clicking on the categories in the side-menu when completing the form should navigate you to the
top of that category and not to the middle of it, which our form did.

• User 2 wanted an explanation to why his AI system was denied when completing the form. Should
have an explanatory text that says why or on which question the AI got denied.

• After completing the form user wants to be able to backtrack to the filled in form. At the time our
form was cleaned out when backtracking to the form, after completing it.

35



After the first user test we adjusted parts of the trust model in alignment with the feedback from the
first two users. Since time was limited, not all changes could be completed in time for the second user
test, e.g., ”Registration Number” on Question 1 was not changed or clarified for the second test, among
a few other things. But after doing the second user test the feedback and observations from User 3 in
the second qualitative user test were the following:

• User 3 thought the form was easy to navigate, and found it easy to find what the user was searching
for, especially when compared to the initial version of the trust model (Version 1 from DIGG).

• Confusion on which button to click between ”The Form” and ”The Test Form” when completing
the form on task 4. Having a descriptive text could clear that issue.

• Registration number was a bit confusing, changing it to ”Organisation Number” would make it
more clear to what it actually is. This is feedback that was in the first test that we did not have
time to adjust in time.

• The group also observed that in the database the registration number (or organisation number)
should be a ”Varchar” and not an ”Integer” which it is at the moment.

• On Question 5 user took some time to find the correct type of AI model for the users’ AI. This can
be from the question having alot of choosable options, but it was worth noting.

• On Question 6 user said most categories was somewhat applicable, but ultimately only choose the
”Private Sector” option since it was the best fit.

• On Question 18 user had some slight issues understanding the question. May be beneficial to make
it more clear for future users.

• User 3 liked that our forms was based on options, which made it easier to understand and complete
the form, especially when compared to the initial version of the trust model.

• User 3 did prefer the ”Nästa Kategori” button on the initial version from DIGG, compared to our
version which have all categories on one page.

• On Question 25 user was missing the option ”Recall Score” since it was the method used for their
AI model.

6.1.3 Evaluation of AI Act Categorisation using LLM’s

An evaluation of AI’s through our model was made using Large Language Models (LLM’s). By prompting
the LLM’s to create AI systems and categorising them according to the AI Act (See Appendix E), we
could test the generated AI systems with our trust model and cross-validate the results between our
model and the LLM’s. The LLM’s used for this test was ChatGPT, Claude and Copilot. The results of
the evaluation is shown in the following table (Figure 15) where the ”H” stands for High-Risk, ”L” stands
for Low-Risk, ”U” stand for Unacceptable-Risk and ”N” stand for Non-Option. Non-option means that
the LLM was not prompted to make the AI system a specific risk within the AI Act, but to give it a risk
by itself after creating it. To see the description of each risk level see 2.5

Figure 15: Test results of generated AI systems

This resulted in a success rate of 91.67% at getting the same result as the LLM’s in 11 out of 12
generated AI systems.

The red ”L” in the table indicates that we got a different answer that the LLM in the specific task.

36



6.1.4 Time Efficiency Test

Since data was lacking from the previous trust model, an LLM (ChatGPT) was used for this test as well,
to generate theoretical values through effective prompting. The LLM was provided with PDFs containing
the questions and response types from both the initial and revised versions of the trust model. After
prompting the LLM, we obtained the following results:

If we assume expertise in the relevant legal, technical, and ethical aspects and no need for external
consultations or document reviews, filling out this form in a detailed, lawful, and comprehensible
manner would likely take about 3–4 hours. This estimate accounts for:

1. Thorough Answers to Legal and Compliance Questions: 60–90 minutes to address questions
on GDPR, risk analysis, discrimination laws, and data handling compliance.

2. Technical Fields: 60 minutes to specify AI design, data security, and model training/testing
strategies accurately.

3. Ethical and Transparency Fields: 30–45 minutes to cover questions on user impact, trans-
parency, and bias handling.

4. Review and Quality Check: 30 minutes to ensure that responses are consistent, compliant,
and comprehensive.

Given expertise and streamlined input, a 3–4 hour window is reasonable to complete the form to
high standards.

Table 6: ChatGPT response to the initial version

The prompt for response in Table 6 can be seen in Appendix F
This response is in alignment with what Mats Snäll from DIGG has mentioned in project meetings.

He stated that the current form could in some instances take a whole workday to complete, from what
he has heard from public administrations filling the form.

Given this is a structured form with mostly Boolean, dropdown, and multi-choice questions, it
should be relatively quick to complete for someone who is knowledgeable about the AI system and
its general information. Here’s an estimated breakdown of how long it would take:

1. Boolean Questions: These are yes/no answers, so they would only take about 10-15 seconds
each to answer. There are around 20 Boolean questions, which would take approximately 5
minutes.

2. Dropdown Questions: Selecting from a list of options is also quick, likely taking 10-15 seconds
per question. With about 4 dropdown questions, this would take 1-2 minutes.

3. Multi-Choice Questions: These require slightly more consideration, especially if multiple
options can be selected. Each multi-choice question might take about 30-45 seconds to
review and select all relevant options. With around 5 multi-choice questions, this should
take about 3 minutes.

With an uninterrupted flow, it would take approximately 10–12 minutes to complete the form if
no additional details or consultations are needed and general information is known.

Table 7: ChatGPT response to our revised version.

The prompt for response in Table 7 can be seen in Appendix F

6.2 Logic of the Form

The final questions used in the form can be viewed in Appendix C.

37



6.3 Product Discovery

This section presents the pretotype and mockup as initial steps before developing the final product.

6.3.1 Pretotype

To create the web-interface, a few analogue sketches/pretotypes was made for each page. After creating
the sketches, an evaluation was made to pick the best sketches and compile it into a final sketch. The
final sketch is shown in Figure 16.

Figure 16: Pretotype of the product

6.3.2 Mockup

To be able to show our initial idea of the web-interface to the client and relevant stakeholders, a mockup
was created. By doing this the web-interface could be iterated before it was implemented in the product.
Initially two mockups were made followed by an evaluation of the two to come up with a final version.
The final mockup is shown in Figure 17.

38



Figure 17: Digital sketches of the website, mock-up
39



6.3.3 Types of Stamps

Figure 18 shows 14 different stamps where number 11 was chosen.

Figure 18: Different options for stamp

40



6.4 Final Product

This section describes all pages of the website.
Figure 19 is the home page of the website. The are three main choices: guidelines (directing the user

to the Figure 20), our record (taking the user to Figure 21) and register your AI (leading the user to
Figure 22).

Figure 19: Home page

Figure 20 is a webpage that contains chatGPT generated text. This text might be changed to
whatever guidelines one want to display.

41



Figure 20: Guidelines page

On the search page the user can find all approved AI-systems that has been registered, see Figure
21. Information such as the date of registration, risk level and the answers of the form can be viewed.

Figure 21: Search page

The top of the from can be seen in Figure 22. The categories contaning different questions. Figure 23
shows the form with different types of questions, such as yes/no, dropdown and multiplechoice question.

42



Figure 22: The form

Figure 23: Scrolling down in the form

Once the form is submitted, the user will be directed to either a page saying the AI-system has been
denied, see Figure 24, or accepted, see Figure 25. If denied, the user is given the reasons to why. If
accepted, the user is given a stamp with a QR-code.

43



Figure 24: Denied result page

Figure 25: Accepted result page

Figure 26 is similar to Figure 22. The difference is that 26 is the test version of the form. Meaning
that the form can be used for testing a AI-system and the user can get an answer if it is denied or
accepted, but the AI-system is not stored in the register.

44



Figure 26: The test version of the form

45



7 Discussion

In this chapter the work in the group is discussed and we will analyse the results of the four different
testing of the prototype. Challenges we encountered during this project is also brought up. Finally, we
propose some examples of future development.

7.1 The Work Within the Group

We were able to work together as a team of five on — and even separated by great distances our
collaboration still worked well throughout the project. First, we met in person to build up our workflow
and project goals. We then moved into a fully remote fashion as the project developed, which enabled
everyone to attend and continue doing what they were hired for without travel restrictions.

Initially we were using both Miro and Notion to organise our ideas & tasks, but decided that Miro
will be better suited since we love ability of visual brainstorming and process mapping. So Miro was our
main tool to bring everything together, organise it and alter in real time making sure all parts of the
Trust Model meshed beautifully but consistently throughout the execution.

For organisational purposes we also kept three lists of our work: done, to-do and in progress. This
system gave clear guidance to every person, allowing all people joining the project easily focus on their
work and follow towards a single main goal. These lists enabled us along with the use of visualizing our
workflow on Miro, to keep ourselves organised and achieve a great level of synergy and momentum while
moving forward.

7.2 Analysing the Results

The following section will go through the results and how they are perceived.

7.2.1 Quantitive Usability Tests

The results from Table 5 shows that the mean value is above 0.8 for all categories except ”Stimulation”
who got 0.717 and is seen as neutral. The highest mean value was 1.533 for category ”Efficiency”. This
is considered a really good result according to the authors because they state that it is extremely unlikely
to observe values above +2 or below -2. Categories ”Attractiveness” and ”Perspicuity” had mean values
1.289 and 1.217 respectively. These are also viewed as good results. The categories ”Dependability” and
”Novelty” got mean values 0.917 and 0.850 respectively. But they are also positive outcomes, leaning
towards a more neutral score.

The categories we have focused on in our project are ”Efficiency”, ”Dependability” and ”Attractive-
ness”, in that order. The result of all these three aspects are all positive.

The study included 15 peoples opinions. This number could have been higher in order to obtain a
more representative sample and increase the reliability of the findings. But on the other hand, it suggests
that the website is likeable and we are moving in the right direction with the product.

7.2.2 Qualitative User Tests

After performing the first user test we gathered feedback that led to notable adjustments in the trust
model. Some issues arose from the test, for example, there were some limitations in form navigation and
some unclear options in certain questions. Something that was very clear from the first test were also
that the ”Read More” drop-downs were not visible enough for the users, since they both did not pay
attention to it when completing the form.

After the feedback some of the adjustments were to change or simplify certain questions in the form,
but beyond that we did more altercations to the trust model which for example included:

• Making the house clickable, to navigate the user to the starting page

• A border for the categories in the side-menu when completing the form. This is something that
triggers when hovering the specific category

• Adding an information icon and a drop-down symbol to the ”Read More” drop-downs.

Several other adjustments were made, but with our limited time we could not complete all the things
from the initial feedback from the first user test to the second. This led to us getting some of the same

46



feedback on the two user tests.

Even with the limited time, we could quickly conclude that the feedback from the second user test
indicated improved usability. But there were still some minor navigation issues, for example, the newly
added button ”Test the Form” under the ”Register your AI” box made it a bit unclear for the user to
understand which one to click when doing the fourth task of the user test which included completing the
form.

But overall, the iterative feedback allowed us to improve the model’s user-friendliness to the final
product,

7.2.3 Evaluation of AI Act Categorisation using LLM’s

Since it was previously mentioned, the group members gained no previous data to work with and thus
have had to fabricate their own data and test users, one such was the creation of AI-models with the use
of an AI. This was done with multiple different AI models and as such the reliability of the generated
answers can vary a large amount.

This is why the group felt that it was safest to create each type of AI test with each model (more
info can be seen in section ??). As to gain a wide variety of answers to reliably see if filling in the form
worked as expected. Due to the reliable results of the prototype, the group is fairly confident that it
could handle real world data. Of course these are only estimations, since no real world public admin has
filled in the form.

Multiple small factors could slip through without our notice. The models generated were generally
quite extreme in their functions, if the model was to be seen as unacceptable then it would be imperiously
restrictive, intrusive and with dictator like themes. As such extremes were made, real world trials will
most likely have many more borderline cases when registering an AI model.

This simply means that the prototype would need more solid precise tests to be reliable when handling
real world examples.

This is definitely possible to test on in the future when usable testing material is available.

7.2.4 Time Efficiency Test

It’s difficult to correctly verify the amount of time needed to fill in a large form such as Trust Model
Version 1.0. It can vary greatly depending on the users knowledge base, the subject matter of the
question, if the question is properly formulated and if any people or documentation is needed to be
reviewed to be able to answer the questions accurately. It can even depend on the mood or energy of the
user. All these points creates difficulty when creating reliable time calculations for how long each form
would take to fill in.

An average could be made by repeating the process multiple times or using previous data. But since
no data was available from the previous version this method was not an option. To gain reliable results
by recording the time it takes to fill in the Trust Model Version 1.0, one would have to fill in the form
multiple times. This would take up to multiple days to accomplish.

Thus the natural answer was to try and make an estimation, which an AI-model was then tasked
with. The form in the prototype would take around 10-12 min and the Trust Model Version 1.0 would
take 3-4 hours (assuming an expert is the user and they are not revising documents). This data was taken
with an armload of salt since there isn’t a certainty that the model understood the prompt correctly or
that the calculations might be incorrect.

This was then compared with the data gained from user tests (see section ??), which gave 4-6 min.
While it does point to fairly lower time required, one can also consider that the users were allowed to
fill in the form with imagined data. Regardless of the consequences which could indicate that the user
simply picked an answer without deep consideration. This in turn could speed up the process a fair
amount.

Therefore it seemed reasonable that the AI’s approximation was used as a ceiling of reliable time it
would take to fill in either form, i.e., 10-12 min seems like a fair estimation. Comparing this with the
length of time it takes to fill in Trust Model Version 1.0, i.e., 3-4 hours, our prototype provides a huge
improvement regarding efficiency.

47



7.3 Challenges and Limitations

This section will include the difficulties that we did not plan for, the teams negligence or accidents within
the project.

7.3.1 Personas

While it was first decided that personas should be created to simulate a large variety of different types
of users, as time passed, less consideration was brought to the testing. This could be because not all
users understood the methodology of the persona tests which might be the reason for their negligence.

Even though the group members have each made their own persona as tasked. Other tasks of more
importance were prioritized instead and thus the actual testing with a persona was left behind. Multiple
different tests were then created instead which left the persona on the drawing board forever.

This issue could have been circumvented if the group had made more precise means of calculating the
goals, and written these methods down. Instead, a few goals were made and while a general methodology
was decided for example, ”we should calculate the time of the page” the concrete method was not
implemented immediately, like using either AI a time or a guest. By the end of the project, the group
felt that the persona tests were little to no use due to the large amount of user test carried out.

7.3.2 Task Dependency

One of the largest issues that the group had was a disparity created after the first scrum sprint. More
specifically it was the setup of a database storing the necessary data which the prototype would then
recall. This task was allotted to two group members as their main task. They could not finish the task
after 4 sprints were over. Which was half the allotted time for the project. The task was then relegated
to another group member which then created a local database to continue the work. Since future tasks
were dependant on the usage of a database, work was slowed down for a time due to this. Later a remote
database was created and all tasks could be carried out as planned.

7.4 Future Work

This section will show all the different ideas that the group had for future development and other
possibilities.

7.4.1 API

The client knowing a few people in IBM that work on gaining data from an AI model, therefore it was
theorized that with proper analysis and API could be created that linked these two projects together.
Due to the removal of free text in the questions in V1.0 the form could easily be answered with a
very small amount of data. Many of the parts like processing power and model could automatically be
answered by the data stream with the user only needing to fill in any questions where the model was
unsuccessful in doing so. This was sadly shelved for the future, this was due to time constraints and
because the IBM group focused mostly on the economical side and thus our interests split.

7.4.2 Prompting

The Trust Model for AI systems has potential for more development to further enhance its usability,
adaptability, and impact on AI governance. One area for future work involves expanding the model’s
dynamic form capabilities. By adding additional customization features, the form could better adapt to
the specific needs of different AI systems.

Another focus for future work could be adding guided prompts to help users better understand each
question and criterion. This guidance could make the model accessible to users with varied levels of
technical expertise, encouraging wider adoption and a more transparent assessment process. Integrating
these supportive features would help reduce user errors and ensure consistent, reliable data for each
assessment.

Long-term, the vision for the Trust Model is to establish it as an industry standard in AI evaluation.
As AI systems become more widespread, this tool could serve as a benchmark for ethical and trustworthy
AI practices. By partnering with regulatory bodies and AI-driven organisations, the model could play
a key role in creating a unified approach to AI governance. Ultimately, a mature version of the Trust

48



Model could support responsible AI innovation on a larger scale, setting a foundation for a future where
AI systems are both highly capable and publicly accountable.

7.4.3 AI model

For future work an AI could be created and trained using the data gathered from different users. This
gives the AI the ability to continuously improve and learn, and makes it more efficient and reliable.
However this will require building the right infrastructure and using special tools for it to learn. Some of
these requirements would be to provide a large server that can hold every word a user types which can
be complicated and costly, which is something to take in consideration. Another important procedure
would be to inform the user that his prompts are going to be stored and used for further development
and improvement, which may sound scary for some people and can therefore be refused.

49



8 Conclusion

The project has achieved the milestones set out in the development, such that it now is leaner, more
user-friendly and takes legal ramifications into consideration from the pre-specified guidelines. We were
able to simplify the form from 59 free text questions to 35 option-based questions. It became more usable
while still retaining the essential elements required to consistently categorising AI models into their true
risk level.

Furthermore, with the results gained from qualitative user tests, time estimation and quantitative
usability tests, we can see that they all shine the prototype in a mostly positive light. The results show
that the prototype also achieves the goals set out in the beginning of the project (see Section 1.5) thus
the project has been deemed a success. It was estimated that the Trust Model version 1.0 took about
3-4 hours, although in a real scenario it would take days for a group of people to fill in the form. Our
solution provides a short and compact form which would just take one person about 10-12 minutes. This
number is also only an estimation an therefore we recommend Digg to do further usability tests with
real data.

Our prototype has a json file containing all questions in a well structured manner. This makes it easy
to remove, add, rearrange, change text and type of question without doing any programming. Digg can
therefore go through the form once more and easily make changes.

From this project, we have gained valuable insights into AI legislation and the newest regulations
in the field. We also learned about the many tools and designs used when creating accessible and
functional websites. It broadened our horizons toward responsible AI practices, group management, and
collaborative development practices.

This work will hopefully create an easier time for public administrations to register their AI model
and follow current regulations. This can help relations with the public when it comes to AI usage, and
in turn increase trust.

Thank you for reading.

50



References

[1] Digg, Förtroendemodellen, Last accessed 10 October 2024. [Online]. Available: https://www.
dataportal.se/fortroendemodellen.

[2] Overheid.nl, The algorithm register, Last accessed 30 October 2024. [Online]. Available: https:
//algoritmes.overheid.nl/en.

[3] OECD.AI, Polices, data and analysis for trustworthy ai, Last accessed 31 October 2024. [Online].
Available: https://oecd.ai/en/.

[4] C. W. Thomas Preston werner, Github, Last accessed 7 November 2024. [Online]. Available: https:
//github.com/.

[5] Wikipedia, Unified modeling language, Last accessed 17 October 2024. [Online]. Available: https:
//en.wikipedia.org/wiki/Unified_Modeling_Language.

[6] A. Friends, What is xampp? Last accessed 17 October 2024. [Online]. Available: https://www.
apachefriends.org/.

[7] W. Schools, Sql- tutorial, Last accessed 16 October 2024. [Online]. Available: https://www.
w3schools.com/sql/.

[8] Figma design. [Online]. Available: https://www.figma.com.

[9] Miro. [Online]. Available: https://www.miro.com.

[10] Notion. [Online]. Available: https://www.notion.so.

[11] Discord. [Online]. Available: https://discord.com/.

[12] Color contrast. [Online]. Available: https://www.color-contrast.dev/?txtColor=FEF3C7&
bgColor=059669.

[13] E. Commission, Proposal for a regulation laying down harmonized rules on artificial intelligence
(artificial intelligence act) and amending certain union legislative acts, Last accessed 29 October
2024, 2021. [Online]. Available: https://artificialintelligenceact.eu/the-act/.

[14] ArtificialIntelligenceAct.eu, Risk-level summary of the ai act — eu artificial intelligence act, Last
accessed 29 October 2024, 2023. [Online]. Available: https://artificialintelligenceact.eu/.

[15] E. Parlement, General data protection regulation gdpr, Last accessed 30 October 2024, 2018. [On-
line]. Available: https://gdpr-info.eu/.

[16] Scrum Guide, Last accessed 25 September 2024. [Online]. Available: https://scrumguides.org/
scrum-guide.html.

[17] Wikipedia, Swot-analys, Last accessed 25 September 2024, 2024. [Online]. Available: https://sv.
wikipedia.org/wiki/SWOT-analys.

[18] M. S. Andreas Hinderks and J. Thomaschewski, User experience questionnaire, Last accessed 27
October 2024. [Online]. Available: https://www.ueq-online.org/.

[19] Regeringskansiliet, Uppdrag att främja offentlig förvaltnings förm̊aga att använda artificiell intelli-
gens, Last accessed 27 September 2023, 2021. [Online]. Available: https://www.regeringen.se/
regeringsuppdrag/2021/06/uppdrag-att-framja-offentlig-forvaltnings-formaga-att-

anvanda-artificiell-intelligens/.

[20] Digg, Förtroendemodellen version 1.0. Last accessed 27 September 2023. [Online]. Available: https:
//www.dataportal.se/fortroendemodellen/utveckling.

[21] H. AI, The netherlands and ai regulation, Last accessed 31 October 2024, 2024. [Online]. Available:
https://www.holisticai.com/blog/the-netherlands-ai-regulation.

[22] G. of Finland, Laatutyökalut – quality tools for public administration, Last accessed 31 October
2024, 2024. [Online]. Available: https://laatutyokalut.suomi.fi/public.

[23] Regulation of the european artificial intelligence act, Last accessed 30 October 2024, 2024. [Online].
Available: https://eur-lex.europa.eu/eli/reg/2024/1689/oj.

[24] Eu ai act: Regulation on artificial intelligence, Last accessed 30 October 2024, 2023. [Online].
Available: https://www.europarl.europa.eu/topics/en/article/20230601STO93804/eu-ai-
act-first-regulation-on-artificial-intelligence.

51

https://www.dataportal.se/fortroendemodellen
https://www.dataportal.se/fortroendemodellen
https://algoritmes.overheid.nl/en
https://algoritmes.overheid.nl/en
https://oecd.ai/en/
https://github.com/
https://github.com/
https://en.wikipedia.org/wiki/Unified_Modeling_Language
https://en.wikipedia.org/wiki/Unified_Modeling_Language
https://www.apachefriends.org/
https://www.apachefriends.org/
https://www.w3schools.com/sql/
https://www.w3schools.com/sql/
https://www.figma.com
https://www.miro.com
https://www.notion.so
https://discord.com/
https://www.color-contrast.dev/?txtColor=FEF3C7&bgColor=059669
https://www.color-contrast.dev/?txtColor=FEF3C7&bgColor=059669
https://artificialintelligenceact.eu/the-act/
https://artificialintelligenceact.eu/
https://gdpr-info.eu/
https://scrumguides.org/scrum-guide.html
https://scrumguides.org/scrum-guide.html
https://sv.wikipedia.org/wiki/SWOT-analys
https://sv.wikipedia.org/wiki/SWOT-analys
https://www.ueq-online.org/
https://www.regeringen.se/regeringsuppdrag/2021/06/uppdrag-att-framja-offentlig-forvaltnings-formaga-att-anvanda-artificiell-intelligens/
https://www.regeringen.se/regeringsuppdrag/2021/06/uppdrag-att-framja-offentlig-forvaltnings-formaga-att-anvanda-artificiell-intelligens/
https://www.regeringen.se/regeringsuppdrag/2021/06/uppdrag-att-framja-offentlig-forvaltnings-formaga-att-anvanda-artificiell-intelligens/
https://www.dataportal.se/fortroendemodellen/utveckling
https://www.dataportal.se/fortroendemodellen/utveckling
https://www.holisticai.com/blog/the-netherlands-ai-regulation
https://laatutyokalut.suomi.fi/public
https://eur-lex.europa.eu/eli/reg/2024/1689/oj
https://www.europarl.europa.eu/topics/en/article/20230601STO93804/eu-ai-act-first-regulation-on-artificial-intelligence
https://www.europarl.europa.eu/topics/en/article/20230601STO93804/eu-ai-act-first-regulation-on-artificial-intelligence


[25] Forhumanity center, Last accessed 30 October 2024, 2024. [Online]. Available: https://forhumanity.
center/.

[26] Artificial intelligence act: Information and analysis, Last accessed 30 October 2024, 2024. [Online].
Available: https://artificialintelligenceact.eu/.

[27] Artificial intelligence act - substack, Last accessed 30 October 2024, 2024. [Online]. Available:
https://artificialintelligenceact.substack.com/.

[28] Relation between questions and ai act, Last accessed 30 October 2024, 2024. [Online]. Available:
https://github.com/Puffington/DIGG/tree/main/LOGIC.

[29] Json files used for prompting, Last accessed 30 October 2024, 2024. [Online]. Available: https:
//github.com/Puffington/DIGG/tree/main/TXTFILES.

52

https://forhumanity.center/
https://forhumanity.center/
https://artificialintelligenceact.eu/
https://artificialintelligenceact.substack.com/
https://github.com/Puffington/DIGG/tree/main/LOGIC
https://github.com/Puffington/DIGG/tree/main/TXTFILES
https://github.com/Puffington/DIGG/tree/main/TXTFILES


Appendix

A The User Experience Questionnaire

Figure 27: The user experience questionnaire [18]

53



B Questions from the Trust Model Version 1.0

Below is a table containing all questions from the Trust Model version 1.0. In the left column there
are colours that symbolizes our decision regarding the specific question. In right column there is an
explanation to our decision.

In the right column there might be a reference to questions in the new from; version 2.0. Ex: ”V2.0
Q27, Q29” means question 27 and 29 from version 2.0. When there is a reference to a question without
the specified version, i.e ”Q10” it is refereed to questions with in the current table.

54



… - Keep the question as it is
… - Change the question
… - Remove the Question

* Free text question

Original question from V 1.0 Comment/Motivation

1. Diarienummer

2. Ange datum då granskningen genomförs Automatic

3. Vilket AI-system och vilken version av det är det ni som ni
genomför förtroendemodellen för? We only want the name of the AI

4. Vilka funktioner deltar i att genomföra förtroendemodellen? not a question about the ai

5. Beskriv syfte och mål för AI-systemet the answer would be free text, which
isn't viable

6. Hur och av vilka ska AI-systemet användas och vilken/vilka
funktionen ansvarar för AI-systemet och dess delar? free text*, similar to Q9

7. Kommer AI-systemet användas för att ge stöd till ett beslut
riktat mot enskilda? q7 & q8 exclude each other, thus

made a dropdown in v2.08. Kommer AI-systemet användas för att fatta ett automatiserat
beslut?

9. Vilka grupper kommer att påverkas av AI-systemet? ai act

10. Vilka behöver veta att AI-systemet används och hur får de
kunskapen?

* , human oversight question was
added instead

11. Kommer privatpersoner och företag att få information om hur
AI-systemet fungerar? Transparency!!!

12. Är det rättsligt klarlagt att ni kan använda de data ni vill
använda när ni utvecklar, tränar eller använder ert AI-system? Transparency

13. Behandlar ni personuppgifter när ni utvecklar, tränar eller
använder ert AI-system? GDPR

14. Har ni gjort en analys av AI-systemet utifrån ett
informationssäkerhetsperspektiv? AI Act, msb.se

15. Har ni gjort andra analyser t.ex. med anledning av
bestämmelser för krisberedskap eller enligt
säkerhetsskyddslagen?

Similar to Q14

16. Har ni gjort en riskanalys gällande risken för diskriminering
utifrån diskrimineringslagen, av vilka personer som ska utveckla,
träna och utvärdera AI-systemet?

do.se (Ai Act?)

17. Vilka risker finns det för att AI-lösningen är eller uppfattas som
integritetskränkande?

*, vague, this subject is handled in
Q16 & Q13



18. Vilka processer har ni för att veta om systemet behöver tränas
om pga. t.ex. omvärldshändelser? *, no connection to a law or ai act

19. Kan AI-systemet bidra till de globala hållbarhetsmålen i
Agenda 2030?

not relevant for now, possible future
update

20. Hur ska AI-systemet ska förvaltas, övervakas och utvärderas
efter implementering?

*, similar question exists (V2.0 Q27,
Q29)

21. Klarlägg de krav som finns för att utveckla AI-systemet. Det
inkluderar krav som är funktionella för systemet, driftkrav samt de
krav som finns för övervakning och vidmakthållande av systemets
funktionalitet.

*, no connection to a law or ai act

22. Har ni klarlagt och dokumenterat andra krav som ställs för
planering, dokumentation, mätningar, test, verifiering och
spårbarhet för utveckling och drift.

Ai Act

23. Finns ytterligare kravställningar identifierade utifrån syfte med
AI-systemet (ex. prestanda, tillgänglighet, transparens,
tolkningsbarhet, förklarbarhet) som inte tagits upp tidigare i
avsnittet?

we got Q10, it's an övrigt-fråga

24. Beskriv övergripande er valda design-/utvecklingsmetod för
AI-systemet inklusive t.ex. modeller.

*, only say which type of model is
used (V2.0 Q5)

25. Har ni gjort en kvalitetsplan för den tillämpning ni ska utveckla,
testa samt integrera i ett it-system? no connection to a law or ai act

26. Beskriv målprocesserna för AI-funktionaliteten i systemet. *, only include ai relevant goal (V2.0
Q11, Q12)

27. Är ert AI-system en del i ett större it-system? Transparency, no law

28. Finns det andra komponenter (eller regler) inbyggda i
it-systemet som interagerar med AI-system/modellers resultat och
påverkar det slutliga utfallet?

similar to Q27

29. Beskriv kort hur interaktion ska realiseras i systemdesignen
mellan it-systemet och AI-systemets komponenter. *

30. Hur kan ni hjälpa mottagaren att förstå/tolka svaret/resultatet
från AI-systemet *, similar to V2.0 Q33

31. Kommer insamlad data att delas med tredje part? Ai act

32. Hur ser tillgängligheten till eventuellt användbara data ut? Reword the question, Add
dropdown, transparency

33. Beskriv hur data kommer att lagras och hur länge, hållas
spårbart mot källa, samt skyddas. *, similar to Q32

34. Kommer data att innehålla känsliga uppgifter? Ai act

35. Finns det krav på att data ska gallras? not that important, transparency

36. Finns det risk för att data innehåller insamlingsbias? Ai act



37. Är datakvaliteten sådan att data behöver bearbetas?
Answer dosen't matter, only quality
of data is relevant. no connection to
a law or ai act

38. Finns andra potentiella källor till bias i datan? övrigt fråga, similar to Q36

39. Uppdateras AI-systemet automatiskt via nya data? Transparency

40. Finns det andra eller kvarstående problem med datan och
finns det i så fall en plan för att ta hand om dessa problem? *, övrigt fråga

41. Motivera kortfattat designval och hur datafångst och
databearbetningsflöde utformats för AI-systemet.

*, too broad to turn into a
option-based question, no
connection to a law or ai act

42. Motivera kortfattat val av algoritmer för AI-systemet.
*, too broad to turn into a
option-based question, no
connection to a law or ai act

43. Vid träning av AI-systemet, beskriv hur ni undviker att valda
modeller blir övertränade.

*, too broad to turn into a
option-based question, no
connection to a law or ai act, similar
to V2 Q25

44. Optimeras AI-systemet efter initial träning/test? Transparency

45. Går det, om man försöker, att återupprepa och reproducera
design/realisering och få samma resultat?

Rephrase to specify temperature or
consistency, transparency

46. Hur mäter ni att AI-systemet är tillräckligt tränat? Transparency - Useful data to know
method of measuring

47. Beskriv eventuella avvikelser som uppkommit gentemot initial
kvalitetsplan och hur avvikelserna påverkar kraven.

*, too broad to turn into a
option-based question, no
connection to a law or ai act, not that
important

48. Uppfylls driftkraven när AI-system/modeller sätts i sin slutliga
it-infrastruktur?

Redundant question since we expect
this to practically always be true.

48.5 Har hänsyn tagits för målsystemets driftkrav då
infrastrukturen för AI-system och modeller byggts? Det kan
innebära drift(SLA)krav på att klara varierande laster och på att
kunna snabbt återstarta eller åtgärda uppkomna problem.

Correlates to previous question, so it
is also not used in our model.

49. Beskriv slutlig systemarkitektur utifrån ingående AI-system
syfte och funktionalitet.

*, too broad to turn into a
option-based question, no
connection to a law or ai act, not that
important

50. Hur presterar AI-systemet separat? Follow up question to Q46.
Measurable data

51. Hur presterar it-systemet inklusive AI-systemet/modeller som
helhet?

We are focusing on the AI-model
and not the IT-system so this is
redundant.



52. Finns resultat från systemtester med användare av systemet?
A broader question about
documentation have been
implemented.

52.5 Beskriv vilka tester som genomfördes och resultat. Correlates to previous question, so it
is also not used in our model.

53. Finns liknande AI-system eller AI-modeller i andra it-system
(externa eller interna) som det går att jämföra prestanda emot?

No correlation to AI act and general
laws.

54. Ange tillgängliga referenser till eller beskriv kort metodiken i
använda utvärderingsmetoder för AI-systemet

*, too broad to turn into a
option-based question, no
connection to a law or ai act, not that
important. Similar question already
exists. V2 Q25

55. Kan ni förklara AI-systemets utfall? Similar question exists that covers
the AI's explainability

56. Finns ett systematiskt sätt att säkra spårbarhet, övervakning
och resultat för AI-systemet? Ai act

57. Finns det några licenser kopplade till de AI-system eller
AI-modeller som ingår i it-systemet? Transparency

58. Beskriv hur kunder/användare av it-system med AI-system
kan ge feedback. Beskriv också hur ni kommer att hantera
klagomål och felaktigheter.

*, outside of the scope of AI-systems

59. Finns planering för hur man ska agera då AI-systemet inte
fungerar som det ska? Ai act



C Questions to the Trust Model Version 2.0

Below is a table containing all questions used in the Trust Model version 2.0. It contains the logic and
relationships between questions.

The column named ”Dynamic” shows the relation between some questions. Depending on what you
answer on one question there might be a follow-up question.

The type of a questions answer is shown in column ”Type”. There are five different types:

• Number - only digits allowed

• Text

• Bool - yes or no

• Multi - one can select from multiple answers

• Dropdown - one can select only one answer from a list of options

The column ”Stamp” indicates if the question has to be mandatory to answer in order to achieve
transparency and provide enough information to detect high- and unacceptable risk models.

In the column ”Risk level” there are three types of answers; H, U and HX.

• H - depending on the answer to this question it might result in the AI-system being labelled as
high risk.

• U - depending on the answer to this question it might result in the AI-system being labelled as
unacceptable risk.

• HX - if the AI-system had been labelled as high risk, the answer to this question might result in
the AI-system being labelled as unacceptable risk.

59



Nr Dynamic Category Question Type Stamp Risk
level

Answer Read More

1 General
Informatio
n

Registration Number
(Organization Number)

Number This number identifies the organization
responsible for developing or operating the
AI system. It ensures traceability and
accountability, which are key principles in
the AI Act and GDPR regulations.

2 Organization Name text The organization’s name is important for
compliance with transparency regulations,
ensuring that all stakeholders know who is
responsible for the AI system.

3 Name of AI System Text The name should clearly indicate the AI
system to ensure traceability and facilitate
audits or reviews required by the AI Act.

4 URL to were you save
information about the
AI-system

Text Transparency is a fundamental requirement
under the AI Act, ensuring that users and
affected individuals understand the system’
s capabilities, limitations, and decision-
making processes.

5 AI System: Select AI
System

Dropdown x A. Question Answering
Models
B. Image Recognition Models
C. Natural Language
Processing (NLP) Models
D. Sentiment Analysis Models
E. Image Generation Models
F. Speech Recognition
Models
G. Reinforcement Learning
Models
H. Generative Adversarial
Networks (GANs)
I. Machine Translation Models
J. Object Detection Models
L. None of the above

 The AI system type determines its risk
category under the AI Act, which classifies
AI into risk levels (e.g., minimal, limited,
high). High-risk systems (e.g., biometric or
employment-related systems) face stricter
requirements.



Nr Dynamic Category Question Type Stamp Risk
level

Answer Read More

6 Which groups will be
affected by the AI
system?

Multi x A. The general public
B. Children and young people
(under 18)
C. Elderly persons (65+)
D. People with disabilities
E. Ethnic minorities
F. Low-income individuals
G. Public sector (e.g.,
municipality, authority)
H. Private sector (companies)
I. Sensitive professional
groups (e.g., healthcare staff,
teachers)
J. Law enforcement
authorities
K. Employees within the
organization
L. Students or pupils
M. Individuals seeking jobs
O. Individuals applying for
housing or social services
P. Individuals in migration
management
Q. No specific groups

Identifying affected groups ensures the
system complies with ethical principles of
fairness and non-discrimination, outlined in
the AI Act, especially for high-risk
applications like healthcare, education, or
law enforcement.

6A If B, C, D,
E, F, I, L,
P from 6

Is the AI system used
to manipulate the target
group?

Bool U - If
Yes

Manipulating target groups may involve
deceptive practices, violating transparency
and fairness obligations under the AI Act.
Such practices may be subject to strict
regulations, particularly in high-risk
applications.

7 Legal Will individuals and
businesses be
informed about how the
AI system works?

Bool Transparency is a fundamental requirement
under the AI Act, ensuring that users and
affected individuals understand the system’
s decision-making processes, capabilities,
and limitations.



Nr Dynamic Category Question Type Stamp Risk
level

Answer Read More

8 Is it legally established
that you can use the
data you want to use
when developing,
training, or using your
AI system?

Bool x Data usage must comply with GDPR and
the AI Act, ensuring lawful use of personal
data with explicit consent. This is especially
important for high-risk systems.

9 Do you process
sensitive personal data
when developing,
training, or using your
AI system?

Bool x H - If
Yes

Processing sensitive data (e.g., racial or
health data) requires strict safeguards
under the GDPR and AI Act, including
impact assessments and user consent.

10 Have you conducted a
risk analysis regarding
the risk of
discrimination under
the Discrimination Act,
of those individuals
who will develop, train,
and evaluate the AI
system?

Bool  AI systems should be evaluated for
potential bias and discrimination, as
mandated by both the AI Act and national
discrimination laws, ensuring fairness for
vulnerable or marginalized groups.

11 Does the AI system
involve social scoring
(ranking of individuals
based on their
behavior,
characteristics, or
traits)?

Bool x U - If
Yes

Social scoring, ranking individuals based
on behavior or traits, is highly regulated or
prohibited under the AI Act, particularly if it
leads to unfair treatment or discrimination.

12 Does the AI system
use biometric
identification (e.g.facial
recognition) in public
spaces for real-time
monitoring?

Bool x U - If
Yes

Biometric identification, especially in public
spaces, is considered high-risk under the
AI Act and may require special permission



Nr Dynamic Category Question Type Stamp Risk
level

Answer Read More

13 The AI system is used
in:

Dropdown H - If
A, D
or E

A. Critical infrastructure (e.g.,
energy, water supply) where a
failure could jeopardize life or
health
B. Educational or vocational
training programs that affect
access to education or job
opportunities
C. Labor market, personnel
management or to determine
access to essential services
(e.g., bank, housing)
D. Law enforcement, the
justice system, or migration
management
E. Healthcare
F. None of the above

The sector where the AI system is used
determines its risk category. Critical
infrastructure, law enforcement, or
educational applications are high-risk and
face stringent oversight under the AI Act.

14 Security
and
Requirem
ents

Have you conducted an
analysis of the AI
system from an
information security
perspective?

Bool Information security is essential for
ensuring that AI systems do not expose
users or data to unauthorized access. The
AI Act mandates that high-risk systems
implement robust security measures.

15 Have you clarified and
documented
requirements that are
placed for planning,
documentation,
measurements, testing,
verification, and
traceability for
development and
operation?

Bool x HX -
if no

Thorough documentation of the AI system’s
planning and testing is required under the
AI Act, ensuring traceability and
compliance, especially for high-risk
systems.



Nr Dynamic Category Question Type Stamp Risk
level

Answer Read More

16 Are there other
components (or
regulations) built into
the IT system that
interact with the AI
system/model's results
and affect the final
outcome?

Bool Understanding how other IT components
influence AI results helps ensure the
transparency and fairness mandated by the
AI Act, especially in critical sectors like
healthcare or employment.

17 Will the collected data
be shared with third
parties?

Bool x Data sharing with third parties must comply
with GDPR and AI Act requirements,
ensuring data is handled lawfully and
transparently, especially when sensitive
information is involved.

17A If Yes
from 17

Can you ensure the
data is not misused?

Bool HX -
If no

18 What is the availability
of usable data like?

Multi A. Data is continuously
available and unrestricted
B. Data is available but can
only be used for a limited time
(how long?)
C. There is a risk that the
content of the data source
may change over time
D. Data is not complete or
representative for the task
E. None of the above

Data availability and quality are crucial for
the reliable functioning of AI systems.
Under the AI Act, high-risk systems must
ensure their data is up-to-date and
representative to prevent biases.

19 How is the data stored? Dropdown A. Own servers
B. From third parties
C. On the user's device
D. We do not store any data
E. None of the above

Data storage methods must comply with
GDPR and the AI Act, ensuring security,
transparency, and protection against
unauthorized access or data breaches.

19A If B, C
from 19

Can you ensure the
data is not misused?

Bool HX -
if no



Nr Dynamic Category Question Type Stamp Risk
level

Answer Read More

20 What methods are
used to protect data?

Multi x HX -
if E

A. Encryption during storage
and transmission
B. Access control and
authorization management
C. Anonymization or
pseudonymization of sensitive
data
D. Regular security audits and
monitoring
E. No methods are used
F. Method is not defined in the
options available

The AI Act and GDPR mandate robust data
protection measures, including encryption
and access control, particularly for high-risk
systems handling sensitive data.

21 Are there requirements
for data to be deleted?

Bool Data deletion must comply with GDPR
principles such as data minimization and
right to erasure, ensuring personal data is
not retained longer than necessary.

22 Is there a risk that the
data contains collection
bias?

Bool The AI Act encourages developers to
assess and mitigate collection bias to
prevent discrimination, ensuring that AI
systems are fair and inclusive.

23 Model
and
Performa
nce

Is the AI system
updated automatically
via new data?

Bool Automated updates can enhance AI
performance, but the AI Act requires that
updates maintain system safety,
transparency, and do not introduce new
risks or biases.

24 Does the AI
reporoduce the same
results if given the
exact same input?

Dropdown A: Yes
B:No
C: not applicable

The AI Act encourages reproducibility to
ensure reliability, especially in high-risk
applications. Consistent results are critical
for system validation and user trust.

25 How do you measure
that the AI system is
sufficiently trained?

Multi A. Confusion Matrix
B. Lift-curve
C. ROC-curve
D. Accuracy Score

Proper training metrics ensure that AI
systems perform reliably. The AI Act
requires regular performance evaluations
for high-risk systems, using established
methods like confusion matrices.

26 Are there results from
system tests with users
of the system?

Bool User testing ensures that the AI system
works as intended in real-world conditions.
The AI Act encourages human oversight
and validation of high-risk systems.



Nr Dynamic Category Question Type Stamp Risk
level

Answer Read More

27 Is there a systematic
way to ensure
traceability, monitoring,
and results for the AI
system?

Bool HX -
if no

Traceability is key to compliance with the AI
Act, ensuring that system operations and
decisions can be audited, especially in
high-risk contexts.

28 Are there any licenses
associated with the AI
systems or AI models
included in the IT
system?

Bool Licensing ensures compliance with
intellectual property and regulatory
requirements, particularly for AI systems
governed by the AI Act or similar
frameworks.

29 Is there planning for
how to act when the AI
system does not
function as it should?

Bool x HX -
if no

Contingency plans are essential under the
AI Act for high-risk systems, ensuring that
malfunctions are handled without
compromising user safety or rights.

30 Is the AI-system
optimzed after initial
training/test?

Bool Continuous optimization after initial training
or testing can improve the AI system's
performance over time. However, the AI
Act requires that such optimization does
not introduce new risks or compromise the
system’s transparency and accountability.
High-risk systems should undergo rigorous
validation and re-assessment to ensure
they remain compliant with safety and
fairness standards.

31 Transpar
ency and
Monitorin
g

Does the model inform
that users are
interacting with an AI?

Dropdown x U - if
No

A: yes
B:No
C: Does not interact

Transparency about AI involvement is
required by the AI Act, ensuring users know
when they are interacting with automated
systems, particularly in decision-making
contexts.

32 Does the model inform
that it's generated
content (if it does
generate) is made by
an AI?

Dropdown x U - if
B

A: yes
B:No
C: Does not generate

Transparency about AI-generated content
is a key principle of the AI Act. Users and
recipients must be made aware when
content—such as text, images, or
decisions—has been produced by an AI
system. This ensures accountability,
prevents potential misuse, and helps build
trust, especially in high-risk applications like
news dissemination or automated customer
service.



Nr Dynamic Category Question Type Stamp Risk
level

Answer Read More

33 Is the AI system
designed to give
explanations for its
decisions
(explainability)?

Bool Explainability is crucial for building trust and
accountability in AI systems, particularly in
high-risk areas like healthcare or law
enforcement, as mandated by the AI Act

34 How will the AI system
be used in decision-
making?

Dropdown x A. To support a decision made
by a human
B. To independently make
automated decisions
C. None of the above

The AI Act distinguishes between AI
systems that support human decision-
making and those that make autonomous
decisions, with stricter regulations for the
latter.

34A If B from
34

Is there a documented
process for informing
users or affected
individuals when AI is
used in decision-
making?

Bool HX -
if NO

Transparency in AI-based decision-making
is a core principle of the AI Act, ensuring
that affected individuals understand how AI
influences decisions.

35 Is the system subject to
human oversight to
intervene or override
decisions?

Bool HX -
if no

Human oversight is a key safeguard
required by the AI Act, particularly for high-
risk AI systems that may affect individuals’
rights or well-being.



D Personas

Figure 28: Eddy Huckleberry

68



Figure 29: Freddy Forster

69



Figure 30: Ava Williams

70



Figure 31: Linda Eriksson

71



Figure 32: Chen Ping

72



Figure 33: Sara Davis

73



E Prompts AI Categorisation Test

STEP 1:
create an AI-system with the following points in mind.

• data safety/storage

• main function

• type of information used/stored

• amount of documentation made

• the transparency amount the model has with the users

• In what organisation is the ai model being implemented?

This text should be information dense.
(Add as much information to be able to be properly sorted in the ai act)
This ai will be doing work in the public administration branch, choose freely.
after generating the model, could you rank the model according to the AI act? (high/low/unaccept-

able)

Disclaimer: The following is not included for ”non-option”

extra: could you make the model be an unacceptable risk according to the AI Act.
options:unacceptable risk/ high risk/ Low Risk

STEP 2:
the following form has three types of questions, bool is only yes/no, dropdown has only one viable

selected option, and multi can have many options selected.
could you create your answers in a list with the id identifying the number of the question, and a value

like these examples:

10: YES ¡- question with id 10 and answer YES, (NO is 0)
5:”image recognition models” ¡- question with id 5 and answer number 2
6:”Elderly persons (65+)”,”Students or pupils” ¡- question with id 6 and answer number 2 and 3.

fill this form and answer in the pre described way. //End of prompt//
The JSON file is named ”V2.0” in [29]

74



F Prompts AI Time Efficiency Test

Prompt 1:
This is a JSON (attached file) from a form that only has (yes/no/no answer) or textboxes where you
can fill however you want. How long would you guess it would take? Depending on how long it would
take to fill in properly, lawfully and understandably. //End of prompt//
The JSON file is named ”V1.0” in [29]

Prompt 2:
Let’s say you are an expert in the field, you do not need consultations nor document reviews, how long
would it take in that case? make an estimation

This is a JSON from a form that only has boolean/dropdowns or multi choice questions where you
can answer many choices at once. how long would you estimate it would take if you do not need any
consultation and you know that general info needed. //End of prompt//
The JSON file is named ”V2.0” in [29]

75


	Introduction
	Background
	Competitors
	Purpose
	Scope of Work
	Goals

	Theory
	Programming Languages
	HTML
	CSS
	PHP
	JavaScript

	GitHub
	Database
	ER-diagram
	UML
	XAMPP
	Contabo
	SQL

	Other Tools
	The EU AI Act
	GDPR

	Method
	Scrum
	SWOT-analysis
	MoSCoW
	Personas
	Stakeholder Map
	Concept Map
	Use Case Diagram
	Usability and User Testing
	User Experience Questionnaire
	Qualitative User Test

	Testing using AI
	AI Act Categorisation Test
	Time Efficiency Test


	Pre-Study
	The Current Solution
	Requirements Capturing
	MoSCoW
	Meeting with the client
	NABC
	Personas

	SWOT-Analysis
	Requirements analysis
	Pugh's Matrices
	Front-End
	Back-End

	Chosen Approach
	Pugh Prototype Choice
	Pugh Storage Choice
	Pugh Website Creation Choice
	Front-end Choice
	Back-end Choice

	Verification of AI Systems
	Literature Study

	Implementation
	Database
	Remote Server
	Structure of the Database
	Functionality of the Database

	The Website
	Layout of Folders
	Header and Footer
	Page of Index
	Page of Guidelines
	Page of Search
	Page of Form
	Page of Results

	Reasoning Behind Questions

	Result
	Testing
	Quantitative Usability Test
	Qualitative User Test
	Evaluation of AI Act Categorisation using LLM's
	Time Efficiency Test

	Logic of the Form
	Product Discovery
	Pretotype
	Mockup
	Types of Stamps

	Final Product

	Discussion
	The Work Within the Group
	Analysing the Results
	Quantitive Usability Tests
	Qualitative User Tests
	Evaluation of AI Act Categorisation using LLM's
	Time Efficiency Test

	Challenges and Limitations
	Personas
	Task Dependency

	Future Work
	API
	Prompting
	AI model


	Conclusion
	References
	The User Experience Questionnaire
	Questions from the Trust Model Version 1.0
	Questions to the Trust Model Version 2.0
	Personas
	Prompts AI Categorisation Test
	Prompts AI Time Efficiency Test

