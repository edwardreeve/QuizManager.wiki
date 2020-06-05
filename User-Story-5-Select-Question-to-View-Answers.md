In approaching this story, and all stories which include restricting actions based on user role, I've been making sure to not only update the UI to remove any links, but also update the code to actively restrict actions based on role. This should stop people 'accidentally' doing unauthorised things by visiting a specific link/action manually, based on pattern matching or their knowledge of MVC conventions.

All UI changes are handled using server side code, rather than by hiding or disabling buttons, to ensure the final HTML served to the user doesn't have any 'clues' of functionality that they're not supposed to see.

![User Story 5](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/UserStory5Trello.png)

![User Story 5 Program code](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/UserStory5TrelloDetails.png)

[PREVIOUS](https://github.com/makersacademy/Edward-Reeve-SP/wiki/User-Story-4-Edit-User-can-edit-a-quiz's-questions) | [NEXT](https://github.com/makersacademy/Edward-Reeve-SP/wiki/Daily-Retro,-Day-3)