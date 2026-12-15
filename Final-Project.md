A client/server program for a SQL Server `Songs` database. The user works in a Swing window, the window sends text commands over a socket, and the server runs the SQL.

The submitted code is in [`final-project/submitted`](https://github.com/hossain8078/Programming_Concept_Java/tree/main/final-project/submitted).

## Classes

Select a class to see its fields, methods and code, with notes on how each method works.

| Class | Side | Responsibility |
| --- | --- | --- |
| [GUIClient](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-GUIClient) | Client | The window with the text boxes and four buttons |
| [Client](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Client) | Client | Builds commands, sends them and reads the reply |
| [Server](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Server) | Server | Accepts clients and gives each one to the thread pool |
| [ProcessSQL](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-ProcessSQL) | Server | Reads one command and picks the service |
| [Service and the four SQL services](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Services) | Server | Splits the command, calls the DAO and sends the reply |
| [SongDAO](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-SongDAO) | Server | All the SQL |
| [Song and LoggerUtil](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Song-And-LoggerUtil) | Both / Server | The data object, and the log file |

## Class diagram

```mermaid
classDiagram
    class GUIClient {
        +setGoodMessage(text)
        +setBadError(text)
    }
    class Client {
        -currentID : int
        +sendCommand(command)
        +sendToGUI(command)
    }
    class Server {
        -server : ServerSocket
        -responses : ExecutorService
        +start()
    }
    class ProcessSQL {
        +run()
    }
    class Runnable {
        <<interface>>
    }
    class Service {
        <<abstract>>
        command : String
        +doWork()*
    }
    class SongDAO {
        +getSongById(id) Song
        +insertSong(s)
        +updateSongById(s)
        +deleteSongById(id)
    }
    GUIClient *-- Client
    Client ..> Server : text commands, port 3202
    Server ..> ProcessSQL : one per client
    Runnable <|.. ProcessSQL
    ProcessSQL ..> Service : creates
    ProcessSQL ..> LoggerUtil : logs
    Service <|-- SQLSelectService
    Service <|-- SQLInsertService
    Service <|-- SQLUpdateService
    Service <|-- SQLDeleteService
    SQLSelectService ..> SongDAO
    SQLInsertService ..> SongDAO
    SQLUpdateService ..> SongDAO
    SQLDeleteService ..> SongDAO
    SongDAO ..> Song
```

## How a lookup works

```mermaid
sequenceDiagram
    participant G as GUIClient
    participant C as Client
    participant S as Server
    participant P as ProcessSQL (pool thread)
    participant V as SQLSelectService
    participant D as SongDAO
    G->>C: sendCommand("#select|4")
    C->>S: open socket 127.0.0.1:3202
    S->>P: responses.execute(p)
    C->>P: "#select|4"
    P->>P: LoggerUtil.logCommand
    P->>V: doWork()
    V->>D: getSongById(4)
    D-->>V: Song
    V-->>C: "4|title|artist|album|year|genreId"
    C->>G: fill the text boxes, "Lookup successful"
```

1. I press **Lookup** and type an ID. `GUIClient` asks `Client` to build `#select|4`.
2. `Client` opens a new socket and sends the text.
3. `Server` accepts it and gives it to a thread from the pool, then goes back to waiting.
4. `ProcessSQL` reads the command, logs it and creates a `SQLSelectService`.
5. The service gets the song from `SongDAO` and sends it back as one line of text.
6. `Client` splits the line and fills the window. Both sides close the connection.

Insert, update and delete follow the same path. Their reply is only a message.

## Commands

Everything between client and server is a `String` sent with object streams. The parts are separated by `|`.

| Command | Format | Reply |
| --- | --- | --- |
| Lookup | `#select\|id` | `id\|title\|artist\|album\|year\|genreId`, with ID 0 when it is not found |
| Insert | `#insert\|title\|artist\|album\|year\|genreId` | `Song inserted successfully` |
| Update | `#update\|id\|title\|artist\|album\|year\|genreId` | `Song updated successfully` |
| Delete | `#delete\|id` | `Song Deleted Successfully` |

Insert has no ID because the `Songs` table creates it with `IDENTITY`.

## Versions in the repo

| Folder | What it is |
| --- | --- |
| `submitted` | What I handed in, with the original `.zip`. The wiki explains this one. |
| `class-walkthrough` | The version built step by step with the instructor |
| `drafts/draft-with-comments` | Almost the same as `submitted`, but `Client.java` is missing |
| `drafts/draft-without-comments` | Almost the same as `class-walkthrough`, but `Client.java` is missing |
| `instructor-starter` | The starter code: `Client`, `GUIClient`, `Song` and `SongDAO` |
