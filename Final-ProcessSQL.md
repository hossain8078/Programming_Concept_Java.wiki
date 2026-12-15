Part of the [final project](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Project).

## Method index

- [`public ProcessSQL(Socket connection)`](#1-processsql)
- [`public void run()`](#2-run)

## ProcessSQL

`class implements Runnable` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/final-project/submitted/src/finalproject/ProcessSQL.java)

**What it is:** The work for one client request.

**Its job:** Reads the command, logs it, and gives it to the right service.

**Who uses it:** `Server.start()` creates one for each client and the thread pool runs it.

| Field | Meaning |
| --- | --- |
| `connection` | The socket of this client. |
| `output, input` | Object streams for this client. |
| `command` | The text the client sent. |

### 1. ProcessSQL()

Constructor `public ProcessSQL(Socket connection)`

**What it does:** Saves the socket.

```java
public ProcessSQL(Socket connection)
{
    this.connection = connection;
}
```

**How it works, step by step**

1. The real work waits until a pool thread calls `run()`.

### 2. run()

Override `public void run()`

**What it does:** Handles the request from start to end.

```java
@Override
public void run()
{
    try
    {
        //establish io connections (create output stream, flush it and then create input stream)
        output = new ObjectOutputStream(connection.getOutputStream());
        output.flush();
        input = new ObjectInputStream(connection.getInputStream());

        //read command from client
        command = (String)input.readObject();

        //write command to log file
        LoggerUtil.logCommand(command);

        //choose service based on command type
        if(command.indexOf("#select") == 0)
        {
            Service s = new SQLSelectService(command, output);
            s.doWork();
        }
        else if(command.indexOf("#update") == 0)
        {
            Service s = new SQLUpdateService(command, output);
            s.doWork();
        }
        else if(command.indexOf("#insert") == 0)
        {
            Service s = new SQLInsertService(command, output);
            s.doWork();
        }
        else if(command.indexOf("#delete") == 0)
        {
            Service s = new SQLDeleteService(command, output);
            s.doWork();
        }

        //close connection
        connection.close();
    }
    catch(Exception e)
    {
        System.out.println("error in process");
    }
}
```

**How it works, step by step**

1. Create the output stream first and flush it, then create the input stream.
2. Read the command and cast it to `String`.
3. Write it to the log.
4. `indexOf("#select") == 0` means the command starts with `#select`.
5. Create the matching service and call `doWork()`.
6. Close the connection.

**Why it matters:** The order of the streams matters. `ObjectInputStream` waits for a header that the other side sends when it creates its `ObjectOutputStream`. If both sides created the input first, they would wait for each other forever.

All four services are stored in a variable of type `Service`. This is the same polymorphism as the accounts in [Lab 5](https://github.com/hossain8078/Programming_Concept_Java/wiki/Lab-5-Abstract-Accounts).
