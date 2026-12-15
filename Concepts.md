The main ideas of the course in my own words, and where to see each one in the code.

| Concept | In short | Where |
| --- | --- | --- |
| Class and object | A class is the plan, an object is one thing made from it | [Lab 1](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-1-Bank-Account) |
| Encapsulation | Fields are private and change only through methods | [Lab 1](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-1-Bank-Account) |
| Constructor | Runs when an object is created and sets its values | [Lab 1](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-1-Bank-Account) |
| Overloading | Same name, different parameters | [Song](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Song-And-LoggerUtil) has three constructors |
| Composition | One object **has** another | [Lab 2](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-2-Bank-Account-With-Date) |
| Validation | Check a value before saving it | [Lab 2](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-2-Bank-Account-With-Date) |
| File I/O | Read and write text files | [Lab 3](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-3-File-Reading-Writing) |
| Exceptions | `try / catch` handles errors | [Lab 3](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-3-File-Reading-Writing) |
| Inheritance | A child class **is a** parent class with more | [Lab 4](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-4-Customer-And-Person) |
| `super` | Calls the parent constructor | [Lab 4](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-4-Customer-And-Person) |
| Overriding | A child writes its own version of a parent method | [Lab 4](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-4-Customer-And-Person) |
| Abstract class | Can not be created directly, only extended | [Lab 5](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-5-Abstract-Accounts) |
| Polymorphism | One call, and the object decides which version runs | [Lab 5](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-5-Abstract-Accounts) |
| `instanceof` | Checks the real type of an object | [Lab 5](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-5-Abstract-Accounts) |
| Interface | A list of methods a class promises to have | [Animal Kingdom](https://github.com/hossain8078/Programming_Concept_Java/wiki/In-Class-Exercises) |
| `Comparable` | Gives objects an order, so they can be sorted | [Lab 6](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-6-Comparable-Sorting) |
| JDBC | How Java talks to a database | [Lab 7](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-7-Song-Database) |
| DAO | One class holds all the SQL | [Lab 7](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-7-Song-Database) |
| CRUD | Create, read, update, delete | [SongDAO](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-SongDAO) |
| Socket | A connection between two programs | [Client](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Client) and [Server](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Server) |
| Thread pool | A fixed number of threads that share the work | [Server](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Server) |
| `Runnable` | Work that a thread can run | [ProcessSQL](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-ProcessSQL) |
| Swing | The Java library for windows and buttons | [GUIClient](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-GUIClient) |

## "Is a" or "has a"?

- `Customer` **is a** `Person`, so it uses `extends`.
- `BankAccount` **has a** `Customer`, so it uses a field.

## Abstract class or interface?

- `BankAccount` is an abstract class because the accounts share fields and working methods.
- `Comparable` is an interface because accounts and customers are different things that only share one ability, to be compared.
