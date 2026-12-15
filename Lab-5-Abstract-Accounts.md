**Concepts:** abstract class, abstract method, overriding, polymorphism, `instanceof`

Real accounts are either chequing or savings, and they have different withdraw rules. So `BankAccount` becomes **abstract** and two child classes write their own `withdraw`.

```mermaid
classDiagram
    class BankAccount {
        <<abstract>>
        +deposit(amount, date)
        +transfer(amount, otherAccount, date)
        +withdraw(amount, date)*
    }
    class ChequingAccount {
        -overDraftLimit : float
        +withdraw(amount, date)
    }
    class SavingsAccount {
        -interestRate : float
        +accrueInterest(months)
        +withdraw(amount, date)
    }
    BankAccount <|-- ChequingAccount
    BankAccount <|-- SavingsAccount
    BankAccount *-- Customer
    Person <|-- Customer
```

This lab does not use the file. The data is created in `getInfo()`, and the menu is new: display accounts by type, display customers, find accounts by customer ID, calculate interest, withdraw, deposit, transfer and exit. `Person`, `Customer` and `Date` are the same idea as in [Lab 4](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-4-Customer-And-Person).

## Withdraw rules

| Account | Can withdraw when | Balance can go below 0? |
| --- | --- | --- |
| Chequing | balance + overdraft limit covers the amount | Yes, down to the limit |
| Savings | balance covers the amount | No |

## Method index

**BankAccount**

