**Concepts:** composition, validation, a reusable input method

In [Lab 1](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-1-Bank-Account) the last transaction date was a `String`. Here it is a `Date` object that I wrote. A `BankAccount` **has a** `Date`, which is composition.

```mermaid
classDiagram
    class BankAccount {
        -accountNumber : int
        -firstName : String
        -lastName : String
        -middleInit : char
        -balance : float
        -lastTransaction : Date
    }
    class Date {
        -day : int
        -month : int
        -year : int
        +setDay(day)
        +setMonth(month)
        +toString() String
    }
    BankAccount *-- Date : has a
```

The `submitted` and `revised` versions are the same except for one blank line in the driver.

In `BankAccount` only the type changes: `lastTransaction` and the date parameters of `deposit`, `withdraw` and `transfer` are now `Date`. The menu is the same as Lab 1.

## Method index

**Date**

- [`public Date(int day, int month, int year)`](#1-date)
- [`public void setDay(int day)`](#2-setday)
- [`public void setMonth(int month)`](#3-setmonth)
- [`public String toString()`](#4-tostring)

**BankAccountDriver**

- [`public int acceptNumberInBound(String prompt, int lower, int upper)`](#5-acceptnumberinbound)
- [`public void menuOption6()`](#6-menuoption6)

## Date

`class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-2-bank-account-with-date/revised/src/bankaccountwithdate/Date.java)

**What it is:** A simple date with day, month and year.

**Its job:** Stores a date and checks the day and month in its setters.

**Who uses it:** `BankAccount` stores one. The driver creates a new one for each transaction.

| Field | Meaning |
| --- | --- |
| `day, month, year` | The three parts of the date. |

### 1. Date()

Constructor `public Date(int day, int month, int year)`

**What it does:** Creates a date from day, month and year, in that order.

```java
public Date(int day, int month, int year) {
    this.month = month;
    this.day = day;
    this.year = year;
}
```

**How it works, step by step**

1. Copy the three parameters into the fields.

**Why it matters:** The constructor does not call the setters, so it does not validate. Also remember the order here: it is day, month, year. From Lab 3 it is year, month, day, and that caused a bug in Lab 3. See [Known issues](https://github.com/hossain8078/Programming_Concept_Java/wiki/Known-Issues).

### 2. setDay()

Setter `public void setDay(int day)`

**What it does:** Sets the day, but checks the month and leap year first.

```java
public void setDay(int day) {
    int[] days = {0, 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};

    //to check leap year
    if (month == 2 && day == 29 && (year % 400 == 0
            || (year % 4 == 0 && year % 100 != 0))) {
        this.day = day;
        System.out.println("day is valid");

    // to check day input is valid
    } else if (day < 1 || day > days[month]) {
        this.day = 1;
        System.out.println("day is not valid");
    } else {
        this.day = day;
        System.out.println("day is valid");
    }
}
```

**How it works, step by step**

1. `days` holds the last day of each month. Place 0 is not used, so `days[1]` is January.
2. If it is February 29, check the leap year rule: divisible by 400, or by 4 but not by 100.
3. If the day is less than 1 or more than the last day of the month, use 1.
4. Otherwise save the day.

**Why it matters:** The order matters. The leap year check must come first, or February 29 would be refused by the array check.

### 3. setMonth()

Setter `public void setMonth(int month)`

**What it does:** Sets the month if it is 1 to 12, and uses 1 if it is not.

```java
public void setMonth(int month) {
    //to  validate the month, only 1 - 12
    if (month >= 1 && month <= 12) {
        this.month = month;
    } else {
        // to take default value if month value is invalid or out of range
        this.month = 1;
    }
}
```

**How it works, step by step**

1. Check the range.
2. Save the month, or save 1 as the default.

### 4. toString()

Override `public String toString()`

**What it does:** Returns the date as text, for example `7/9/2023`.

```java
public String toString() {
    return day + "/" + month + "/" + year;
}
```

**How it works, step by step**

1. Join the three values with `/`.

**Why it matters:** Java calls this by itself when I print the object, so the driver can print `getLastTransaction()` directly.

## BankAccountDriver

`class with main` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-2-bank-account-with-date/revised/src/bankaccountwithdate/BankAccountDriver.java)

**What it is:** The same menu program as Lab 1.

**Its job:** Now it builds a `Date` from the numbers the user types.

**Who uses it:** I run this class.

### 5. acceptNumberInBound()

Public `public int acceptNumberInBound(String prompt, int lower, int upper)`

**What it does:** Keeps asking until the user types a number inside the range.

```java
public int acceptNumberInBound(String prompt, int lower, int upper) {
    int value = 0;
    boolean found = false;
    while (!found) {
        System.out.print(prompt + " (" + lower + "-" + upper + "): ");
        value = input.nextInt();
        input.nextLine();
        if (value >= lower && value <= upper) {
            found = true;
        } else {
            System.out.println("Please enter a number between " + lower + " and " + upper);
        }
    }
    return value;
}
```

**How it works, step by step**

1. Print the prompt with the range, for example `Enter Day (1-31):`.
2. Read the number, then `input.nextLine()` clears the rest of the line.
3. If it is inside the range, the loop ends.
4. If not, print the message and ask again.

**Why it matters:** One method checks the menu choice, the day and the month. I use it in every bank lab after this.

### 6. menuOption6()

Public `public void menuOption6()`

**What it does:** Transfers money, now with a `Date` object.

```java
public void menuOption6() {
    System.out.print("Enter Sender Account ID: ");
    int senderId = input.nextInt();
    System.out.print("Enter Receiver Account ID: ");
    int receiverId = input.nextInt();

    BankAccount sender = null;
    BankAccount receiver = null;

    //to check the validity of sender account and receiver account
    for (int i = 0; i < accounts.length; i++) {
        if (accounts[i] != null) {
            if (accounts[i].getAccountNumber() == senderId) {
                sender = accounts[i];
            }
            if (accounts[i].getAccountNumber() == receiverId) {
                receiver = accounts[i];
            }
        }
    }
    if (sender != null && receiver != null) {
        System.out.print("Enter Transfer Amount: ");
        float amt = input.nextFloat();
        // Call getNumberInBound method to prompt user to input day, month.
        int day = acceptNumberInBound("Enter Day", 1, 31);
        int month = acceptNumberInBound("Enter Month", 1, 12);

        // I did not use getNumberInBound method to prompt user for year, as year range is not given.
        System.out.print("Enter Year: ");
        int year = input.nextInt();
        Date transferDate = new Date(day, month, year);
        sender.transfer(amt, receiver, transferDate);
    } else {
        if (sender == null) {
            System.out.println("Sender account " + senderId + " not found.");
        }
        if (receiver == null) {
            System.out.println("Receiver account " + receiverId + " not found.");
        }
    }
}
```

**How it works, step by step**

1. Find the sender and the receiver.
2. Read the amount.
3. Read the day and month with `acceptNumberInBound`, then the year.
4. Create the `Date` and pass it to `transfer`.
5. If an account is missing, say which one.
