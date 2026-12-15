Four short programs from class. The first three each show one idea. The last one is the instructor's example that the [final project](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Project) is built on.

| Exercise | Idea |
| --- | --- |
| [Derivation](#derivation) | Inheritance |
| [Composition](#composition) | One object holds other objects |
| [Animal Kingdom](#animal-kingdom) | Abstract class and interface |
| [GUI Songs client/server](#gui-songs-clientserver) | Swing, sockets and JDBC together |

## Derivation

[`in-class/derivation`](https://github.com/hossain8078/Programming_Concept_Java/tree/main/in-class/derivation)

`Student` and `Employee` both extend `Person`. The name is in `Person`, and each child adds its own fields. This is the practice for [Lab 4](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-4-Customer-And-Person).

```mermaid
classDiagram
    Person <|-- Student
    Person <|-- Employee
    class Person {
        -firstName
        -lastName
        -middleInit
    }
    class Student {
        -id
        -programName
        -Score
    }
    class Employee {
        -id
        -position
    }
```

The `Employee` constructor calls the parent constructor first:

```java
public Employee (String firstName, String lastName, char middleInit,
        int id, String position)
{
    // super calls the constructor of the parent class
    super (firstName, lastName, middleInit);// super call the constructor of parent class
    this.id =id;
    this.position=position;
}
```

1. `super(...)` runs the `Person` constructor, which saves the name.
2. Then the two new fields are saved.

`Employee` also overrides `toString()`, so the two objects print differently:

```text
Person: Barclay,Mike J.
Employee1001:Vance,Michael
```

## Composition

[`in-class/composition`](https://github.com/hossain8078/Programming_Concept_Java/tree/main/in-class/composition)

A `Student` **has** up to five `Course` objects in an array.

```java
public void enroll (int index, Course course){

    courses[index]=course;
}

public Course getCourseByIndex(int index) {
    Course result= new Course();//creating a new object called result
    result =courses [index];//assigning result to be equal to a course at te five index
    return result;

}
```

1. `enroll` puts a course in one place of the array.
2. `getCourseByIndex` gives the course back.

The main lesson is in the driver. `s1.getCourseByIndex(0).setCourseName("Alamgir")` changes the course **inside** the student, because the method returns the same object and not a copy. Output:

```text
The student Has been enrolled in: OOP with Java
The student Has been enrolled in: Alamgir
```

`Student` has no `toString()`, so printing it shows something like `compositionclass.Student@266474c2`. `Course` has one, so it prints `233:OOP with Java`.

## Animal Kingdom

[`in-class/animal-kingdom-interfaces`](https://github.com/hossain8078/Programming_Concept_Java/tree/main/in-class/animal-kingdom-interfaces)

`Dog`, `Cat` and `Fish` extend the abstract class `Animal` and implement the interface `Noisy`.

```mermaid
classDiagram
    class Animal {
        <<abstract>>
        -name : String
        +makeNoise()*
    }
    class Noisy {
        <<interface>>
        +isNoisy : boolean
        +makeNoise()
    }
    Animal <|-- Dog
    Animal <|-- Cat
    Animal <|-- Fish
    Noisy <|.. Dog
    Noisy <|.. Cat
    Noisy <|.. Fish
```

| | Abstract class `Animal` | Interface `Noisy` |
| --- | --- | --- |
| Can have fields | Yes, `name` | Only constants, `isNoisy` |
| Can have a constructor | Yes | No |
| How many can a class use | One, with `extends` | Many, with `implements` |
| Methods | With or without a body | `makeNoise()` has no body |

Each animal writes its own `makeNoise()`. `Dog` also has `fetch()` and `Cat` has `purr()`. There is no `main` in this exercise, so it only compiles.

## GUI Songs client/server

[`in-class/gui-songs-client-server`](https://github.com/hossain8078/Programming_Concept_Java/tree/main/in-class/gui-songs-client-server)

This is the instructor's example, not my own code. A Swing window asks a server for a song, and the server reads it from SQL Server.

It supports only `#select` and `#update`. Compared with it, my final project:

- adds `#insert` and `#delete`
- sends a reply after every command. Here, `#update` sends nothing back, so the client shows an error even when the update worked
- updates all five columns. Here, `updateSong` skips the year and the genre
- handles an ID that does not exist. Here, the server stops with an error
- writes every command to a log file

`GUIServer` is only a window with Start and Stop buttons. The buttons are not connected to anything.
