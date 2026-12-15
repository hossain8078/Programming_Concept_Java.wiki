**Concepts:** classes, objects, private fields, constructors, getters and setters, arrays, a console menu

Lab 1 is the start of the bank program that I keep growing until Lab 6. It creates five accounts in an array and shows a menu to display, edit, deposit, withdraw and transfer.

There are two versions in [`labs/lab-1-bank-account`](https://github.com/hossain8078/Programming_Concept_Java/tree/main/labs/lab-1-bank-account). This page uses `revised`.

| Version | What is different |
| --- | --- |
| `submitted` | What I handed in. The UML is at the top of the class and almost every line has a comment. `withdraw` and `transfer` print a message when they refuse. |
| `revised` | Updated after the instructor's comments. `input` and `accounts` in the driver are `static`, and the comments are shorter. |

## Method index

**BankAccount**

- [`public BankAccount(int accountNumber, String firstName, String lastName, char middleInit, float balance, String lastTransaction)`](#1-bankaccount)
- [`public void setAccountNumber(int accountNumber)`](#2-setaccountnumber)
- [`public void deposit(float amount, String lastTransaction)`](#3-deposit)
- [`public void withdraw(float amount, String lastTransaction)`](#4-withdraw)
- [`public void transfer(float amount, BankAccount account, String lastTransaction)`](#5-transfer)

**BankAccountDriver**

- [`public void getData()`](#6-getdata)
- [`public int showMenu()`](#7-showmenu)
- [`public void executeChoices(int choice)`](#8-executechoices)
- [`public void menuOption1()`](#9-menuoption1)
- [`public void menuOption2()`](#10-menuoption2)
- [`public void menuOption3()`](#11-menuoption3)
- [`public void menuOption4()`](#12-menuoption4)
- [`public void menuOption5()`](#13-menuoption5)
- [`public void menuOption6()`](#14-menuoption6)
- [`public static void main(String[] args)`](#15-main)

## BankAccount

`class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-1-bank-account/revised/src/bankaccount/BankAccount.java)

**What it is:** One bank account: number, owner name, balance and last transaction date.

**Its job:** Keeps its data private and only changes the balance through its own methods.

**Who uses it:** `BankAccountDriver` creates five of them.

| Field | Meaning |
| --- | --- |
| `accountNumber` | The account number, for example 1001. The setter only accepts a positive number. |
| `firstName, lastName, middleInit` | The owner. These move to `Person` in Lab 4. |
| `balance` | Money in the account (`float`). |
| `lastTransaction` | Date of the last transaction. It is only a `String` here and becomes a `Date` object in Lab 2. |

### 1. BankAccount()

Constructor `public BankAccount(int accountNumber, String firstName, String lastName, char middleInit, float balance, String lastTransaction)`

**What it does:** Creates an account with all six values.

```java
public BankAccount(int accountNumber, String firstName, String lastName, char middleInit, float balance, String lastTransaction) {// to create a constructor with 6 parameter to update class instances.
    this.accountNumber = accountNumber;
    this.firstName = firstName;
    this.lastName = lastName;
    this.middleInit = middleInit;
    this.balance = balance;
    this.lastTransaction = lastTransaction;
}
```

**How it works, step by step**

1. `this.accountNumber` is the field and `accountNumber` is the parameter. `this` tells them apart.
2. Each parameter is copied into its field.

**Why it matters:** There is also an empty constructor, `BankAccount()`, so an account can be created first and filled in with the setters.

### 2. setAccountNumber()

Setter `public void setAccountNumber(int accountNumber)`

**What it does:** Changes the account number, but only if it is positive.

```java
public void setAccountNumber(int accountNumber) {
    if (accountNumber > 0) {//to check the number is Non negative
        this.accountNumber = accountNumber;
    }
}
```

**How it works, step by step**

1. Check `accountNumber > 0`.
2. If it is true, save it. If not, nothing changes.

**Why it matters:** This is why the fields are private. Nobody can put a bad value in without passing this check. The other getters and setters only return or save one field.

### 3. deposit()

Public `public void deposit(float amount, String lastTransaction)`

**What it does:** Adds money to the account.

```java
public void deposit(float amount, String lastTransaction) {
    if (amount > 0) {//to check negative amount
        balance += amount;
        this.lastTransaction = lastTransaction;
    }
}
```

**How it works, step by step**

1. Check the amount is more than 0.
2. Add it to `balance`.
3. Save the date in `lastTransaction`.

### 4. withdraw()

Public `public void withdraw(float amount, String lastTransaction)`

**What it does:** Takes money out if there is enough.

```java
public void withdraw(float amount, String lastTransaction) {//to create a void type method named withdraw with two parameters
    if (amount > 0 && balance >= amount) {//to check negative amount and existing balance is greater than or equal withdraw amount
        balance -= amount;
        this.lastTransaction = lastTransaction;
        System.out.println("Transaction Successfull");
    }
}
```

**How it works, step by step**

1. Check two things: the amount is positive, and the balance covers it.
2. Subtract it from `balance`.
3. Save the date and print the success message.

**Why it matters:** In Lab 5 this becomes an abstract method, because chequing and savings accounts need different rules.

### 5. transfer()

Public `public void transfer(float amount, BankAccount account, String lastTransaction)`

**What it does:** Moves money from this account to another one.

```java
public void transfer(float amount, BankAccount account, String lastTransaction) {//to create a void type method named transfer with three parameters
    if (amount > 0 && balance >= amount) {
        this.withdraw(amount, lastTransaction);
        account.deposit(amount, lastTransaction);
    }

}
```

**How it works, step by step**

1. The second parameter is another `BankAccount` object.
2. Check the amount is positive and this account has enough.
3. Call `withdraw` on this account, then `deposit` on the other one.

**Why it matters:** It reuses `withdraw` and `deposit`, so the balance rules are written only once.

## BankAccountDriver

`class with main` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-1-bank-account/revised/src/bankaccount/BankAccountDriver.java)

**What it is:** The program that runs. It has the menu and reads the keyboard.

**Its job:** Shows the menu, reads the choice and calls the right menu method.

**Who uses it:** I run this class.

| Field | Meaning |
| --- | --- |
| `input` | One `Scanner` for the keyboard, shared by all methods. |
| `accounts` | The array of five accounts. |

### 6. getData()

Public `public void getData()`

**What it does:** Fills the array with five test accounts.

```java
public void getData() {
    accounts = new BankAccount[5];
    accounts[0] = new BankAccount(1001, "Danny", "Vito", 'D', 3200.50f, "07/09/23");
    accounts[1] = new BankAccount(1002, "Md Alamgir", "Hossain", 'A', 7430.20f, "04/13/22");
    accounts[2] = new BankAccount(1003, "Moqsudul", "Hoque", 'M', 7076.57f, "01/18/22");
    accounts[3] = new BankAccount(1004, "Anish", "Chakma", 'A', 15000.15f, "02/03/21");
    accounts[4] = new BankAccount(1005, "Amara", "Butt", 'B', 300.40f, "09/08/19");
}
```

**How it works, step by step**

1. Create an array with 5 places.
2. Put a new `BankAccount` in each place, 0 to 4.

**Why it matters:** In Lab 3 the data comes from a text file instead.

### 7. showMenu()

Public `public int showMenu()`

**What it does:** Prints the menu and returns the number the user types.

```java
public int showMenu() {
    System.out.println("-----------------------------------");
    System.out.println("1.Display all Account");
    System.out.println("2.Display info for account by account number");
    System.out.println("3.Edit Information for account by account number");
    System.out.println("4.Deposit into account by account number");
    System.out.println("5.Withdraw from account by account number");
    System.out.println("6.Transfer from one account to another");
    System.out.println("7.Exit from Menu");
    System.out.println("----------------------------------");
    System.out.println("Choice:  ");
    return input.nextInt();
}
```

**How it works, step by step**

1. Print the seven options.
2. `input.nextInt()` reads the choice and returns it.

### 8. executeChoices()

Public `public void executeChoices(int choice)`

**What it does:** Sends each menu number to its own method.

```java
public void executeChoices(int choice) {// to create a void method to excute options chosen by user.
    if (choice == 1) {
        menuOption1();
    } else if (choice == 2) {
        menuOption2();
    } else if (choice == 3) {
        menuOption3();
    } else if (choice == 4) {
        menuOption4();
    } else if (choice == 5) {
        menuOption5();
    } else if (choice == 6) {
        menuOption6();
    } else if (choice == 7) {
        System.out.println("You are at the end of program, thank you.");
    } else {
        System.out.println("Invalid choice, Please input from 1 to 7");// to print invalid message if user select other than 0-7
    }
}
```

**How it works, step by step**

1. An `if / else if` chain compares the choice with 1 to 7.
2. Any other number prints the invalid choice message.

**Why it matters:** Each menu option has its own method, so I can change one without touching the others.

### 9. menuOption1()

Public `public void menuOption1()`

**What it does:** Displays all accounts.

```java
public void menuOption1() {
    for (int i = 0; i < accounts.length; i++) {
        // Check if the slot is not empty (null) before printing
        if (accounts[i] != null) {
            System.out.println("Account Number: " + accounts[i].getAccountNumber());
            System.out.println("Account Name:   " + accounts[i].getFirstName() + " " + accounts[i].getLastName());
            System.out.printf("Account Balance: %.2f", accounts[i].getBalance());
            System.out.println("\nLast Transaction: " + accounts[i].getLastTransaction());
        }
    }
}
```

**How it works, step by step**

1. Loop over the whole array.
2. Skip empty places with the `null` check.
3. Print each value using the getters. `%.2f` shows the balance with two decimals.

### 10. menuOption2()

Public `public void menuOption2()`

**What it does:** Finds one account by its number.

```java
public void menuOption2() {
    System.out.print("Enter Account Number: ");
    int id = input.nextInt();
    boolean foundAccount = false;// to initate a boolean flag to check if the account number
    for (int i = 0; i < accounts.length; i++) {
        // Check if account exists and the ID matches
        if (accounts[i] != null && accounts[i].getAccountNumber() == id) {
            System.out.println("Account Number: " + accounts[i].getAccountNumber());
            System.out.println("Account Name:   " + accounts[i].getFirstName() + " " + accounts[i].getLastName());
            System.out.printf("Account Balance:  %.2f", accounts[i].getBalance());
            System.out.println("Last Transaction: " + accounts[i].getLastTransaction());
            foundAccount = true;
        }
    }
    if (!foundAccount) {
        System.out.println("Account with ID " + id + " not found.");
    }
}
```

**How it works, step by step**

1. Read the account number.
2. Start a flag `foundAccount` as false.
3. Loop until the number matches, print the account and set the flag to true.
4. If the flag is still false after the loop, print "not found".

**Why it matters:** This search with a flag is used again in deposit and withdraw, and in all the later bank labs.

### 11. menuOption3()

Public `public void menuOption3()`

**What it does:** Edits the name on an account.

```java
public void menuOption3() {
    // to show Submenu containing all existing accounts
    for (int i = 0; i < accounts.length; i++) {
        if (accounts[i] != null) {
            System.out.println((i + 1) + "," + accounts[i].getFirstName() + " " + accounts[i].getLastName());
        } else {
            System.out.println((i + 1) + "is not our account number");
        }
    }
    //To prompt user for a number between 1 and accounts.length to choose account to edit
    System.out.print("\nEnter account number to edit 1-" + accounts.length + " :");
    int choice = input.nextInt();

    //to provide submenu for a field choice to edit
    System.out.println("\nPlease a field to edit");
    System.out.println("1. First Name");
    System.out.println("2. Last Name");
    System.out.println("3. Middle Initial");
    System.out.println("8. Cancel");
    int choice2 = input.nextInt();

    // to handle the specific field to edit
    if (choice2 == 1) {
        System.out.print("Enter new first name: ");
        accounts[choice - 1].setFirstName(input.next());
        System.out.println("First name updated.");
    } else if (choice2 == 2) {
        System.out.print("Enter new last name: ");
        accounts[choice - 1].setLastName(input.next());
        System.out.println("Last name updated.");
    } else if (choice2 == 3) {
        System.out.print("Enter new middle initial: ");
        accounts[choice - 1].setMiddleInit(input.next().charAt(0));
        System.out.println("Middle initial updated.");
    } else if (choice2 == 8) {
        System.out.println("Edit cancelled.");
    } else {
        System.out.println("Please select 1-3 or 8.");
    }
}
```

**How it works, step by step**

1. Print a numbered list of the accounts.
2. Read which one to edit. The list starts at 1 and the array at 0, so it uses `choice - 1`.
3. Show a second menu: first name, last name, middle initial or cancel.
4. Call the matching setter.

### 12. menuOption4()

Public `public void menuOption4()`

**What it does:** Deposits into an account.

```java
public void menuOption4() {
    System.out.print("Enter Account ID for Deposit: ");
    int id = input.nextInt();
    boolean found = false;
    for (int i = 0; i < accounts.length; i++) {
        if (accounts[i] != null && accounts[i].getAccountNumber() == id) {
            found = true;
            System.out.println("Deposit Amount: ");
            float amt = input.nextFloat();
            System.out.println("Date (MM/DD/YY): ");
            String date = input.next();
            input.nextLine();
            accounts[i].deposit(amt, date);
            System.out.println("Deposit Amount Successfull");
        }
    }
    if (!found) {
        System.out.println("Account with ID " + id + " not found.");
    }
}
```

**How it works, step by step**

1. Read the account number and search for it.
2. If it is found, read the amount and the date.
3. Call `deposit` on that account.

### 13. menuOption5()

Public `public void menuOption5()`

**What it does:** Withdraws from an account.

```java
public void menuOption5() {
    System.out.print("Enter Account ID for Withdraw: ");
    int id = input.nextInt();
    boolean found = false;
    for (int i = 0; i < accounts.length; i++) {
        if (accounts[i] != null && accounts[i].getAccountNumber() == id) {
            found = true;
            System.out.println("Withdraw Amount: ");
            float amt = input.nextFloat();
            System.out.println("Date (MM/DD/YY): ");
            String date = input.next();
            input.nextLine();
            accounts[i].withdraw(amt, date);
            System.out.println("Withdraw Amount Successfull");
        }
    }
    if (!found) {
        System.out.println("Account with ID " + id + " not found.");
    }
}
```

**How it works, step by step**

1. Same search as deposit.
2. Read the amount and date, then call `withdraw`.

**Why it matters:** The driver prints "Withdraw Amount Successfull" even when `withdraw` refused the amount. See [Known issues](https://github.com/hossain8078/Programming_Concept_Java/wiki/Known-Issues).

### 14. menuOption6()

Public `public void menuOption6()`

**What it does:** Transfers between two accounts.

```java
public void menuOption6() {
    System.out.print("Enter Sender Account ID: ");
    int senderId = input.nextInt();
    System.out.print("Enter Receiver Account ID: ");
    int receiverId = input.nextInt();

    BankAccount sender = null;
    BankAccount receiver = null;

    for (int i = 0; i < accounts.length; i++) {
        if (accounts[i] != null) {
            //to check if the sender account exits in accounts array
            if (accounts[i].getAccountNumber() == senderId) {
                sender = accounts[i];
            }
            //to check if the receiver account exits in accounts array
            if (accounts[i].getAccountNumber() == receiverId) {
                receiver = accounts[i];
            }
        }
    }
    //to check if the sender and receiver account number any of them are null
    if (sender != null && receiver != null) {
        System.out.println("Transfer Amount: ");
        float amt = input.nextFloat();

        System.out.println("Date: (MM/DD/YY): ");
        String date = input.next();
        sender.transfer(amt, receiver, date);
    } else {
        System.out.println("One or both account IDs are invalid");
    }
}
```

**How it works, step by step**

1. Read the sender and receiver numbers.
2. Loop once and save both objects when they match.
3. If one of them is still `null`, print the invalid message.
4. Otherwise read the amount and date and call `sender.transfer(...)`.

### 15. main()

Static `public static void main(String[] args)`

**What it does:** Starts the program.

```java
public static void main(String[] args) {
    BankAccountDriver accountinfo = new BankAccountDriver();
    accountinfo.getData();
    int choice;
    // to run the menu atlead once ever if the condition is false
    do {
        choice = accountinfo.showMenu();
        accountinfo.executeChoices(choice);
        // to exit from the loop if user input is exactly 7
    } while (choice != 7);
    System.out.println("Thank you for using our BankAccount Program.");
}
```

**How it works, step by step**

1. Create the driver and load the data.
2. `do / while` shows the menu at least once and repeats until the choice is 7.
