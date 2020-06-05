### Day 1

**Tooling / Admin - Metro Retro**  
I used Metro Retro as the planning tool. It's extremely flexible, allowing users to create their own 'boards' in whatever layout they choose, and acts as a huge whiteboard where you can stick as many virtual post-its as you like, annotating them with emojis etc

**Tooling / Admin - Trello**  
In addition to Metro Retro, I wanted a tool which easily provided more control over tasks, and the ability to lay them out in a clear and logical manager. Trello serves that purpose, using a List/Card structure that can clearly map to a workflow, with cards able to contain checklists and so on, for tracking tasks in a more granular way.

**Admin**  
To ensure I keep on top of the documentation side of the project, I'll add two daily calendar reminders in my Google Calendar. The first will be a 15 minute period before lunch, to see if there's anything from that morning I neglected to document, and the second will be a 30 minute end of day recap, in which to record a mini-retro as well as catching anything I missed in the afternoon. This should serve to not only ensure documentation is up to scratch, but give me space to check how progress is coming along and readjust my approach and/or priorities as required.

**Language - C#**   
The language I want to use is C#. I've worked almost exclusively in C# during my placement, since working with Ruby, Javascript and C# during the initial 3 month course at Makers Academy. I feel that my familiarity with the language will speed up development, and given the short length of the project, this seems crucial

**Framework - .NET Core 3.1**  
Working with C#, I'll use the .NET Core 3.1 framework. This provides cross-platform support, and has many infrastructure platform options, not least Azure. It plays nicely in containerised services with tools like Docker and Kubernetes, and due to its cross-platform nature is a good choice for a distributed environment. The project brief outlined that the actual taking of quizzes will be managed by another service, so this fits well.

**Tooling / Admin - Draw.IO, GSuite**  
For the rest of the planning, which will be more to do with the technical aspects of the application, I'll use a mix of Draw.IO and Google Suite apps. I've used both of these tools a fair amount in my placement job, and they cover most kind of document creation, from text to detailed diagrams.

**Tooling - Visual Studio 2019**  
I'll use Visual Studio 2019 as my IDE for this project. It's what I use as my principal IDE during my placement, so doesn't require any additional learning to use. I may also use Visual Studio code to supplement it for certain tasks, as it's more lightweight and has a very wide array of extensions that can make some tasks quicker.

**Application - MVC**  
To improve the speed of development, I'll create a standard .NET Core MVC application. There are scaffold/templating options which make it very quick to build up the bones of the main application, especially within Visual Studio

**Styling - Bootstrap**    
I'll use Bootstrap for the styling of the application; it's a widely adopted, easy to use framework, and is included in scaffolded MVC applications by default

**Tooling - Identity Framework**  
As the project requires that the app supports users with varying permissions, I'll include the Identity framework when creating the MVC app. This provides a fully-featured user management platform, which will actually provide more functionality than is required by the project outline, however it's possible to disable things as required while still retaining the robust framework. This means that in future if the app's user functionality were to be expanded, it could be done quickly and easily.

**Tooling - Database Management**   
The Identity Framework makes use of Entity Framework core by default, an ORM (Object relational mapper) that provides an easy to use interface between the code and the database. By default I believe it uses a SQL Server / Local DB, but allows connections to be made to a number of DB types and providers. For the purposes of the project, which doesn't require the app to be fully hosted, I'll try use a LocalDB, so that whoever runs the application has a locally stored DB or DB file. This would be easily swapped out in production for a properly hosted independent database.

### DAY 2

**Working Practices**   
Before starting a task, I'll estimate how much time needs to be spent on it, given the other tasks lined up for the day. At the end of that time I'll either move on, or identify blockers and timebox their completion.

**Tooling - Testing Framework**   
Again, due to familiarity from my placement job, I'll use NUnit and Fluent Assertions for testing my code. Fluent Assertions will allow me to write code in more easily legible syntax, while NUnit is a widely used testing framework.

**Tooling - Testing Framework**  
Led by the Microsoft / Entity Framework documentation, I decided to use an in-memory SQLite database for my test. As another relational database type, it would closely mirror the functionality of SQL Server, the DB type I was using for the main application. Having it run in memory means an instance of the database can be spun up, configured and then disposed of by every test that needs it.

**Working Practices**   
'Program Code and Testing' will comprise the bulk of the project, fingers crossed. As such, I will try to use Trello to break User Stories and Project Tasks down into their component parts, or 'Tickets', and keep track of them in separate Trello Lists. This will allow me to clearly scope out what is involved in each piece of functionality, feature or testing, and work through each identified task sequentially.

###  DAY 3

**Working Practices**
Clarifying the decision made yesterday; I'll use Trello to track the coding and testing work. There'll be one list per previously defined user story, with the option to add more as required. Each list will contain one card per task, and each task will have acceptance criteria I'll define during planning.

**Working Practices - Testing**  
The bulk of my testing will be manual, and comprise of satisfying Acceptance Criteria on tickets, with some end to end and exploratory testing thrown in. Automatic / Code tests will only be written when the code complexity demands it.

PREVIOUS | NEXT