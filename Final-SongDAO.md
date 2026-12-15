Part of the [final project](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Project). It is the [Lab 7](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-7-Song-Database) DAO with insert added.

## Method index

- [`public ArrayList getSongs()`](#1-getsongs)
- [`public Song getSongById(int id)`](#2-getsongbyid)
- [`public void insertSong(Song s)`](#3-insertsong)
- [`public void updateSongById(Song s)`](#4-updatesongbyid)
- [`public void deleteSongById(int id)`](#5-deletesongbyid)

## SongDAO

`class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/final-project/submitted/src/finalproject/SongDAO.java)

**What it is:** The only class with SQL in it.

**Its job:** Every method opens a connection, runs one statement and closes the connection.

**Who uses it:** The four services.

`getConnection()` loads the Microsoft JDBC driver and connects to `localhost:1434`, database `Songs`. If it fails, it prints the error and returns `null`. Change the user and password in that method to match your own SQL Server.

### 1. getSongs()

Public `public ArrayList getSongs()`

**What it does:** Returns all songs.

```java
public ArrayList getSongs()
{
    //create arraylist to return songs to user
    ArrayList songs = new ArrayList();

    //establish a connection to the database
    Connection conn = getConnection();

    //create a resultset to store the data from our query
    ResultSet rs = null;
    try
    {
        //create an sql statement
        Statement stmt = conn.createStatement();

        //send an sql query to get the data we need and store the returned
        //data in our result set
        rs = stmt.executeQuery("SELECT id, title, artist, releaseYear, genreId, album FROM Songs");

        //parse the data that comes back into our arraylist
        while(rs.next())
        {
            //create a Song object to store a single record
            int id = Integer.parseInt(rs.getString(1));
            String title = rs.getString(2);
            String artist = rs.getString(3);
            int releaseYear = Integer.parseInt(rs.getString(4));
            int genreId = Integer.parseInt(rs.getString(5));
            String album = rs.getString(6);

            Song s = new Song(id, title, artist, album, releaseYear, genreId);

            //add the song to the arraylist to be returned
            songs.add(s);
        }

        //close connection to server
        conn.close();
    }
    catch(SQLException sqle)
    {
        System.out.println("There was a problem with the SQL when trying to get songs");
        sqle.printStackTrace();
    }
    catch(Exception e)
    {
        System.out.println("There was a problem trying to get songs");
        e.printStackTrace();
    }

    //return songs to user
    return songs;
}
```

**How it works, step by step**

1. Run the SELECT.
2. Create a `Song` for each row and add it to the list.
3. `SQLException` is caught before `Exception`, because the specific type must come first.

**Why it matters:** The final project window looks up one song at a time, so this method is not called.

### 2. getSongById()

Public `public Song getSongById(int id)`

**What it does:** Returns one song.

```java
public Song getSongById(int id)
{
    //create variable to return to user
    Song s = new Song();

    //establish a connection to the database
    Connection conn = getConnection();

    //create a resultset to store the data from our query
    ResultSet rs = null;
    try
    {
        //create an sql statement
        Statement stmt = conn.createStatement();

        //send an sql query to get the data we need and store the returned
        //data in our result set
        String query = "SELECT id, title, artist, releaseYear, genreId, album FROM Songs WHERE id=" + id;

        rs = stmt.executeQuery(query);

        //parse the data that comes back into our arraylist
        if(rs.next())
        {
            //create a Song object to store a single record
            int songId = Integer.parseInt(rs.getString(1));
            String title = rs.getString(2);
            String artist = rs.getString(3);
            int releaseYear = Integer.parseInt(rs.getString(4));
            int genreId = Integer.parseInt(rs.getString(5));
            String album = rs.getString(6);

            s = new Song(songId, title, artist, album, releaseYear, genreId);
        }

        //close connection to server
        conn.close();
    }
    catch(SQLException sqle)
    {
        System.out.println("There was a problem with the SQL when trying to get songs");
        sqle.printStackTrace();
    }
    catch(Exception e)
    {
        System.out.println("There was a problem trying to get songs");
        e.printStackTrace();
    }

    //return songs to user
    return s;
}
```

**How it works, step by step**

1. Start with an empty `Song`, so the ID is 0.
2. If a row comes back, replace it with the real song.
3. Return it.

**Why it matters:** Lab 7 returned `null` when nothing was found. Here it returns an empty song, so the service does not crash.

### 3. insertSong()

Public `public void insertSong(Song s)`

**What it does:** Adds a song.

```java
public void insertSong(Song s)
{
    //establish connection
    Connection conn = getConnection();

    try
    {
        //create a statement
        Statement stmt = conn.createStatement();

        //write a sql insert statement
        String insert = String.format("""
                                      INSERT INTO Songs(title, artist, album, releaseYear, genreId)
                                      VALUES('%s', '%s', '%s', %d, %d)""",
                                      s.getTitle(), s.getArtist(),
                                      s.getAlbum(), s.getReleaseYear(), s.getGenreId());

        //execute the statement
        stmt.executeUpdate(insert);

        //close the connection
        conn.close();
    }
    catch(SQLException sqle)
    {
        System.out.println("There was an error with the SQL when inserting song");
        sqle.printStackTrace();
    }
    catch(Exception e)
    {
        System.out.println("There was an error when inserting song");
        e.printStackTrace();
    }
}
```

**How it works, step by step**

1. `String.format` puts the values in place of `%s` (text) and `%d` (number).
2. The ID is not in the list, because SQL Server creates it.
3. Run it with `executeUpdate`.

**Why it matters:** `"""` is a text block. It lets the SQL go over several lines, and it needs Java 15 or newer.

### 4. updateSongById()

Public `public void updateSongById(Song s)`

**What it does:** Updates all columns of one song.

```java
public void updateSongById(Song s)
{
    //get connection to database
    Connection conn = getConnection();

    try
    {
        //make a statement
        Statement stmt = conn.createStatement();

        //create our update sql query
        String update = String.format("""
                                      UPDATE Songs SET Title = '%s',
                                      Artist = '%s',
                                      Album = '%s',
                                      ReleaseYear = %d,
                                      GenreId = %d
                                      WHERE id = %d""", s.getTitle(), s.getArtist(),
                                      s.getAlbum(), s.getReleaseYear(),
                                      s.getGenreId(), s.getId());

        //send our update sql query
        stmt.executeUpdate(update);

        //close connection to server
        conn.close();
    }
    catch(SQLException sqle)
    {
        System.out.println("An issue occured with the SQL when trying to update a song");
        sqle.printStackTrace();
    }
    catch(Exception e)
    {
        System.out.println("An issue occured when trying to update a song");
        e.printStackTrace();
    }
}
```

**How it works, step by step**

1. Build the UPDATE with `WHERE id`.
2. Run it and close the connection.

**Why it matters:** Without the `WHERE`, every song in the table would change.

### 5. deleteSongById()

Public `public void deleteSongById(int id)`

**What it does:** Deletes one song.

```java
public void deleteSongById(int id)
{
    //establish connection
    Connection conn = getConnection();

    try
    {
        //create a statement
        Statement stmt = conn.createStatement();

        //write a sql delete statement
        String delete = "DELETE FROM Songs WHERE id = "+id;

        //execute the statement
        stmt.executeUpdate(delete);

        //close the connection
        conn.close();
    }
    catch(SQLException sqle)
    {
        System.out.println("There was an error with the SQL when deleting song");
        sqle.printStackTrace();
    }
    catch(Exception e)
    {
        System.out.println("There was an error when deleting song");
        e.printStackTrace();
    }
}
```

**How it works, step by step**

1. Build the DELETE with the ID and run it.
