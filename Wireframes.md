**Questions**  
1. Brief says Questions should have between 3 and 5 answers, but doesn't say anything about max/min questions per Quiz. Do anything about this? Think it'd make sense to let people create quizzes with no questions to come back to later, but then why not do so for Questions, too? Maybe just set an arbitrary minimum? Unsure. 

1. Don't know whether clicking a question (for authorized users) should load a separate page with the Q and Answers, or perhaps open an accordian section of a card to display them? Second option would possibly be nicer UX, but would mean loading all answers along with each question, so more DB intensive. Don't know whether to worry about DB stuff given the tiny amount of data involved at this stage. Even if in widespread use, the data is simple and queries uncomplicated, so probably not a concern. 

**Assumptions / Ideas**  
1. It seems like it'd be bad UX to have people click through three layers of page to see a quiz, then a question, then the answers. I don't know the behaviour of EF Core when using a code-first approach, which is what I'd like to try, and involves defining data models as classes and letting EF create the associated Database tables. It presumably links associated classes with Foreign Keys automatically, but I don't know if fetching an object from the DB will automatically fetch it's associated/children items. Will test, but may need to adjust the models to include ViewModels, one for the Quiz (containing a list of Question View Models), and one for the Question (containing a list of answers). This would enable me to display - potentially - all three layers on the same page, by using both view models. Concerns would be around DB access, if loading the Quiz Index could potentially request every single quiz and child object from the DB, but as per Question 2 above, I'm not sure if this is an issue. Could look to Lazy loading, in memory caching etc to mitigate this, but perhaps that'd be for a further iteration of the project. _This may all be completely irrelevant - will see what the EF behaviour is and whether it can be tweeked if necessary._

1. In line with the above, it would be preferable, however it's done, to view a _Quiz + Questions + Answers_ as one item that can be edited as such, with granular control over each accessible property of the item, including its answer options. 

1. Also, not that familiar with partial views, other than those used for layout etc, but maybe have partial views for e.g. question creation/editing, which then get loaded into the quiz details view as needed?

### LOGIN

![Login View](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/Wireframes/Login.png)

### QUIZZES INDEX (Restricted and View Users)

![Quizzes Index View (Non-Edit users)](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/Wireframes/QuizzesIndex.png)

### QUIZZES INDEX (Edit Users)

![Quizzes Index View (Edit User)](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/Wireframes/QuizzesIndexEditUser.png)

### QUIZ DETAILS 

![Quiz Details View (non-Edit Users)](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/Wireframes/QuizVMDetails.png)

### QUIZ DETAILS (Edit Users)

![Quiz Details View (Edit Users)](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/Wireframes/QuizVMDetailsEditUsers.png)

### QUESTION DETAILS 

![Question Details View](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/Wireframes/QuestionVMDetails.png)

### QUESTION EDIT  

![Question Edit View](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/Wireframes/QuestionVMEditEditUsers.png)

[PREVIOUS](https://github.com/makersacademy/Edward-Reeve-SP/wiki/User-Stories) | [NEXT](https://github.com/makersacademy/Edward-Reeve-SP/wiki/Daily-Retro,-Day-1)