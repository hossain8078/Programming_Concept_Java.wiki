Part of the [final project](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Project).

## Method index

- [`public Server()`](#1-server)
- [`public void start()`](#2-start)
- [`public static void main(String[] args)`](#3-main)

## Server

`class with main` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/final-project/submitted/src/finalproject/Server.java)

**What it is:** The program that waits for clients.

**Its job:** Opens port 3202, accepts each client and hands it to a thread.

**Who uses it:** I start it before the client.

| Field | Meaning |
| --- | --- |
| `server` | The `ServerSocket` that listens. |
| `responses` | The thread pool (`ExecutorService`). |
| `HTTP_PORT` | 3202. It is only the name of the variable. The program does not use HTTP. |

### 1. Server()

Constructor `public Server()`

**What it does:** Opens the port and creates the pool.

```java
public Server()
{
    try
    {
        //create server socket with port and backlog size (waiting queue)
        server = new ServerSocket(HTTP_PORT, 100);
        //create thread pool (maximum 100 thread capacity, maximum 100 clients processed at the same time)
        responses = Executors.newFixedThreadPool(100);
    }
    catch(Exception e)
    {
        e.printStackTrace();
    }
}
```

**How it works, step by step**

1. `new ServerSocket(3202, 100)` listens on port 3202. Up to 100 clients can wait in the queue.
2. `newFixedThreadPool(100)` creates a pool that runs up to 100 clients at the same time.

**Why it matters:** If the port is already used, the error is printed but the program still goes on to `start()`, where it fails.

### 2. start()

Public `public void start()`

**What it does:** Accepts clients forever.

```java
public void start()
{
    try
    {
        //server will keep listening for clients
        while(true)
        {
            System.out.println("Waiting for client");
            ProcessSQL p = new ProcessSQL(server.accept());
            System.out.println("Client Connected");
            responses.execute(p);
        }
    }
    catch(Exception e)
    {
        e.printStackTrace();
    }
}
```

**How it works, step by step**

1. `server.accept()` stops and waits until a client connects, then returns its `Socket`.
2. Put the socket in a new `ProcessSQL` object.
3. `responses.execute(p)` runs it on a pool thread.
4. Loop back and wait for the next client.

**Why it matters:** The main thread never does SQL work, so a slow query for one client does not block the others.

### 3. main()

Static `public static void main(String[] args)`

**What it does:** Starts the server.

```java
public static void main(String[] args)
{
    Server s = new Server();
    s.start();
}
```

**How it works, step by step**

1. Create the server and call `start()`.
