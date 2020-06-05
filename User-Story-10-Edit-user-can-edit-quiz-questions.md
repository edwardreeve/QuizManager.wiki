### TAKE AND ADD SCREENSHOTS

* Running into problems trying to create a question and answers in one go. A form can’t validate child properties by default, it seems, and any round trip to the controller means that related info, such as QuizID, which I’d originally passed into the view using TempDate, are no longer persisted. I feel like it’ll become a recursive nightmare if I have to make that round trip each time, so will see if I can use Javascript to validate the AnswerOptions section of the form before it’s submitted.

* Okay, I’m getting nervous about time here, and it looks like any javascript is complicated by the fact that I’ll have a variable number of answeroption fields and so on. I don’t like this, but I think I’m going to redirect the `AddQuestion` button to the `Edit` action in the `Questions` controller, and create a new question object to feed into it. This is bad for a few reasons;
  * Breaking MVC convention  
  * It means creating an object that may not be saved by the user. That means I’ll have to be able to delete it if the user clicks ‘Cancel’ instead of ‘Save’ when the time comes, but I’ll also need to look into what happens if a user navigates away from the page or their session times out, etc.   
  * Eurgh, the more I think about it the worse that option seems. Will spend a bit longer looking at the JS.   

* Found an article which pointed me towards custom validation attributes, so going to give those a whirl.

* Woohoo, these are great - have removed the validation method in favour of custom validation attributes, which work great on the ‘Edit’ action. Now to see if they also work on Create

* Almost - I’m getting validation, but it’s not pulling the custom messages through yet, just a generic one about fields being required

* I just wasn’t binding the AnswerOptions from the form submission, but once that was in place the validation is working as intended. Happy with that! It also sorts out a few issues I was expecting to have to tackle, about what might happen if a user navigated away from a change having already saved something. Now, because all of the validation is happening before the controller gets its hands on the data, it can only get saved by a positive User action; if they navigate away, nothing will be saved.

* Ran into some minor issues where the QuizId wasn’t persisting, but it’s because I didn’t realise that TempData marked values for deletion once read. Found the `Peek` method which sorted this out. 

* This became horrible, and time is getting very tight. I wasn’t able to get extra answer fields added using Javascript, or at least I was, but they don’t persist between refreshes. I was going down the rabbit hole, so instead I’ve started the Create view off with 5 blank answers, and changed the validation rules to require at least 3 completed answers. Any blank answers will be deleted on save. Same behaviour is true for editing existing ones, too. Bodgy and hacky, but I need to move on!

[PREVIOUS](https://github.com/makersacademy/Edward-Reeve-SP/wiki/User-Story-9-Edit-user-can-cascade-delete-Quizzes) | [NEXT]