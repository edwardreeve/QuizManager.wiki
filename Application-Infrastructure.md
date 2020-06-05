Approach as follows;

![App Infra Trello Card](https://github.com/makersacademy/Edward-Reeve-SP/blob/master/WikiImages/ApplicationInfraTrello.png)

### Create Application with Identity Framework   

* Eugh. Awful start to the day. Spent two hours going back and forth trying to get the scaffolding of Controllers etc in the right order, along with Database migrations, etc etc, to get the first part of the infrastructure in place. I ended up doing some testing in a temporary repo and then completely resetting my Master Git branch, as it was a mess of reverting and nonsense, which wasn't useful for me or anyone else. I've now successfully got the following;

  * Scaffolded MVC App with Identity Framework for Individual User authentication
  * Quiz, Question and AnswerOption classes, view, controllers and associated DB tables
  * EF Migrations to build up Database as required. 

This was completed by updating the database once the initial app was successfully scaffolded, to create all relevant Identity tables. After creating the Model classes, I scaffolded controllers + views for them which updated the DBcontext, allowing me to add a further migration. Applying this to the DB added more tables for each model. Breaking for lunch now, but next on the list is to add the User table, and create some seeding data to work with. That should be it for the infrastructure setup for now.

* I will scaffold all of the Identity framework's Razor views into my project. This will allow me to edit them as required, and 'disable' any pages/actions that I don't want present in my project. 

### Creating Database Model classes

* When adding the DB model classes, I realised that my user class would need to inherit from the Identity User class. That class has its own `.email` , `.UserName` and `.Id` properties, so I don't need to add any to my class. The only fields not inherited from the Base class are `.FirstName` and `.LastName`, so I still implemented those on my model.

* Also realised that as the Identity user class is called User, I need to rename my model class. Convention is the name of the application followed by `User`, so going with `QuizManagerUser`.

### Controllers and Views

* I've stubbed out Controllers and CRUD views for each of my 4 models, although may not end up using all of them. I thought it would be easiest to use the MVC framework to facilitate the bare bones of the app where possible, in order to save time. If anything proves particularly difficult and blocks me for any length of time, I can at least fall back on the default. 

### Seed Data

* Okay, I've now got a nice set up for this. There's a class with settable constants to seed the database with as many Quiz, Question per Quiz, and Answer per Question values as necessary, correctly setting the appropriate number of correct answers etc. BUT... I've spent far too long doing it, when it would have been much simpler to chuck some arbitrary data in there. I was aiming for best practice, but think I should definitely compromise on this approach going forward if I'm to finish the project. It's near the end of day 2 and I've not yet coded and application logic at all. Need to get a move on!

With that said, I felt like all of the DB calls I was making in the seeding class should have been carried out Asynchronously, to ensure items were created before creating others that depended on them. I was running into problems as the documentation I was reading online suggested adding this type of behavior to the `Program.Main()` method, which is `static void`, and I kept getting errors trying to get it to work if calling an Async task. I ended up doing all the seeding in static methods, which has seemed to work fine, and I've spent too long on it already to try unpick whether I should have gone another route. However, I now need to seed users and roles to the database, so will try find a way to do that asynchronously.

### Create Roles  

* Hmmm. Have added what I thought was some straightforward config to the `startup.cs` class, to enable IdentityRoles and then call an Async Task to seed them when configuring the app. Getting all sorts of errors, which may be to do with having a mix of `IdentityUser` and `QuizManagerUser` in use. Not 100% sure the additional user class was necessary, and I may have just misunderstood how Identity is intended to work. I can certainly call the Identity `User` from code. But hey, let's see.

* Okay, sorted. I'd registered the Identity service using my `QuizManagerUser` class, but the `_LoginPartial.cshtml` view was trying to inject a SignIn and User manager that used the default `IdentityUser` class. Will probably run into this kind of thing alot :-/

### Seed Users

* Sigh. So the method works fine; my database now has 3 new users, each with the correct roles. But they're not logging in, and I'm getting default validation errors alerting me to an invalid login attempt. This is all internal to the Identity Framework. I suspect another mismatch between `IdentityUser` and `QuizManagerUser` somewhere, so will debug and see if I can spot what's going on. 

* Oh, lol. The default customer creation in Identity takes prompts for an email, and then set it as the email _and_ as the username. In my seeding users class, I'd given users different e-mail and usernames, and the login form was prompting for (and validating) email addresses, even though behind the scenes it was actually looking for Username. Ha. I prefer using a distinct username for testing purposes ("Edit", "Restricted" etc), so will see if it's easy to change it to that for now. Will need to re-wire the view validation and code. Long term it'd be nice to login with _either_ username _or_ email.

* Really showering myself with glory here. So I first needed to scaffold all of the Identity Razor pages again. I'd last done this in the test repo I started from scratch when I was having trouble getting started, and when I was ready to come back to the main repo I forgot to do it again. Just re-adding them all - hopefully won't cause any issues. 

* Okay, so I did have to rename loads of Razor views and code behind files to reference my new `QuizManagerUser` class, so a bit more time spent doing that. Still thinking I could have just foregone the class entirely, but hey. I've rejigged some of the login and registration logic, but there are still some kinks. I'll leave it for now as the things that aren't working correctly (e.g. First and Last name showing up when a logged in user views their profile) isn't technically necessary for this project, and I'm a bit behind where I'd like to be so may not include them at all. BUT, all infra is now done :-)

[PREVIOUS](https://github.com/makersacademy/Edward-Reeve-SP/wiki/Day-2-Wednesday-27th-May) | [NEXT](https://github.com/makersacademy/Edward-Reeve-SP/wiki/Program-Code-and-Testing,-Day-2)