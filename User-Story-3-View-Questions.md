![Story 3](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/UserStory3Trello.png)

![User Story 3 Program Code](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/UserStory3ProgramCode.png)

![User Story 3 code](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/UserStory3UX.png)

Having spent a couple of hours getting these tests sorted, I think it may have been a waste of time unfortunately. There is no specific logic in the code I've written which doesn't just leverage the Entity Framework supported Linq queries. So while these tests are working and provide coverage and documentation of the controller's intended function, I'm really just testing the EF does what it's supposed to do.

It's the same situation as the role restriction stuff - really, all I'd be doing is checking that Identity Framework is behaving as it's supposed to.

As such, due to time constraints, I'll stop writing tests unless I'm doing anything more complicated in any of my MVC action methods. My work tickets will all be written with Acceptance Criteria which will act as QA / User testing, so I'll potentially tabulate these results

_**Decision** The bulk of my testing will be manual, and comprise of satisfying  Acceptance Criteria on tickets, with some end to end and exploratory testing thrown in. Automatic / Code tests will only be written when the code complexity demands it._ 

![User Story 3 Tests](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/UserStory3Tests.png)



[PREVIOUS](https://github.com/makersacademy/Edward-Reeve-SP/wiki/User-Story-2-Scrolling-Enabled) | [NEXT](https://github.com/makersacademy/Edward-Reeve-SP/wiki/User-Story-4-Edit-User-can-edit-a-quiz's-questions)