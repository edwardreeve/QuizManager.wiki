Trello card with working and plans here;

![Model Trello](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/DataModelTrello.png)

While reading through the project brief, I was unclear about the following;

> 1. From the brief; "Add and delete questions at any point in the numerical sequence of a quiz (which may cause the questions to be re-numbered)"

> so presumably each question could have a 'delete' button next to it, and the page then reloads with all the questions in the new order with appropriate indexing. But when it says *'Add*, it seems silly to have to had an 'add here' button next to each item? Perhaps a general Add button, and the ability to re-order the list as required? If reordering is required/intended, then they'll need to be stored with order info

> Or when adding, specify the index you're adding to?

> If the order is important, it'll need to be stored in the DB as a separate property, presumably... can't imagine EF does any ordering, but will check

Until implementing this feature, I'm not 100% sure how I'll approach this, but assuming I'll want to add and preserve ordering to a Quiz's questions (it doesn't stipulate the same requirement for answers), then each question will need an additional property to record this. Their IDs will be set by the DB and won't change, so can't be used for ordering purposes. 

> 2. The brief doesn't mention anything about marking or showing answers as true or false. This is presumably useful? If so, maybe in line with the Restricted/View/Edit model? i.e. Restricted can't see the answers anyway; View can see them but can't do anything with at all (e.g see if they're true/false), whereas Edit can create/edit them, so will presumably be able to mark them as true/false and see which is currently set

Again, not 100% what I'll do about this yet, but will add a true/false property to the Answer class to facilitate it. 

**Intended Database Models**

![DB Models](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/DBModels.png)

[PREVIOUS](https://github.com/makersacademy/Edward-Reeve-SP/wiki/Day-1-Tuesday-26th-May) | [NEXT](https://github.com/makersacademy/Edward-Reeve-SP/wiki/User-Stories)