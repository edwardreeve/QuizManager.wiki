![User Story 9](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/US9Trello.png)

* This currently works using the MVC default views/actions, but I’d prefer users to be shown a pop-up asking them to confirm deletion, rather than be taken to a new page and back. I hope this should be straightforward, as Bootstrap has modals you can trigger really easily. Can’t remember if they require and additional JS, but if they do, I don’t think it’ll be complex

* At present, the MVC model has scaffolded a `Delete` action and a `DeleteConfirmed` action for each model. First attempt at implementing the modal, which did require a little JS, rerouted to the first one. Think I can just remove one of the actions as the confirmation is now handled by the UI, and handle any necessary validation deletion etc in the remaining Delete action

* Hmm. I got rid of one of the actions and for the remaining one I set it to Post, as best practise for CRUD is that deletion shouldn’t be made with a get request. Seems like my modal is sending a get. Maybe have to involve a form or something? Will have a play around. 

* Don’t think this as straightforward as I’d hoped. I tried using a form, but this won’t work without using an AJAX query, if the form is in a modal. I could also just post directly to the endpoint with an ajax query presumably, but would then have to parse the response and use conditional logic etc to decide what happens to the modal and what’s displayed to the customer. At least, that’s my understanding. All of this would only serve to stop the screen view changing for the user, but it wouldn’t actually save any clicks. Think I’ll add this to my ‘nice to have’ list and stick with the default MVC behaviour for now so as not to waste time. 

[PREVIOUS](https://github.com/makersacademy/Edward-Reeve-SP/wiki/Program-Code-and-Testing,-Day-5) | [NEXT](https://github.com/makersacademy/Edward-Reeve-SP/wiki/User-Story-10-Edit-user-can-edit-quiz-questions)


