Upon receiving the full brief for the Quiz Manager project, I first wanted to plan out the following week in order to have a structure to follow.

* _**Decision** I'll Metro Retro as the planning tool. It's extremely flexible, allowing users to create their own 'boards' in whatever layout they choose, and acts as a huge whiteboard where you can stick as many virtual post-its as you like, annotating them with emojis etc_

Here's the initial plan;

![Main Sprint Plan](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/MetroRetroSprintPlan1.png)

Having started with a general ToDo section, I split the project into 5 high level stages, then added post-its for the main steps that would comprise each. These were then copied across to days, so I could loosely plan which bits of the work I should be concentrating on at any particular time;

![Sprint Plan To Do](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/SprintPlanToDo.png)

***
![Sprint Plan Day View](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/SprintPlanDays1-2.png)

Once the plan was roughly in place, I started working through the tasks in order. 

* _**Decision** In addition to Metro Retro, I wanted a tool which easily provided more control over tasks, and the ability to lay them out in a clear and logical manager. Trello serves that purpose, using a List/Card structure that can clearly map to a workflow, with cards able to contain checklists and so on, for tracking tasks in a more granular way._ 

To track each task as I was working on it, I created a Trello board with some basic workflow columns and created a new card for each task;

![Trello Overview](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/TrelloFirstView.png)

Information about the work needed for each task was added to their card;

![Sprint Plan Trello Card](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/CreateSprintPlanTrello.png)

For the admin of logging project work and documenting decisions, I thought it best to play it by ear, and hopefully manage to record things as I went. However, so as not to let it fall by the wayside, I wanted to remind myself to check for any outstanding things I should be recording, twice daily. 

* _**Decision** To ensure I keep on top of the documentation side of the project, I'll add two daily calendar reminders in my Google Calendar. The first will be a 15 minute period before lunch, to see if there's anything from that morning I neglected to document, and the second will be a 30 minute end of day recap, in which to record a mini-retro as well as catching anything I missed in the afternoon. This should serve to not only ensure documentation is up to scratch, but give me space to check how progress is coming along and readjust my approach and/or priorities as required._

For the application itself, I made the following decisions about the infrastructure I intended to use;

* _**Decision** The language I want to use is C#. I've worked almost exclusively in C# during my placement, since working with Ruby, Javascript and C# during the initial 3 month course at Makers Academy. I feel that my familiarity with the language will speed up development, and given the short length of the project, this seems crucial_

* _**Decision** Working with C#, I'll use the .NET Core 3.1 framework. This provides cross-platform support, and has many infrastructure platform options, not least Azure. It plays nicely in containerised services with tools like Docker and Kubernetes, and due to its cross-platform nature is a good choice for a distributed environment. The project brief outlined that the actual taking of quizzes will be managed by another service, so this fits well._  

* _**Decision** For the rest of the planning, which will be more to do with the technical aspects of the application, I'll use a mix of Draw.IO and Google Suite apps. I've used both of these tools a fair amount in my placement job, and they cover most kind of document creation, from text to detailed diagrams._ 

* _**Decision** I'll use Visual Studio 2019 as my IDE for this project. It's what I use as my principal IDE during my placement, so doesn't require any additional learning to use. I may also use Visual Studio code to supplement it for certain tasks, as it's more lightweight and has a very wide array of extensions that can make some tasks quicker._ 

* _**Decision** To improve the speed of development, I'll create a standard .NET Core MVC application. There are scaffold/templating options which make it very quick to build up the bones of the main application, especially within Visual Studio_

* _**Decision** I'll use Bootstrap for the styling of the application; it's a widely adopted, easy to use framework, and is included in scaffolded MVC applications by default_

* _**Decision** As the project requires that the app supports users with varying permissions, I'll include the Identity framework when creating the MVC app. This provides a fully-featured user management platform, which will actually provide more functionality than is required by the project outline, however it's possible to disable things as required while still retaining the robust framework. This means that in future if the app's user functionality were to be expanded, it could be done quickly and easily._  

* _**Decision** The Identity Framework makes use of Entity Framework core by default, an ORM (Object relational mapper) that provides an easy to use interface between the code and the database. By default I believe it uses a SQL Server / Local DB, but allows connections to be made to a number of DB types and providers. For the purposes of the project, which doesn't require the app to be fully hosted, I'll try use a LocalDB, so that whoever runs the application has a locally stored DB or DB file. This would be easily swapped out in production for a properly hosted independent database._  

[PREVIOUS](https://github.com/makersacademy/Edward-Reeve-SP/wiki/Development-Diary) | [NEXT](https://github.com/makersacademy/Edward-Reeve-SP/wiki/Data-Models)