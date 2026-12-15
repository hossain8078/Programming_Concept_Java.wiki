**Concepts:** reading and writing text files, exceptions, growing an array

The accounts are no longer typed in the code. They are read from `233BankAccountTestData.txt` when the program starts and written back when I choose **Exit and Save**.

```mermaid
flowchart LR
    F[("233BankAccountTestData.txt")] -->|"FileHandler.getData"| A["accounts array"]
    A --> M["Menu: edit, deposit, withdraw,<br/>transfer, add account"]
    M --> A
    A -->|"FileHandler.save<br/>menu 8"| F
```

## The data file

The file is not in the repo, so create it in the folder you run the program from. The first line is the number of accounts. Each other line is one account:

```text
2
1001 Danny Vito D 3200.5 2023 9 7
1002 Amy Santiago B 100.0 2022 4 13
```

The order is account number, first name, last name, middle initial, balance, year, month, day. Names can not have spaces, because `next()` stops at a space.

## Method index

**FileHandler**

- [`public BankAccount[] getData(String fileName)`](#1-getdata)
- [`public static void save(BankAccount[] accountsToSave)`](#2-save)

**BankAccount**

- [`public String writeAsRecord ()`](#3-writeasrecord)

**BankAccountDriver**

- [`public void menuOption7()`](#4-menuoption7)
- [`public void menuOption8()`](#5-menuoption8)

## FileHandler

`class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-3-file-reading-writing/src/BankAccountProgramFileHandler/FileHandler.java)

**What it is:** Reads and writes the account file.

**Its job:** Turns lines of text into `BankAccount` objects, and back again.

**Who uses it:** `BankAccountDriver` calls `getData` at the start and `save` at the end.

| Field | Meaning |
| --- | --- |
| `accounts` | The array built from the file. |
| `input` | A `Scanner` that reads the file, not the keyboard. |

### 1. getData()

Public `public BankAccount[] getData(String fileName)`

**What it does:** Reads the file and returns an array of accounts.

```java
public BankAccount[] getData(String fileName) {
    try {
        input = new Scanner(new File(fileName));
        //to get the array size
        int numAccounts = input.nextInt();
        accounts = new BankAccount[numAccounts];

        for (int i = 0; i < numAccounts; i++) {
            //read the data from the file
            int accountNum = input.nextInt();
            String firstName = input.next();// will read upto next space
            String lastName = input.next();
            char init = input.next().charAt(0);//to indicate the first character
            float balance = input.nextFloat();
            Date transactionDate = new Date(input.nextInt(),//year
                    input.nextInt(),//day
                    input.nextInt());//dat
            // create an account
            accounts[i] = new BankAccount(accountNum, firstName, lastName, init, balance, transactionDate);
        }
    }
    catch (FileNotFoundException fnfe)
    {
        System.out.println("File not found");
    }
    catch (NoSuchElementException nsee)
    {
        System.out.println("File Format Error");
    }
    catch (IllegalStateException ise)
    {
        System.out.println("Error Reading Error");
    }
    catch (Exception e)
    {
        System.out.println("An unknown error occoured");
        e.printStackTrace();
    }

    return accounts;
}
```

**How it works, step by step**

1. Open the file with a `Scanner`.
2. Read the first number and create an array of that size.
3. For each account, read the values in the same order as the file.
4. Build the `Date` from year, month and day, then create the account.
5. Each `catch` handles one problem: file missing, wrong format, closed scanner, or anything else.

**Why it matters:** If the file is missing, the message is printed and the method returns `null`, so the first menu option that uses the array stops the program.

### 2. save()

Static `public static void save(BankAccount[] accountsToSave)`

**What it does:** Writes all accounts to the file.

```java
public static void save(BankAccount[] accountsToSave) {
    try {
        //create a file writer
        //string- file name
        // boolean - whether to append the new data or overwrite the existing file
        FileWriter fw = new FileWriter("233BankAccountTestData.txt", false);

        //write the number of accounts
        // convert the number of accounts to a string to prevent issues when
        //writing to file
        String numAccounts = String.valueOf(accountsToSave.length);
        fw.write(numAccounts);
        fw.write(System.lineSeparator());

        //write the contents of the array to the file
        for (int i = 0; i < accountsToSave.length; i++) {
            fw.write(accountsToSave[i].writeAsRecord());
            fw.write(System.lineSeparator());
        }

        //save the file
        // close the file
        fw.close();
    }
    catch (IOException ioe)
    {
        System.out.println("Unknown IO Exception occured");
        ioe.printStackTrace();
    }
}
```

**How it works, step by step**

1. `new FileWriter(name, false)` means overwrite the file. `true` would add to the end.
2. Write the number of accounts as text.
3. Write one line for each account using `writeAsRecord()`.
4. `close()` saves and closes the file.

**Why it matters:** If the file is not closed, the last lines may never be written.

## BankAccount

`class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-3-file-reading-writing/src/BankAccountProgramFileHandler/BankAccount.java)

**What it is:** The Lab 2 account with one new method.

**Its job:** Same as before, and it can write itself as one line of text.

**Who uses it:** `FileHandler.save` calls the new method.

### 3. writeAsRecord()

Public `public String writeAsRecord ()`

**What it does:** Returns the account as one line for the file.

```java
public String writeAsRecord ()
{
    String result=" ";
    result =accountNumber+" "+
            firstName+" "+
            lastName+" "+
            middleInit+" "+
            balance+" "+
            lastTransaction.getYear()+" "+
            lastTransaction.getMonth()+" "+
            lastTransaction.getDay();

    return result;
}
```

**How it works, step by step**

1. Join every value with a space between them.
2. The date is written as year, month, day, the same order `getData` reads.

**Why it matters:** Reading and writing must use the same order, or the file can not be loaded again.

## BankAccountDriver

`class with main` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-3-file-reading-writing/src/BankAccountProgramFileHandler/BankAccountDriver.java)

**What it is:** The menu program with two new options.

**Its job:** Loads the file, shows the menu and saves at the end.

**Who uses it:** I run this class.

### 4. menuOption7()

Public `public void menuOption7()`

**What it does:** Adds a new account.

```java
    public void menuOption7() {
    System.out.println("Enter New Account Details:");
    System.out.print("Account Number: ");
    int accountNumber = input.nextInt();
    System.out.print("First Name: ");
    String firstName = input.next();
    System.out.print("Last Name: ");
    String lastName = input.next();
    System.out.print("Middle Initial: ");
    char middleInIt = input.next().charAt(0);
    System.out.print("Account Opening Balance: ");
    float balance = input.nextFloat();
    System.out.print("Date (Year Month Day): ");
    Date lastTransaction = new Date(input.nextInt(),
                                    input.nextInt(),
                                    input.nextInt());

    BankAccount newAccount = new BankAccount(accountNumber,
                                           firstName,
                                           lastName,
                                           middleInIt,
                                           balance,
                                           lastTransaction);

    // To create a new array, 1 cell bigger than the current array
    BankAccount[] tempAccounts = new BankAccount[accounts.length + 1];
    //To copy the od data to the new array
    System.arraycopy(accounts, 0, tempAccounts, 0, accounts.length);
    //To add te new account to the end of the array
    tempAccounts[tempAccounts.length - 1] = newAccount;
    //To assign the new array to te old reference
    accounts = tempAccounts;

    System.out.println("Account added. New total Account count: " + accounts.length);
}
```

**How it works, step by step**

1. Read all the values and create the account.
2. An array can not grow, so create a new one that is one bigger.
3. `System.arraycopy` copies the old accounts over.
4. Put the new account in the last place.
5. Point `accounts` to the new array.

**Why it matters:** This is what `ArrayList` does for me. I use `ArrayList` in Lab 7.

### 5. menuOption8()

Public `public void menuOption8()`

**What it does:** Saves the file. After this the loop in `main` ends.

```java
   public void menuOption8() {
    FileHandler.save(accounts);
    System.out.println("File saved and closed");
}
```

**How it works, step by step**

1. Call `FileHandler.save(accounts)`.
2. Print the closing message.
