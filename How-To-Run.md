Only the `src` folders are in the repo, so each program can be built from the command line or copied into a NetBeans project.

## What you need

| Program | Java | Anything else |
| --- | --- | --- |
| Labs 1 to 4, in-class examples | 8 or newer | Labs 3 and 4 need a data file |
| Labs 5 and 6 | 16 or newer | |
| Lab 7, final project, GUI songs example | 17 is a good choice | SQL Server and the Microsoft JDBC driver |

## From the command line

Run these from the main folder of the repo. The general form is:

```bash
javac -d build/lab1 labs/lab-1-bank-account/revised/src/bankaccount/*.java
java -cp build/lab1 bankaccount.BankAccountDriver
```

| Program | Source folder | Class to run |
| --- | --- | --- |
| Lab 1 | `labs/lab-1-bank-account/revised/src/bankaccount` | `bankaccount.BankAccountDriver` |
| Lab 2 | `labs/lab-2-bank-account-with-date/revised/src/bankaccountwithdate` | `bankaccountwithdate.BankAccountDriver` |
| Lab 3 | `labs/lab-3-file-reading-writing/src/BankAccountProgramFileHandler` | `BankAccountProgramFileHandler.BankAccountDriver` |
| Lab 4 | `labs/lab-4-customer-person-inheritance/src/BankAccountProgramFileHandler` | `BankAccountProgramFileHandler.BankAccountDriver` |
| Lab 5 | `labs/lab-5-abstract-accounts/src/BankAccountProgram` | `BankAccountProgram.BankAccountDriver` |
| Lab 6 | `labs/lab-6-comparable-sorting/src/BankAccountProgram` | `BankAccountProgram.BankAccountDriver` |
| Lab 7 | `labs/lab-7-song-database/src/songprogram` | `songprogram.SongDriver` |
| Derivation | `in-class/derivation/src/derivationinclass` | `derivationinclass.DerivationinClass` |
| Composition | `in-class/composition/src/compositionclass` | `compositionclass.CompositionClass` |
| Final project server | `final-project/submitted/src/finalproject` | `finalproject.Server` |
| Final project client | `final-project/submitted/src/finalproject` | `finalproject.GUIClient` |

Use a different `build/...` folder for each lab. Labs 3 and 4 share a package name, and so do Labs 5 and 6, so their classes would overwrite each other.

## Data file for Labs 3 and 4

Create `233BankAccountTestData.txt` in the folder you run the program from. The format is on the [Lab 3](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-3-File-Reading-Writing) and [Lab 4](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-4-Customer-And-Person) pages. Lab 4 has one more value, so the same file does not work for both.

## Database for Lab 7 and the final project

1. Have SQL Server running and listening on port 1434.
2. Create a database named `Songs` with a table named `Songs`. The instructor's script is not in the repo. This table has the columns the code uses:

```sql
CREATE TABLE Songs (
    id          INT IDENTITY(1,1) PRIMARY KEY,
    title       VARCHAR(100),
    artist      VARCHAR(100),
    releaseYear INT,
    genreId     INT,
    album       VARCHAR(100)
);
```

3. Set your own login in `SongDAO.getConnection()`.
4. Download the Microsoft JDBC driver for SQL Server and add the `.jar` to the class path.

## Final project

```bash
javac -d build/final final-project/submitted/src/finalproject/*.java
java -cp "build/final:mssql-jdbc.jar" finalproject.Server
```

Then in a second terminal:

```bash
java -cp build/final finalproject.GUIClient
```

Use the real name of your driver file. On Windows use `;` in place of `:`. Only the server needs the driver.

## In NetBeans

1. Create a **Java with Ant → Java Application** project without a main class.
2. Copy the `src` folder of the program into the project, replacing the empty one.
3. For the database programs, right-click **Libraries** and add the JDBC `.jar`.
4. Run the class with `main`. For the final project run `Server` first, then `GUIClient`.
