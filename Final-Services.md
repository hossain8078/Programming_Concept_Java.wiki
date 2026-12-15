Part of the [final project](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Project).

There is one service class for each command. They all extend `Service`, split the text command, call `SongDAO` and send a reply.

| Class | Command | Parts after split | DAO method |
| --- | --- | ---: | --- |
| `SQLSelectService` | `#select` | 2 | `getSongById` |
| `SQLInsertService` | `#insert` | 6 | `insertSong` |
| `SQLUpdateService` | `#update` | 7 | `updateSongById` |
| `SQLDeleteService` | `#delete` | 2 | `deleteSongById` |

**About `split("\\|", 2)`:** in a regular expression `|` means "or", so it is written `\\|` to mean the real character. The number is the maximum number of parts.

## Method index

**Service**

- [`public abstract void doWork()`](#1-dowork)

**SQLSelectService**

- [`public void doWork()`](#2-dowork)

**SQLInsertService**

- [`public void doWork()`](#3-dowork)

**SQLUpdateService**

- [`public void doWork()`](#4-dowork)

**SQLDeleteService**

- [`public void doWork()`](#5-dowork)

## Service

`abstract class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/final-project/submitted/src/finalproject/Service.java)

**What it is:** The parent of the four services.

**Its job:** Keeps the command and says that every service must have `doWork()`.

**Who uses it:** `ProcessSQL` uses this type for all services.

| Field | Meaning |
| --- | --- |
| `command` | The full text from the client. |

### 1. doWork()

Abstract method `public abstract void doWork()`

**What it does:** Each service writes its own version.

```java
public abstract void doWork();
```

**How it works, step by step**

1. No body here.

## SQLSelectService

`class extends Service` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/final-project/submitted/src/finalproject/SQLSelectService.java)

**What it is:** The service for the lookup command.

**Its job:** Finds a song and sends it back.

**Who uses it:** `ProcessSQL.run()`.

| Field | Meaning |
| --- | --- |
| `output` | The stream back to the client. |

### 2. doWork()

Override `public void doWork()`

**What it does:** Finds a song and sends it back.

```java
@Override
public void doWork()
{
    //split command into two parts (command and id)
    String[] commandArray = command.split("\\|", 2);
    //create DAO object
    SongDAO sd = new SongDAO();
    int id = Integer.parseInt(commandArray[1]);
    Song s = sd.getSongById(id);
    //convert song object into string response
    String command = s.getId() + "|" + s.getTitle() + "|" + s.getArtist() + "|" + s.getAlbum() + "|" + s.getReleaseYear() + "|" + s.getGenreId();

    try
    {
        //send response back to client
        output.writeObject(command);
        output.flush();
    }
    catch(Exception e)
    {
        System.out.println("error in select service");
    }
}
```

**How it works, step by step**

1. Split into the command and the ID.
2. Get the song from the DAO.
3. Join its values with `|` in the same order the client expects.
4. `writeObject` sends it and `flush` pushes it out now.

**Why it matters:** If the ID does not exist, the DAO returns an empty `Song` with ID 0. The client checks for 0 and shows "Invalid ID".

## SQLInsertService

`class extends Service` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/final-project/submitted/src/finalproject/SQLInsertService.java)

**What it is:** The service for the insert command.

**Its job:** Adds a new song.

**Who uses it:** `ProcessSQL.run()`.

| Field | Meaning |
| --- | --- |
| `output` | The stream back to the client. |

### 3. doWork()

Override `public void doWork()`

**What it does:** Adds a new song.

```java
@Override
public void doWork()
{
    //split command into the number of parts whatever I need
    String[] commandArray = command.split("\\|",6);
    SongDAO sd = new SongDAO();

    Song s = new Song(commandArray[1], commandArray[2], commandArray[3], Integer.parseInt(commandArray[4]), Integer.parseInt(commandArray[5]));

    sd.insertSong(s);

    try
    {
        output.writeObject("Song inserted successfully");
        output.flush();
    }
    catch(Exception e)
    {
        System.out.println("Error in inserting message");
    }
}
```

**How it works, step by step**

1. Split into 6 parts.
2. Create a `Song` with the constructor that has no ID.
3. Call the DAO and send the success message.

**Why it matters:** Part 0 is the command itself, so the data starts at `commandArray[1]`.

## SQLUpdateService

`class extends Service` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/final-project/submitted/src/finalproject/SQLUpdateService.java)

**What it is:** The service for the update command.

**Its job:** Changes an existing song.

**Who uses it:** `ProcessSQL.run()`.

| Field | Meaning |
| --- | --- |
| `output` | The stream back to the client. |

### 4. doWork()

Override `public void doWork()`

**What it does:** Changes an existing song.

```java
@Override
public void doWork()
{
    //split command into maximum 7 parts
    String[] commandArray = command.split("\\|", 7);
    SongDAO sd = new SongDAO();

    Song s = new Song(Integer.parseInt(commandArray[1]), commandArray[2], commandArray[3], commandArray[4], Integer.parseInt(commandArray[5]), Integer.parseInt(commandArray[6]));

    sd.updateSongById(s);

    try
    {
        output.writeObject("Song updated successfully");
        output.flush();
    }
    catch(Exception e)
    {
        System.out.println("Error in updating song data");
    }
}
```

**How it works, step by step**

1. Split into 7 parts, one more than insert because of the ID.
2. Create a `Song` with the ID.
3. Call the DAO and send the success message.

## SQLDeleteService

`class extends Service` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/final-project/submitted/src/finalproject/SQLDeleteService.java)

**What it is:** The service for the delete command.

**Its job:** Deletes a song.

**Who uses it:** `ProcessSQL.run()`.

| Field | Meaning |
| --- | --- |
| `output` | The stream back to the client. |

### 5. doWork()

Override `public void doWork()`

**What it does:** Deletes a song.

```java
@Override
public void doWork()
{
    //split command into maximum two parts.
    String[] commandArray = command.split("\\|", 2);
    SongDAO sd = new SongDAO();
    int id = Integer.parseInt(commandArray[1]);

    sd.deleteSongById(id);

    try
    {
        output.writeObject("Song Deleted Successfully");
        output.flush();
    }
    catch (Exception e)
    {
        System.out.println("Error in Deleting Message");
    }
}
```

**How it works, step by step**

1. Split into the command and the ID.
2. Call the DAO and send the success message.

**Why it matters:** For insert, update and delete, the DAO handles its own errors, so the success message is sent even if the SQL failed. See [Known issues](https://github.com/hossain8078/Programming_Concept_Java/wiki/Known-Issues).
