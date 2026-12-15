**Concepts:** the `Comparable` interface, `compareTo`, `Arrays.sort`

This is the [Lab 5](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-5-Abstract-Accounts) program with sorting. Accounts are displayed by account number and customers by customer ID. Only `BankAccount`, `Customer` and two menu options changed.

## Before and after

| Lab 5 order | Lab 6 order |
| --- | --- |
| 1005, 1001, 1003, 1006, 1002, 1008, 1009, 1010, 1004, 1007 | 1001, 1002, 1003, 1004, 1005, 1006, 1007, 1008, 1009, 1010 |

The [CI build](https://github.com/hossain8078/Programming_Concept_Java/wiki/CI-Build) runs this program and checks the order on every push.

## What compareTo must return

| Result | Meaning |
| --- | --- |
| 1 (positive) | this object comes after the other one |
| -1 (negative) | this object comes before the other one |
| 0 | same place |

## Method index

**BankAccount**

- [`public int compareTo(Object o)`](#1-compareto)

**Customer**

- [`public int compareTo(Object o)`](#2-compareto)

**BankAccountDriver**

- [`public void menuOption1()`](#3-menuoption1)
- [`public void menuOption2()`](#4-menuoption2)

## BankAccount

`abstract class implements Comparable` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-6-comparable-sorting/src/BankAccountProgram/BankAccount.java)

**What it is:** The Lab 5 account, now with an order.

**Its job:** Tells Java how to compare two accounts.

**Who uses it:** `Arrays.sort(accounts)` calls `compareTo`.

### 1. compareTo()

Override `public int compareTo(Object o)`

**What it does:** Compares two accounts by account number.

```java
@Override
public int compareTo(Object o) {
    if(o instanceof BankAccount bankAccount)
    {
    if (this.accountNumber > bankAccount.accountNumber) {
        return 1;
    }
    else if (this.accountNumber < bankAccount.accountNumber) {
        return -1;
    }
    else {
        return 0;
    }
    }
    return 0;
}
```

**How it works, step by step**

1. The parameter is an `Object`, so first check it is a `BankAccount`.
2. Return 1, -1 or 0 from the account numbers.
3. If it is some other type, return 0.

**Why it matters:** It is written in the parent, so chequing and savings accounts can be sorted together.

## Customer

`class extends Person implements Comparable` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-6-comparable-sorting/src/BankAccountProgram/Customer.java)

**What it is:** The customer, now with an order.

**Its job:** Tells Java how to compare two customers.

**Who uses it:** `Arrays.sort(customers)` calls `compareTo`.

### 2. compareTo()

Override `public int compareTo(Object o)`

**What it does:** Compares two customers by customer ID.

```java
@Override
public int compareTo(Object o) {
    if (o instanceof Customer customer) {
        if (this.customerId > customer.customerId) {
            return 1;
        } else if (this.customerId < customer.customerId) {
            return -1;
        } else {
            return 0;
        }
    }
    return 0;
}
```

**How it works, step by step**

1. Same steps as the account version, using `customerId`.

## BankAccountDriver

`class with main` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-6-comparable-sorting/src/BankAccountProgram/BankAccountDriver.java)

**What it is:** The Lab 5 menu.

**Its job:** Sorts before it displays.

**Who uses it:** I run this class.

### 3. menuOption1()

Public `public void menuOption1()`

**What it does:** Displays accounts in order of account number.

```java
public void menuOption1() {
    System.out.println("1. Chequing Accounts");
    System.out.println("2. Savings Accounts");
    System.out.println("3. All Accounts");
    int subMenu = acceptNumberInBound("Select Choice", 1, 3);

    float total=0;
    Arrays.sort(accounts);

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

                total+= accounts[i].getBalance();
            }
        }
    }
    System.out.printf("Total of displayed accounts: $%.2f\n", total);
}
```

**How it works, step by step**

1. Read the sub menu choice.
2. `Arrays.sort(accounts)` sorts the array itself, not a copy.
3. Print the accounts the same way as Lab 5.

### 4. menuOption2()

Public `public void menuOption2()`

**What it does:** Displays customers in order of customer ID.

```java
public void menuOption2() {

    Arrays.sort(customers);
    for (int i = 0; i < customers.length; i++) {
        if (customers[i] != null) {
            System.out.println(customers[i].getCustomerId()+" "+
                                customers[i].getLastName()+" "+
                                customers[i].getFirstName());
        }
    }
}
```

**How it works, step by step**

1. Sort the customers, then print the ID and name.

`ChequingAccount1.java` is an extra class that NetBeans generated while I was trying things. Its `withdraw` only throws an exception and the program never uses it.
