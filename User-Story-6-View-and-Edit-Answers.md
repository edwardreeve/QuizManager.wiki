![User Story 6](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/US6Trello.png)

* So I've created an Questions / Edit view which shows me all current answers, along with their True/False status, and has the question and answer texts all appear as text fields you can edit. I'm trying to use a Radio button to reflect the true/false status, so that at any time, only one of the answers can be marked as true. 

* My first attempt at changing the 'true' answer has instead created exact duplicates of each answer and added them to the question, doubling the number of answers.

As well as being wrong, this highlights that I'll need to add validation somewhere along the line so that Questions can only have 3-5 answers, which isn't currently the case. 

* Okay, so debugging that Edit method showed that while I was correctly binding the answer text to the correct `AnswerOption` when sending the data back via the form, the `QuestionId` and `AnswerOptionId` were both null/0. I'd neglected to include those properties as hidden inputs in the section of the form returning the `AnswerOption` details, so the DB/EF was treating them as brand new answers and saving them against this question, alongside the 'old' ones. 

* Just spent an AGE trying to get the True / False thing working, so that when viewing a question's answers, only one of them could be selected at a time _and_ you could change which answer was marked as true. The natural choice for this is a radio button, but I was running into loads of issues; radio buttons can't represent booleans, so it wouldn't bind to the `Correct` property of the `AnswerOption`. Forms only return key value pairs, and there was no non-hacky way to get the ID of the selected radio button back, in order to  do more code shenanigans on it to re-set the 'correct' answer. Dunno if that makes sense, I'm a bit frazzled. Anyway, I decided to use checkboxes instead, which can bind to the Model property of `Question.AnswerOptions[x].Correct` with no issues. BUT, they are multi-select by default, so I needed to use JS to only let one be ticked at a time. Off to stack overflow, and after many, many failed attempts, I realised that despite creating a working script and HTML combination probably loads of times, I'd never included JQuery, because I assumed it was included in Bootstrap. Maybe it is. But not the version I needed. Including it finally did the trick. Sheesh.

* While troubleshooting, I was getting annoyed that on a form like this;

![Form Example](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/formExample.png)

It was tabbing from the text field to the checkbox field, before moving to the next row and tabbing into the next text field. That was counter-intuitive for me, as I like to tab through form text fields quickly when inputting or amending data, and as a user, it's more likely that I'd be changing the answer text than whether the answer was correct or not. 

When looking for solutions, I saw an article making the good point that often, forms _skip_ radio buttons and checkboxes by default instead, and that this is bad from an accessibility point of view, where e.g. people who struggle to use a mouse may rely on Tabbing to access all available fields in a form. As such, it seems best to leave this behaviour untouched. 

* Now trying to validate the Question model so that it can only be saved with 3-5 `AnswerOptions`. The Data annotation namespace provides a few options for this, but unfortunately the only one that can limit the length of a collection is for Arrays, which don't work as navigation properties for Entity Framework model objects. I think I'll need to find a way to validate with the code and have the message returned to the user, hopefully in the same way as other validation messages are. 

* Sorted. You can add validation logic and then add custom error messages to the model, making it invalid. An html helper tag in the view displays the text of the error wherever needed. 

* Was concerned about security, SQL injection and the like, but apparently EF and Linq already check for that, which is nice. 

* Trying to use the `ValidationMessageFor` method, which should validate properties with data annotations, and am pointing it at the `AnswerOptions` for a question being edited, but it's acting hinky and displaying by default when loading a question, even though the answer options are all present and correct. Finding it hard to debug, so will try using the other slightly hackier method of defining my own validation logic, as done above when checking how many answers are being saved. 

Ended up adding a separate method to validate against all answer option requirements, and using it on every controller action that leads to a `Question` with `AnswerOptions` being saved

* Ran into some trouble trying to get it to forbid adding another answer if there were already 5+ present. Have defined a standalone controller action of `AddAnswerOption`, where it will check if the `Question` already has 5+  answers, and will invalidate the model with an error if so, before redirecting back to the `Edit` view. Unfortunately the model state doesn’t persist between calls, I found out after much trial and error, and using TempData to pass state wasn’t working. Stack overflow to the rescue, as there were a few services and configuration settings I needed to set up in the `Startup` class to ensure I had a working in-memory cache I could use to store TempData. 


[PREVIOUS](https://github.com/makersacademy/Edward-Reeve-SP/wiki/Program-Code-and-Testing,-Day-4) | [NEXT](https://github.com/makersacademy/Edward-Reeve-SP/wiki/User-Story-7-Edit-User-can-create-quiz)

