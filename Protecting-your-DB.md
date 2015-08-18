By far the most challenging problem when creating a DB ORM framework such as Moonridge is securely opening a DB for any potential user to consume, allowing him to use the app, but disallowing him from flooding the DB with spam or hacking it.

Moonridge solves this problem by default with privilege_level.
Each user has a certain privilege level. Any operation can require a certain privilege_level. If user doesn't have it high enough, this operation will be rejected.

If you prefer any other mechanism for authorization, you can write your own authorize functions and even override checking if user can or can't do an operation.