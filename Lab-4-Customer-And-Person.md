**Concepts:** inheritance, `super`, method overriding, composition together with inheritance

Before this lab the owner's name was inside `BankAccount`. Now a `Person` has the name, a `Customer` **is a** `Person` with an ID, and a `BankAccount` **has a** `Customer`.

```mermaid
classDiagram
    class Person {
        -firstName : String
        -lastName : String
        -middleInit : char
    }
    class Customer {
        -customerId : int
        +writeAsRecord() String
    }
    class BankAccount {
        -accountNumber : int
        -customer : Customer
        -balance : float
        -lastTransaction : Date
        +writeAsRecord() String
    }
    Person <|-- Customer : is a
    BankAccount *-- Customer : has a
    BankAccount *-- Date : has a
```

The data file from [Lab 3](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-3-File-Reading-Writing) gets one more value, the customer ID after the account number:

```text
1
1001 5 Danny Vito D 3200.5 2023 9 7
```

## Method index

**Person**

- [`public Person( String firstName, String lastName, char middleInit)`](#1-person)
- [`public String toString()`](#2-tostring)

**Customer**

- [`public Customer(int customerId, String firstName, String lastName,char middleInit)`](#3-customer)
- [`public String writeAsRecord()`](#4-writeasrecord)
- [`public String toString()`](#5-tostring)

**BankAccount**

- [`public BankAccount(int accountNumber, Customer customer, float balance, Date lastTransaction)`](#6-bankaccount)
- [`public String writeAsRecord ()`](#7-writeasrecord)

**FileHandler**

- [`public BankAccount[] getData(String fileName)`](#8-getdata)

**BankAccountDriver**

- [`public void menuOption3()`](#9-menuoption3)

## Person

`class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-4-customer-person-inheritance/src/BankAccountProgramFileHandler/Person.java)

**What it is:** The parent class. It only knows about names.

**Its job:** Holds the name fields that any kind of person needs.

**Who uses it:** `Customer` extends it.

| Field | Meaning |
| --- | --- |
| `firstName, lastName, middleInit` | Private, so `Customer` must use the getters to read them. |

### 1. Person()

Constructor `public Person( String firstName, String lastName, char middleInit)`

**What it does:** Saves the name.

```java
public Person( String firstName, String lastName, char middleInit)
{
    this.firstName=firstName;
    this.lastName=lastName;
    this.middleInit=middleInit;
}
```

**How it works, step by step**

1. Copy the three parameters into the fields.

### 2. toString()

Override `public String toString()`

**What it does:** Returns the name, last name first.

```java
public String toString()
{
    return lastName+" "+firstName +" "+ middleInit;
}
```

**How it works, step by step**

1. Join last name, first name and middle initial with spaces.

## Customer

`class extends Person` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-4-customer-person-inheritance/src/BankAccountProgramFileHandler/Customer.java)

**What it is:** A person who has a customer ID.

**Its job:** Adds the ID and reuses everything else from `Person`.

**Who uses it:** Each `BankAccount` holds one.

| Field | Meaning |
| --- | --- |
| `customerId` | The customer number. One customer can own several accounts. |

### 3. Customer()

Constructor `public Customer(int customerId, String firstName, String lastName,char middleInit)`

**What it does:** Creates a customer.

```java
public Customer(int customerId, String firstName, String lastName,char middleInit) {
    super(firstName, lastName, middleInit);
    this.customerId = customerId;
}
```

**How it works, step by step**

1. `super(...)` calls the `Person` constructor to save the name. It must be the first line.
2. Then save the customer ID here.

**Why it matters:** The name code is written only once, in the parent.

### 4. writeAsRecord()

Public `public String writeAsRecord()`

**What it does:** Returns the customer part of a file record.

```java
public String writeAsRecord() //Returns
{
    return customerId +" "+ getFirstName() +" "+ getLastName() +" "+ getMiddleInit();
}
```

**How it works, step by step**

1. Use the inherited getters, because the name fields are private in `Person`.

**Why it matters:** `BankAccount.writeAsRecord()` in this lab builds the line itself and does not call this one.

### 5. toString()

Override `public String toString()`

**What it does:** Returns the ID and name for display.

```java
public String toString()
{
 return customerId+" "+getFirstName()+" "+getLastName()+" "+getMiddleInit();
}
```

**How it works, step by step**

1. Replaces the version in `Person`.

**Why it matters:** When I print a `Customer`, Java uses this version and not the parent one.

## BankAccount

`class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-4-customer-person-inheritance/src/BankAccountProgramFileHandler/BankAccount.java)

**What it is:** The account, now with a `Customer` in place of three name fields.

**Its job:** Balance and transaction rules, same as Lab 3.

**Who uses it:** `FileHandler` and `BankAccountDriver`.

| Field | Meaning |
| --- | --- |
| `customer` | The owner of the account. |
| `accountNumber, balance, lastTransaction` | Same as before. |

### 6. BankAccount()

Constructor `public BankAccount(int accountNumber, Customer customer, float balance, Date lastTransaction)`

**What it does:** Creates an account from a ready `Customer` object.

```java
public BankAccount(int accountNumber, Customer customer, float balance, Date lastTransaction) {
    this.accountNumber = accountNumber;
    this.customer=customer;
    this.balance = balance;
    this.lastTransaction = lastTransaction;
}
```

**How it works, step by step**

1. Four parameters in place of six, because the name is inside the customer.

### 7. writeAsRecord()

Public `public String writeAsRecord ()`

**What it does:** Returns the account as one line for the file.

```java
public String writeAsRecord ()
{
    String result="";
    result =accountNumber+" "+
            customer.getCustomerId()+" "+
            customer.getFirstName()+" "+
            customer.getLastName()+" "+
            customer.getMiddleInit()+" "+
            balance+" "+
            lastTransaction.getYear()+" "+
            lastTransaction.getMonth()+" "+
            lastTransaction.getDay();
    return result;
}
```

**How it works, step by step**

1. The name comes from the customer: `customer.getFirstName()`.
2. The customer ID is written after the account number.

## FileHandler

`class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-4-customer-person-inheritance/src/BankAccountProgramFileHandler/FileHandler.java)

**What it is:** Same reader and writer as Lab 3.

**Its job:** `getData` now creates a `Customer` first and gives it to the account. `save` did not change.

**Who uses it:** `BankAccountDriver`.

### 8. getData()

Public `public BankAccount[] getData(String fileName)`

**What it does:** Reads the file, with the new customer ID.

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
            int customerId =input.nextInt();
            String firstName = input.next();// will read upto next space
            String lastName = input.next();
            char middleInit = input.next().charAt(0);//to indicate the first character
            float balance = input.nextFloat();
            Date lastTransaction = new Date(input.nextInt(),//year
                                            input.nextInt(),//Month
                                            input.nextInt());//Date
            // create an account
            Customer newCustomer= new Customer (customerId, firstName, lastName, middleInit);
            accounts[i] = new BankAccount(accountNum, newCustomer, balance, lastTransaction);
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

1. Read the account number, then the customer ID, then the name.
2. Create the `Customer`.
3. Create the `BankAccount` with that customer.

## BankAccountDriver

`class with main` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-4-customer-person-inheritance/src/BankAccountProgramFileHandler/BankAccountDriver.java)

**What it is:** The same eight menu options as Lab 3.

**Its job:** Reads the name through the customer.

**Who uses it:** I run this class.

### 9. menuOption3()

Public `public void menuOption3()`

**What it does:** Edits the customer of an account, including the ID.

```java
public void menuOption3() {
    // to show Submenu showing all existing accounts
    for (int i = 0; i < accounts.length; i++) {
        if (accounts[i] != null) {
            // to print a submenu for user containing all the accounts.
            System.out.println((i + 1) + "." + accounts[i].getAccountNumber() + ", " + accounts[i].getCustomer().toString());
        } else {
            System.out.println((i + 1) + "is not our account number");
        }
    }
    // call acceptNumberInBound to prompt user for a number between 1 and accounts.length (valid numbers of account in the array.
    int choice = acceptNumberInBound(" Enter a number", 1, accounts.length);

    //to provide sub menu for fields, I did not use getNumberInBound method to get user input this block
    // as option 8 and 1-3 are from seperate range.
    System.out.println("\n Please choose an option to edit");
    System.out.println("1.Customer ID");
    System.out.println("2.First Name");
    System.out.println("3.Last Name");
    System.out.println("4.Middle Initial");
    System.out.println("8.Cancel");
    int choice2 = input.nextInt();

    // to handle the specific field edit
    if(choice2==1) {
        System.out.println("Enter new customer ID: ");
        accounts[choice-1].getCustomer().setCustomerId(input.nextInt());
    } else if (choice2 == 2) {
        System.out.print("Enter new first name: ");
        accounts[choice - 1].getCustomer().setFirstName(input.next());
        System.out.println("First name updated.");
    } else if (choice2 == 3) {
        System.out.print("Enter new last name: ");
        accounts[choice - 1].getCustomer().setLastName(input.next());
        System.out.println("Last name updated.");
    } else if (choice2 == 4) {
        System.out.print("Enter new middle initial: ");
        accounts[choice - 1].getCustomer().setMiddleInit(input.next().charAt(0));
        System.out.println("Middle initial updated.");
    } else if (choice2 == 8) {
        System.out.println("Edit cancelled.");
    } else {
        System.out.println("Invalid field selection.");
    }
}
```

**How it works, step by step**

1. List the accounts and choose one with `acceptNumberInBound`.
2. Choose the field to edit.
3. `accounts[choice-1].getCustomer().setFirstName(...)`: get the account, then its customer, then change the name.

**Why it matters:** The account does not have a name any more, so every change goes through `getCustomer()`.

This lab also fixes the date order from Lab 3. The driver now calls `new Date(year, month, day)`, which matches the constructor.
