Part of the [final project](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Project).

## Method index

- [`public void connectToServer()`](#1-connecttoserver)
- [`public String createLookupCommand(String command, int id)`](#2-createlookupcommand)
- [`public String createUpdateCommand(String command, String title, String artist, String album, String year, int genreId)`](#3-createupdatecommand)
- [`public String createInsertCommand(String command, String title, String artist, String album, String year, int genreId)`](#4-createinsertcommand)
- [`public String createDeleteCommand(String command, int id)`](#5-createdeletecommand)
- [`public void sendCommand(String command)`](#6-sendcommand)
- [`public void disconnectFromServer()`](#7-disconnectfromserver)
- [`public void sendToGUI(String command)`](#8-sendtogui)

## Client

`class` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/final-project/submitted/src/finalproject/Client.java)

**What it is:** The network part of the client.

**Its job:** Builds the command text, sends it to the server and gives the answer to the window.

**Who uses it:** `GUIClient` has one, and passes itself in so this class can update the screen.

| Field | Meaning |
| --- | --- |
| `client, output, input` | The socket and its streams. |
| `gc` | The window. |
| `currentID` | ID of the last song looked up. The ID is not shown in the window, so it is kept here for update. It starts at -1. |

### 1. connectToServer()

Public `public void connectToServer()`

**What it does:** Connects to the server on this computer.

```java
public void connectToServer() {
    try {
        //establish where we want to connect
        client = new Socket(InetAddress.getByName("127.0.0.1"), 3202);
        //establish io pathways
        output = new ObjectOutputStream(client.getOutputStream());
        output.flush();
        input = new ObjectInputStream(client.getInputStream());

        System.out.println("Connected to server!");

    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

**How it works, step by step**

1. Open a socket to `127.0.0.1`, port 3202.
2. Create and flush the output stream, then create the input stream.

**Why it matters:** To use a server on another computer, change the address here.

### 2. createLookupCommand()

Public `public String createLookupCommand(String command, int id)`

**What it does:** Builds `#select|id`.

```java
public String createLookupCommand(String command, int id) {
    //select by id to look up a record
    return command + "|" + id;
}
```

**How it works, step by step**

1. Join the command and the ID with `|`.

### 3. createUpdateCommand()

Public `public String createUpdateCommand(String command, String title, String artist, String album, String year, int genreId)`

**What it does:** Builds the update command.

```java
public String createUpdateCommand(String command, String title, String artist, String album, String year, int genreId) {
    //update id|title|artist|album|year|genreId
    return command + "|" + getCurrentID() + "|" + title + "|" + artist + "|" + album + "|" + year + "|" + genreId;
}
```

**How it works, step by step**

1. Uses `getCurrentID()`, the last song that was looked up.

**Why it matters:** So I have to look up a song before I can update it.

### 4. createInsertCommand()

Public `public String createInsertCommand(String command, String title, String artist, String album, String year, int genreId)`

**What it does:** Builds the insert command, without an ID.

```java
public String createInsertCommand(String command, String title, String artist, String album, String year, int genreId) {
     //insert title|artist|album|year|genreId
    return command + "|" + title + "|" + artist + "|" + album + "|" + year + "|" + genreId;
}
```

**How it works, step by step**

1. Join the five values with `|`.

### 5. createDeleteCommand()

Public `public String createDeleteCommand(String command, int id)`

**What it does:** Builds `#delete|id`.

```java
public String createDeleteCommand(String command, int id) {
     // delete by id
    return command + "|" + id;
}
```

**How it works, step by step**

1. Join the command and the ID.

### 6. sendCommand()

Public `public void sendCommand(String command)`

**What it does:** Sends one command and handles the reply.

```java
public void sendCommand(String command) {
    try {
        //connect to server
        connectToServer();
        //send command
        output.writeObject(command);
        //get response back from server
        String messageIn = (String) input.readObject();
        //get sql info back from server if command is select
        if(command.indexOf("#select") == 0)
        {
        //display info in GUI
            sendToGUI(messageIn);
            gc.setGoodMessage("Lookup successful");
        }
        else
        {
            gc.setGoodMessage(messageIn);
        }
        //disconnect
        disconnectFromServer();
    } catch (Exception e) {
         //error in gui if failed
         gc.setBadError("Error Communicating with Server");
         System.out.println("send command didnt work");
    }
}
```

**How it works, step by step**

1. Connect to the server.
2. Send the command and wait for the answer.
3. For `#select`, fill the window. For the others, show the message.
4. Disconnect.
5. If anything fails, show "Error Communicating with Server".

**Why it matters:** Each button press opens a new connection and closes it after the reply.

### 7. disconnectFromServer()

Public `public void disconnectFromServer()`

**What it does:** Closes the socket.

```java
public void disconnectFromServer() {
    try {
        client.close();
    } catch (Exception e) {
        System.out.println("disconnect failed");
    }
}
```

**How it works, step by step**

1. Closing the socket also closes its streams.

### 8. sendToGUI()

Public `public void sendToGUI(String command)`

**What it does:** Fills the window with the song from the server.

```java
public void sendToGUI(String command) {

    //split response into parts
    String[] commandArray = command.split("\\|", 6);

    //create new song object
    Song s = new Song(Integer.parseInt(commandArray[0]), commandArray[1], commandArray[2], commandArray[3], Integer.parseInt(commandArray[4]), Integer.parseInt(commandArray[5]));
    //Check if invalid ID (not found)
    if (s.getId()==0)
    {
        gc.setBadError("Invalid ID");
        return;
    }
    //set current id we got from database
    setCurrentID(s.getId());
    //update GUI fiedls
    gc.setTxtTitle(s.getTitle());
    gc.setTxtArtist(s.getArtist());
    gc.setTxtAlbum(s.getAlbum());
    gc.setTxtYear("" + s.getReleaseYear());
    //protect combo box
    if (s.getGenreId()>0)
    {
    gc.setComboGenre(s.getGenreId() - 1); //-1 as combobox starts from 0
    }
}
```

**How it works, step by step**

1. Split the line into 6 parts and create a `Song`.
2. If the ID is 0, show "Invalid ID" and stop.
3. Save the ID for a later update.
4. Fill the text boxes.
5. Choose the genre. Genre IDs start at 1 and the list starts at 0, so subtract 1.

**Why it matters:** After "Invalid ID", `sendCommand` still goes on and shows "Lookup successful", so the error message is replaced. See [Known issues](https://github.com/hossain8078/Programming_Concept_Java/wiki/Known-Issues).
