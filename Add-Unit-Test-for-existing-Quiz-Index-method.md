[The Microsoft / Entity Framework documentation](https://docs.microsoft.com/en-us/ef/core/miscellaneous/testing/) suggests three approaches for testing applications that make use of a database. 

>* Running queries and updates against the same database system used in production.
>* Running queries and updates against some other easier to manage database system.
>* Using test doubles or some other mechanism to avoid using a database at all.

The encouraged pattern in my placement job is to define clear unit tests, in favour of complicated integration tests, which can be expensive to maintain and run, relative to the benefit they provide. Clearly defined unit tests with high code coverage provide a better balance, with high value and ease of maintenance. Unit tests rely on mocking out any dependencies the code under test has, which in this case would include the database and associated responses. 

However, for this project, the program logic should be relatively minimal, whereas the accuracy of database queries is very important. In addition, the documentation states the following;

>We use test doubles for internal testing of EF Core. However, we never try to mock DbContext or IQueryable. Doing so is difficult, cumbersome, and fragile. **Don't do it**.  

As such, I decided to choose the second recommended testing option, _Running queries and updates against some other easier to manage database system_, which seemed the most appropriate of the alternatives, allowing me to leave any 'production' database (development database, in this case) untouched, so that I could arrange the test database as required, and have it running frequently without getting in the way of my development work. 

_**Decision** Led by the documentation, I decided to use an in-memory SQLite database. As another relational database type, it would closely mirror the functionality of SQL Server, the DB type I was using for the main application. Having it run in memory means an instance of the database can be spun up, configured and then disposed of by every test that needs it._  

The test itself was relatively straightforward to write, but running it threw up an error about there being more than one entry point for the `Main()` method of the program. Some Googling led to [this article](https://andrewlock.net/fixing-the-error-program-has-more-than-one-entry-point-defined-for-console-apps-containing-xunit-tests/), which pointed out that unit tests are console applications, and importing a testing framework then running tests will generate another `Program` file with associated `Main()` method, leading to the overall project containing 2 instead of one. This was fixed with the following;

>Add `<GenerateProgramFile>false</GenerateProgramFile>` inside a `<PropertyGroup>` element in your test project's .csproj file

[PREVIOUS](https://github.com/makersacademy/Edward-Reeve-SP/wiki/Program-Code-and-Testing,-Day-2) | [NEXT](https://github.com/makersacademy/Edward-Reeve-SP/wiki/Daily-Retro,-Day-2)