**Concepts:** JDBC, SQL Server, the DAO pattern, `ArrayList`, CRUD

The first program that uses a database. It shows a console menu for a `Songs` table. The [final project](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Project) uses the same idea with a network and a GUI added.

```mermaid
flowchart LR
    U["User"] --> D["SongDriver<br/>menu"]
    D --> A["SongDAO<br/>all the SQL"]
    A -->|"JDBC"| DB[("SQL Server<br/>Songs table")]
    A -->|"Song objects"| D
```

**DAO** means Data Access Object. All the SQL stays in `SongDAO`, so the menu class does not know anything about the database.

To run it you need SQL Server and the JDBC driver. See [How to run](https://github.com/hossain8078/Programming_Concept_Java/wiki/How-To-Run).

## Method index

**Song**

- [`public Song(int id, String title, String artist, int releaseYear, int genreId, String album)`](#1-song)

**SongDAO**

- [`public ArrayList getSongs()`](#2-getsongs)
- [`public Song getSongById(int id)`](#3-getsongbyid)
- [`public void updateSongById(Song s)`](#4-updatesongbyid)
- [`public void deleteSong (int id)`](#5-deletesong)

**SongDriver**

- [`public void run()`](#6-run)
- [`public void processChoice(int choice)`](#7-processchoice)
- [`public void displayAllSongs()`](#8-displayallsongs)
- [`public void getSongById()`](#9-getsongbyid)
- [`public void updateSongbyId()`](#10-updatesongbyid)
- [`public void DeleteSongbyId()`](#11-deletesongbyid)

## Song

`class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-7-song-database/src/songprogram/Song.java)

**What it is:** One row of the `Songs` table as an object.

**Its job:** Holds the data. It has only constructors, getters and setters.

**Who uses it:** `SongDAO` creates it and `SongDriver` displays it.

| Field | Meaning |
| --- | --- |
| `id` | Primary key. |
| `title, artist, album` | Text columns. |
| `releaseYear` | Year as a number. |
| `genreId` | Number of the genre. |

### 1. Song()

Constructor `public Song(int id, String title, String artist, int releaseYear, int genreId, String album)`

**What it does:** Creates a song with its ID, for a song that is already in the table.

```java
public Song(int id, String title, String artist, int releaseYear, int genreId, String album) {
    this.id = id;
    this.title = title;
    this.artist = artist;
    this.releaseYear = releaseYear;
    this.genreId = genreId;
    this.album = album;
}
```

**How it works, step by step**

1. Copy the six values.

**Why it matters:** A second constructor without `id` is for a new song, because the database creates the ID.

## SongDAO

`class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-7-song-database/src/songprogram/SongDAO.java)

**What it is:** The only class that talks to the database.

**Its job:** Opens a connection, runs one SQL statement and closes the connection.

**Who uses it:** `SongDriver`.

`getConnection()` loads the Microsoft driver with `Class.forName`, builds the connection string for `localhost:1434` and the `Songs` database, and returns the `Connection`. If it fails it prints the error and returns `null`. Change the user and password in that method to match your own SQL Server.

### 2. getSongs()

Public `public ArrayList getSongs()`

**What it does:** Returns all songs.

```java
public ArrayList getSongs()
{
    ArrayList songs= new ArrayList();
    //Establish connection with the database
    Connection conn = getConnection();
    try {
    //create an sql statement
    Statement stmt= conn.createStatement();
    String query="SELECT id, title, artist, releaseYear, genreId, album FROM Songs";
    //send that sql statement
    ResultSet rs=stmt.executeQuery(query);
    //parse the results
    //it will  read every data rest, every time any data left it will loop
    while(rs.next())
    {
      // store the data from the result set as a Song object
        Song s = new Song(rs.getInt(1),//id
                rs.getString(2),// title
                rs.getString(3),//artist
                rs.getInt(4),//Release Year
                rs.getInt(5),//genreId
                rs.getString(6));//album
        //add the song to the ArrayList
        songs.add(s);
    }
    //close the connection with the database
    conn.close();
    } catch (SQLException sqle) {
        System.out.println("There was an error with the SQL sent to the server"+
                "When retriving all songs");
        sqle.printStackTrace();
    }
    catch(Exception e)
    {
        System.out.println("There was an unknown error"+
                "When retreiving all songs");
        e.printStackTrace();
    }
    return songs;
}
```

**How it works, step by step**

1. Open the connection and create a `Statement`.
2. `executeQuery` runs the SELECT and returns a `ResultSet`.
3. `rs.next()` moves to the next row and returns false when there are no more.
4. `rs.getInt(1)` reads column 1. JDBC columns start at 1, not 0.
5. Create a `Song` for each row and add it to the list.

### 3. getSongById()

Public `public Song getSongById(int id)`

**What it does:** Returns one song, or `null` if the ID does not exist.

```java
public Song getSongById(int id) {
    Song s = null;
    Connection conn = getConnection();
    try {
        Statement stmt = conn.createStatement();
        String query = "SELECT id, title, artist, releaseYear, genreId, album FROM Songs WHERE id=" + id;
        ResultSet rs = stmt.executeQuery(query);
        if (rs.next()) {
            s = new Song(
                    Integer.parseInt(rs.getString(1)),//song id
                    rs.getString(2),//song title
                    rs.getString(3),//song artist
                    Integer.parseInt(rs.getString(4)), //song release year
                    Integer.parseInt(rs.getString(5)),//song genre id
                    rs.getString(6));//song album
        }
        conn.close();
    } catch (Exception e) {
        e.printStackTrace();
    }
    return s;
}
```

**How it works, step by step**

1. Run the SELECT with `WHERE id=`.
2. `if (rs.next())` is enough, because there can be only one row.

### 4. updateSongById()

Public `public void updateSongById(Song s)`

**What it does:** Updates every column of one song.

```java
public void updateSongById(Song s)
{
    // stablish a connection with the database
    Connection conn= getConnection();
    try
    {
    Statement stmt =conn.createStatement();
    // create a statement to send
    String query ="UPDATE Songs SET "+
            "title='"+s.getTitle()+"',"+
            "artist='"+s.getArtist()+"',"+
            "releaseYear='"+s.getReleaseYear()+"',"+
            "genreId="+s.getGenreId()+","+
            "album='"+s.getAlbum()+"'"+
            "WHERE id="+s.getId();
    //send our statement to the database. execute update is also for inserting and deleting
    stmt.executeUpdate(query);
    //close our statement with the database
    conn.close();
    }
    catch (Exception e)
    {
        e.printStackTrace();
    }
}
```

**How it works, step by step**

1. Build the UPDATE statement from the getters.
2. `executeUpdate` is for statements that change data: INSERT, UPDATE and DELETE.

**Why it matters:** The values are joined into the SQL as text, so a title like `Don't Stop` breaks the statement. A `PreparedStatement` would fix it. See [Known issues](https://github.com/hossain8078/Programming_Concept_Java/wiki/Known-Issues).

### 5. deleteSong()

Public `public void deleteSong (int id)`

**What it does:** Deletes one song by ID.

```java
public void deleteSong (int id){

    // establish a connection with the database
    Connection conn = getConnection();
    try{
        Statement stmt=conn.createStatement();
        //sql query to delete string
        String delete ="DELETE FROM Songs WHERE Id="+id;
        stmt.executeUpdate(delete);
        //close our statement with the database
        conn.close();
    }
    catch(Exception e){
        e.printStackTrace();
    }
}
```

**How it works, step by step**

1. Build the DELETE with the ID and run it with `executeUpdate`.

## SongDriver

`class with main` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/labs/lab-7-song-database/src/songprogram/SongDriver.java)

**What it is:** The console menu.

**Its job:** Reads the choice and calls the DAO.

**Who uses it:** I run this class.

| Field | Meaning |
| --- | --- |
| `songs` | The list from the last "display all". |
| `song` | The song I am working on. |
| `input` | Keyboard `Scanner`. |

### 6. run()

Public `public void run()`

**What it does:** Repeats the menu until the user chooses 5.

```java
public void run(){
    int choice =0;
    // while choice is not 5(exit), continue the loop
    while (choice!=5){
        choice = displayMenu();
    processChoice(choice);
    }
}
```

**How it works, step by step**

1. Show the menu and keep the choice.
2. Send it to `processChoice`.

**Why it matters:** `main` only creates the driver and calls `run()`, so the other methods do not have to be static.

### 7. processChoice()

Public `public void processChoice(int choice)`

**What it does:** Calls the method for each menu number.

```java
public void processChoice(int choice) {
    if (choice == 1) {
        displayAllSongs();
    } else if (choice == 2) {
        getSongById();
    } else if (choice == 3) {
        updateSongbyId();
    } else if (choice == 4) {
        DeleteSongbyId();
    } else if (choice == 5) {
        System.out.println("Exiting the program");
    } else {
        // This acts as the 'default' case
        System.out.println("Please try again");
    }
}
```

**How it works, step by step**

1. 1 display all, 2 get one, 3 update, 4 delete, 5 exit.

### 8. displayAllSongs()

Public `public void displayAllSongs()`

**What it does:** Prints the ID and title of every song.

```java
public void displayAllSongs() {
    // Local instance as per UML
    SongDAO dao = new SongDAO();
    songs = dao.getSongs();

    for (int i = 0; i < songs.size(); i++) {
        Song s = (Song) songs.get(i);
        System.out.println("ID: " + s.getId() + " | Title: " + s.getTitle());
    }
}
```

**How it works, step by step**

1. Get the list from the DAO.
2. The list has no type, so each item is cast with `(Song)`.

### 9. getSongById()

Public `public void getSongById()`

**What it does:** Finds one song and prints it.

```java
public void getSongById() {
    System.out.print("Enter Song ID: ");
    int id = input.nextInt();

    SongDAO dao = new SongDAO();
    song = dao.getSongById(id);

    if (song != null) {
        System.out.println("Found: " + song.getTitle() + " by " + song.getArtist());
    } else {
        System.out.println("Song not found.");
    }
}
```

**How it works, step by step**

1. Read the ID and ask the DAO.
2. Check for `null` before using the song.

### 10. updateSongbyId()

Public `public void updateSongbyId()`

**What it does:** Changes the title, artist and album of a song.

```java
public void updateSongbyId() {
    System.out.print("Enter Song ID to update: ");
    int id = input.nextInt();

    SongDAO dao = new SongDAO();
    song = dao.getSongById(id);

    if (song != null) {
        //to confirm old title with user
        System.out.println("Old Title: " + song.getTitle());
        // to promt user to input information of new song.
        System.out.print("Enter New Title: ");
        song.setTitle(input.next());

        System.out.print("Enter New Artist: ");
        song.setArtist(input.next());

        System.out.print("Enter New Album: ");
        song.setAlbum(input.next());

        dao.updateSongById(song);
        System.out.println("Update successful.");
    } else {
        System.out.println("Song not found.");
    }
}
```

**How it works, step by step**

1. Load the song first and show the old title.
2. Change the object with the setters.
3. Send the whole object to the DAO.

**Why it matters:** `input.next()` reads only one word, so a title with spaces does not work here.

### 11. DeleteSongbyId()

Public `public void DeleteSongbyId()`

**What it does:** Deletes a song by ID.

```java
public void DeleteSongbyId() {
    System.out.print("Enter Song ID to delete: ");
    int id = input.nextInt();

    SongDAO dao = new SongDAO();
    dao.deleteSong(id);
    System.out.println("Record deleted.");
}
```

**How it works, step by step**

1. Read the ID and call `deleteSong`.
2. It prints "Record deleted." without checking that the ID existed.
