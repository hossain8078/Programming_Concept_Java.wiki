Two small classes from the [final project](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Project).

## Method index

**Song**

- [`public Song(String title, String artist, String album, int releaseYear, int genreId)`](#1-song)
- [`public String toString()`](#2-tostring)
- [`public String getFullInfo()`](#3-getfullinfo)

**LoggerUtil**

- [`public static void logCommand(String command)`](#4-logcommand)

## Song

`class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/final-project/submitted/src/finalproject/Song.java)

**What it is:** One song from the database.

**Its job:** Holds six values with getters and setters.

**Who uses it:** `SongDAO`, the services and `Client`. Each side builds its own `Song` from the text, the object itself is not sent.

| Field | Meaning |
| --- | --- |
| `id` | 0 means "no song". |
| `title, artist, album` | Text values. |
| `releaseYear, genreId` | Numbers. |

### 1. Song()

Constructor `public Song(String title, String artist, String album, int releaseYear, int genreId)`

**What it does:** Creates a new song without an ID, for insert.

```java
public Song(String title, String artist, String album, int releaseYear, int genreId)
{
    this.title = title;
    this.artist = artist;
    this.album = album;
    this.releaseYear = releaseYear;
    this.genreId = genreId;
}
```

**How it works, step by step**

1. Copy the five values. `id` stays 0.

**Why it matters:** Two constructors with different parameters is overloading. The other one has the ID first and is used for select and update.

### 2. toString()

Override `public String toString()`

**What it does:** Returns a short version with ID, title and artist.

```java
@Override
public String toString()
{
    return String.format("""
                         Id #%d
                         Title: %s
                         Artist: %s""", id, title, artist);
}
```

**How it works, step by step**

1. Fill a text block with `String.format`.

### 3. getFullInfo()

Public `public String getFullInfo()`

**What it does:** Returns all six values.

```java
public String getFullInfo()
{
    return String.format("""
                         Id: %d
                         Title: %s
                         Artist: %s
                         Release Year: %d
                         Genre Id: %d
                         Album: %s""", id, title, artist, releaseYear, genreId, album);
}
```

**How it works, step by step**

1. Same idea as `toString`, with every field.

## LoggerUtil

`class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/final-project/submitted/src/finalproject/LoggerUtil.java)

**What it is:** Writes a log of every command.

**Its job:** Adds one line to `server_log.txt` for each request.

**Who uses it:** `ProcessSQL.run()`.

### 4. logCommand()

Static `public static void logCommand(String command)`

**What it does:** Writes the time and the command to the file and the console.

```java
public static void logCommand(String command)
{
    try
    {
        //create timestamp for the log info.
        String timeStamp = new SimpleDateFormat("yyyyMMdd_HHmmss").format(Calendar.getInstance().getTime());
        //combine timestamp with command
        String log = timeStamp + " | " + command;
        //write to file (append mode)
        PrintWriter out = new PrintWriter(new FileWriter("server_log.txt", true));
        out.println(log);
        out.close();
        //also print to console
        System.out.println(log);
    }
    catch(Exception e)
    {
        System.out.println("error writing to log file");
    }
}
```

**How it works, step by step**

1. Make a timestamp like `20260427_170512`.
2. Join it with the command.
3. `new FileWriter(name, true)` adds to the end of the file and keeps the old lines.
4. Close the file, then print the same line.

**Why it matters:** It is `static`, so I can call `LoggerUtil.logCommand(...)` without creating an object.