- [`public abstract void withdraw(float amount, Date lastTransaction)`](#1-withdraw)
- [`public void transfer(float amount, BankAccount otherAccount, Date lastTransaction)`](#2-transfer)

**ChequingAccount**

- [`public ChequingAccount(int accountNumber, Customer customer, float balance, Date lastTransaction, float overDraftLimit)`](#3-chequingaccount)
- [`public void withdraw(float amount, Date lastTransaction)`](#4-withdraw)

**SavingsAccount**

- [`public void accrueInterest(int months)`](#5-accrueinterest)
- [`public void withdraw(float amount, Date lastTransaction)`](#6-withdraw)

**BankAccountDriver**

- [`public void getInfo()`](#7-getinfo)
- [`public void menuOption1()`](#8-menuoption1)
- [`public void menuOption2()`](#9-menuoption2)
- [`public void menuOption3()`](#10-menuoption3)
- [`public void menuOption4()`](#11-menuoption4)
- [`public void menuOption5()`](#12-menuoption5)
- [`public void menuOption6()`](#13-menuoption6)
- [`public void menuOption7()`](#14-menuoption7)

## BankAccount

`abstract class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-5-abstract-accounts/src/BankAccountProgram/BankAccount.java)

**What it is:** The parent of all accounts. I can not write `new BankAccount(...)` any more.

**Its job:** Holds what is the same for every account: number, customer, balance, deposit and transfer.

**Who uses it:** `ChequingAccount` and `SavingsAccount` extend it.

| Field | Meaning |
| --- | --- |
| `accountNumber, customer, balance, lastTransaction` | Private, so the child classes use the getters and setters. |

### 1. withdraw()

Abstract method `public abstract void withdraw(float amount, Date lastTransaction)`

**What it does:** Says that every account must have a `withdraw`, but not how it works.

```java
public abstract void withdraw(float amount, Date lastTransaction);
```

**How it works, step by step**

1. There is no body, only a semicolon.
2. A child class that does not write it will not compile.

### 2. transfer()

Public `public void transfer(float amount, BankAccount otherAccount, Date lastTransaction)`

**What it does:** Moves money to another account of any type.

```java
public void transfer(float amount, BankAccount otherAccount, Date lastTransaction) {
    if (amount > 0 && balance >= amount) {
        withdraw(amount, lastTransaction);
        otherAccount.deposit(amount, lastTransaction);
    } else {
        System.out.println("Amount Can not be transfered.");
    }
}
```

**How it works, step by step**

1. Check the amount is positive and the balance covers it.
2. Call `withdraw`. Java runs the chequing or the savings version, depending on the object.
3. Call `deposit` on the other account.

**Why it matters:** This check uses the balance only, so a chequing account can not use its overdraft in a transfer. See [Known issues](https://github.com/hossain8078/Programming_Concept_Java/wiki/Known-Issues).

## ChequingAccount

`class extends BankAccount` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-5-abstract-accounts/src/BankAccountProgram/ChequingAccount.java)

**What it is:** An account with an overdraft limit.

**Its job:** Lets the balance go below zero, but only to the limit.

**Who uses it:** Created in `getInfo()`.

| Field | Meaning |
| --- | --- |
| `overDraftLimit` | How far below zero the balance can go. |

### 3. ChequingAccount()

Constructor `public ChequingAccount(int accountNumber, Customer customer, float balance, Date lastTransaction, float overDraftLimit)`

**What it does:** Creates a chequing account.

```java
public ChequingAccount(int accountNumber, Customer customer, float balance, Date lastTransaction, float overDraftLimit) {
    super(accountNumber, customer, balance, lastTransaction);
    this.overDraftLimit = overDraftLimit;
}
```

**How it works, step by step**

1. `super(...)` saves the four shared values in the parent.
2. Save the overdraft limit here.

### 4. withdraw()

Override `public void withdraw(float amount, Date lastTransaction)`

**What it does:** Withdraws with overdraft.

```java
public void withdraw(float amount, Date lastTransaction) {
    //Check if current balance + limit is enough to cover the amount
    if (amount > 0 && (getBalance() + overDraftLimit) >= amount) {
        // Deduct amount from balance (can result in negative balance)
        setBalance(getBalance() - amount);
        setLastTransaction(lastTransaction);
        System.out.println("Transaction Successful (Chequing)");
    } else {
        System.out.println("Amount exceeds overdraft limit of " + overDraftLimit);
    }
}
```

**How it works, step by step**

1. Check the balance plus the limit covers the amount.
2. Subtract with `setBalance(getBalance() - amount)`, because `balance` is private in the parent.
3. Save the date and print the success message.
4. If it is too much, print the limit.

## SavingsAccount

`class extends BankAccount` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-5-abstract-accounts/src/BankAccountProgram/SavingsAccount.java)

**What it is:** An account that earns interest.

**Its job:** Adds interest and does not allow overdraft.

**Who uses it:** Created in `getInfo()`.

| Field | Meaning |
| --- | --- |
| `interestRate` | Percent for each month. 10.0 means 10%. |

### 5. accrueInterest()

Public `public void accrueInterest(int months)`

**What it does:** Adds interest for a number of months.

```java
public void accrueInterest(int months) {
    float currentBalance = getBalance();
    for (int i = 0; i < months; i++) {
        // Multiply the balance by the rate for every month, 10% interest rate means balance * 1.10
        currentBalance = currentBalance * (1 + (interestRate / 100));
    }
    setBalance(currentBalance);
    System.out.println("Interest accrued for " + months + " months.");
}
```

**How it works, step by step**

1. Start from the current balance.
2. For each month multiply by `1 + rate / 100`. For 10% that is 1.10.
3. Save the final balance.

**Why it matters:** It is compound interest. Each month also earns interest on the interest from the months before.

### 6. withdraw()

Override `public void withdraw(float amount, Date lastTransaction)`

**What it does:** Withdraws only if the balance covers it.

```java
public void withdraw(float amount, Date lastTransaction) {
    //must have sufficient balance
    if (amount > 0 && getBalance() >= amount) {
        setBalance(getBalance() - amount);
        setLastTransaction(lastTransaction);
        System.out.println("Transaction Successful (Savings)");
    } else {
        System.out.println("Insufficient funds in Savings Account.");
    }
}
```

**How it works, step by step**

1. Check the amount is positive and the balance is enough.
2. Subtract, save the date and print the message.
3. Otherwise print "Insufficient funds".

## BankAccountDriver

`class with main` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-5-abstract-accounts/src/BankAccountProgram/BankAccountDriver.java)

**What it is:** The new menu program.

**Its job:** Works with both account types through one `BankAccount[]` array.

**Who uses it:** I run this class.

| Field | Meaning |
| --- | --- |
| `accounts` | 10 accounts, chequing and savings mixed. |
| `customers` | 7 customers. Some own more than one account. |

### 7. getInfo()

Public `public void getInfo()`

**What it does:** Creates the customers and the accounts.

```java
public void getInfo() {
    customers = new Customer[7];
    customers[0] = new Customer(005, "Danny", "Vito", 'D');
    customers[1] = new Customer(004, "Amy", "Santiago", 'B');
    customers[2] = new Customer(003, "Marjorie", "Simpson", 'J');
    customers[3] = new Customer(001, "Tetsuo", "Shima", 'A');
    customers[4] = new Customer(002, "Jonas", "Khanwald", 'M');
    customers[5] = new Customer(006, "Pedro", "Pascal", 'B');
    customers[6] = new Customer(007, "Kaitlyn", "Olsen", 'D');

    accounts = new BankAccount[10];
    accounts[0] = new ChequingAccount(1005, customers[2], 76.57f, new Date(2019, 11, 5), 10.50f);
    accounts[1] = new SavingsAccount(1001, customers[0], 6500.50f, new Date(2023, 9, 7), 10.0f);
    accounts[2] = new SavingsAccount(1003, customers[2], 5533.57f, new Date(2019, 12, 6), 1.0f);
    accounts[3] = new SavingsAccount(1006, customers[4], 0.60f, new Date(2020, 7, 7), 10.0f);
    accounts[4] = new ChequingAccount(1002, customers[1], 2576.57f, new Date(2022, 9, 8), 10.50f);
    accounts[5] = new ChequingAccount(1008, customers[0], 200.10f, new Date(2023, 12, 8), 10.0f);
    accounts[6] = new SavingsAccount(1009, customers[2], 33.21f, new Date(2021, 5, 6), 1.0f);
    accounts[7] = new ChequingAccount(1010, customers[5], 500000.97f, new Date(2020, 11, 1), 100.0f);
    accounts[8] = new SavingsAccount(1004, customers[3], 3000.60f, new Date(2017, 10, 3), 10.0f);
    accounts[9] = new ChequingAccount(1007, customers[6], 9000.50f, new Date(2022, 11, 3), 50f);
}
```

**How it works, step by step**

1. Fill `customers` first.
2. Fill `accounts`, and give each one a customer from the array.

**Why it matters:** Accounts 1005, 1003 and 1009 all use `customers[2]`. They share the same object, so a change to that customer shows in all three.

### 8. menuOption1()

Public `public void menuOption1()`

**What it does:** Displays chequing, savings or all accounts with a total.

```java
public void menuOption1() {
    System.out.println("1. Chequing Accounts");
    System.out.println("2. Savings Accounts");
    System.out.println("3. All Accounts");
    int subMenu = acceptNumberInBound("Select Choice", 1, 3);
    float total = 0;

    for (int i = 0; i < accounts.length; i++) {
        if (accounts[i] != null) {

            // Filter based on subMenu choice
            if ((subMenu == 1 && accounts[i] instanceof ChequingAccount)
                    || (subMenu == 2 && accounts[i] instanceof SavingsAccount)
                    || (subMenu == 3)) {

                Customer cs1 = accounts[i].getCustomer();

                if (accounts[i] instanceof ChequingAccount c1) {
                    System.out.print("Chequing#" + c1.getAccountNumber() + ": ");
                }
                if (accounts[i] instanceof SavingsAccount s1) {
                    System.out.print("Savings#" + s1.getAccountNumber() + ": ");
                }
                System.out.println(cs1.getCustomerId() + ", "
                        + cs1.getLastName() + ", "
                        + cs1.getFirstName() + " "
                        + cs1.getMiddleInit() + ".");

                System.out.printf("Balance: $%.2f\n", accounts[i].getBalance());
                System.out.println("---------------------------");

                total += accounts[i].getBalance();
            }
        }
    }
    System.out.printf("Total of displayed accounts: $%.2f\n", total);
}
```

**How it works, step by step**

1. Read the sub menu choice.
2. `instanceof` checks the real type of each object.
3. `accounts[i] instanceof ChequingAccount c1` checks the type and gives me a ready `c1` variable in one step.
4. Print the account and add its balance to the total.

**Why it matters:** This form of `instanceof` needs Java 16 or newer.

### 9. menuOption2()

Public `public void menuOption2()`

**What it does:** Displays all customers.

```java
public void menuOption2() {
    for (int i = 0; i < customers.length; i++) {
        if (customers[i] != null) {
            System.out.println(customers[i].toString());
        }
    }
}
```

**How it works, step by step**

1. Loop over the customers and print each one with `toString()`.

### 10. menuOption3()

Public `public void menuOption3()`

**What it does:** Finds every account of one customer.

```java
public void menuOption3() {
    System.out.print("Enter Customer ID: ");
    int id = input.nextInt();

    boolean found = false;

    for (int i = 0; i < accounts.length; i++) {
        if (accounts[i] != null && accounts[i].getCustomer().getCustomerId() == id) {

            //Print the general info first
            System.out.print("Account Number: " + accounts[i].getAccountNumber()
                    + ", Name: " + accounts[i].getCustomer().getLastName()
                    + ", " + accounts[i].getCustomer().getFirstName()
                    + ", Balance: $" + accounts[i].getBalance());

            // Now print the child-specific info (casting)
            if (accounts[i] instanceof SavingsAccount s1) {

                System.out.println(" Savings Interest Rate: " + s1.getInterestRate() + "%");
            } else if (accounts[i] instanceof ChequingAccount c1) {
                System.out.println(" Chequing Overdraft Limit: $" + c1.getOverDraftLimit());
            }
            found = true;
        }
    }

    if (!found) {
        System.out.println("No accounts found for Customer ID: " + id);
    }
}
```

**How it works, step by step**

1. Read the customer ID.
2. Go through all accounts and compare the ID of the customer inside.
3. Print the interest rate for savings or the overdraft limit for chequing.

**Why it matters:** The loop does not stop at the first match, because one customer can own several accounts.

### 11. menuOption4()

Public `public void menuOption4()`

**What it does:** Calculates interest on a savings account.

```java
public void menuOption4() {
    int id = acceptNumberInBound("Enter Saving Account ID", 1000, 9999);
    boolean found = false;

    for (int i = 0; i < accounts.length; i++) {
        if (accounts[i] != null && accounts[i].getAccountNumber() == id) {
            found = true;

            // checks the type and creates the variable 's1' all at once
            if (accounts[i] instanceof SavingsAccount s1) {
                System.out.print("Months: ");
                s1.accrueInterest(input.nextInt());
                System.out.println("Updated Balance: " + s1.getBalance());
            } else {
                System.out.println("This account is not a Savings Account.");
            }
        }
    }
    if (!found) {
        System.out.println("Account ID not found.");
    }
}
```

**How it works, step by step**

1. Find the account by number.
2. If it is a `SavingsAccount`, read the months and call `accrueInterest`.
3. If it is chequing, say it is not a savings account.

### 12. menuOption5()

Public `public void menuOption5()`

**What it does:** Withdraws from any account.

```java
public void menuOption5() {

    //Use my method to protect negative input
    int id = acceptNumberInBound("Enter Account ID", 1000, 9999);
    boolean found = false;
    for (int i = 0; i < accounts.length; i++) {
        if (accounts[i] != null && accounts[i].getAccountNumber() == id) {
            //Get the amount using standard float input
            System.out.print("Enter Withdraw Amount: ");
            float amount = input.nextFloat();

            accounts[i].withdraw(amount, new Date(2026, 2, 4));
            found = true;
        }
    }
    if (!found) {
        System.out.println("Account ID " + id + " not found.");
    }
}
```

**How it works, step by step**

1. Find the account and read the amount.
2. Call `accounts[i].withdraw(...)`.

**Why it matters:** This is polymorphism. The driver does not check the type. The object knows which `withdraw` to run.

### 13. menuOption6()

Public `public void menuOption6()`

**What it does:** Deposits into any account.

```java
public void menuOption6() {
    int id = acceptNumberInBound("Enter Account ID", 1000, 9999);
    boolean found = false;

    for (int i = 0; i < accounts.length; i++) {
        if (accounts[i] != null && accounts[i].getAccountNumber() == id) {
            System.out.print("Enter Deposit Amount: ");
            accounts[i].deposit(input.nextFloat(), new Date(2026, 2, 3));
            found = true;
        }
    }
    if (!found) {
        System.out.println("Account ID: " + id + " does not exist.");
    } else {
        System.out.println("Deposit Successful.");
    }
}
```

**How it works, step by step**

1. Find the account, read the amount and call `deposit`.
2. Print success or "does not exist" from the flag.

### 14. menuOption7()

Public `public void menuOption7()`

**What it does:** Transfers between two accounts.

```java
public void menuOption7() {
    // Get the IDs using my safe method (acceptNumberInBound)
    int senderID = acceptNumberInBound("Enter Sender Account ID", 1000, 9999);
    int receiverID = acceptNumberInBound("Enter Receiver Account ID", 1000, 9999);

    // create placeholders for the actual account objects
    BankAccount sender = null;
    BankAccount receiver = null;

    //search the array for both accounts (sender and receiver)
    for (int i = 0; i < accounts.length; i++) {
        if (accounts[i] != null) {
            if (accounts[i].getAccountNumber() == senderID) {
                sender = accounts[i];
            }
            if (accounts[i].getAccountNumber() == receiverID) {
                receiver = accounts[i];
            }
        }
    }
    // If both account numbers were found, proceed with the transfer
    if (sender != null && receiver != null) {
        System.out.print("Enter Transfer Amount: ");
        float amount = input.nextFloat();

        // This calls the transfer method in the parent class
        // 'receiver' is passed in as the 'otherAccount' of the transfer method
        sender.transfer(amount, receiver, new Date(2026, 2, 4));

        System.out.println("$" + amount + " transfer successful from " + senderID + " to " + receiverID);
    } else {
        System.out.println("One or both accounts not found.");
    }
}
```

**How it works, step by step**

1. Read both account numbers and find both objects.
2. If both exist, read the amount and call `sender.transfer(...)`.

**Why it matters:** The success line is printed even when `transfer` refuses the amount.
