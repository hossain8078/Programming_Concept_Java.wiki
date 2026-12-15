These are coursework submissions, so I keep the code as I handed it in and list here what I would change now.

| Where | What happens | How I would fix it |
| --- | --- | --- |
| Lab 1, withdraw | The driver prints "Withdraw Amount Successfull" even when the balance is too low | Let `withdraw` return true or false |
| Lab 3, deposit, withdraw and transfer | The driver calls `new Date(day, month, year)` but the constructor is year, month, day. A deposit on June 15, 2026 is saved as `15 6 2026`. | Swap the order. Lab 4 has the right order. |
| Labs 3 and 4, no data file | The program prints "File not found" and then stops with an error at the first menu option | Start with an empty array |
| Labs 5 and 6, transfer | A chequing account can not use its overdraft, and the success line is printed even when the transfer is refused | Let `withdraw` decide, and return the result |
| Labs 5 and 6, dates | Withdraw, deposit and transfer use a fixed date from February 2026 | Use `LocalDate.now()` |
| Lab 7 and final project, SQL | Values are joined into the SQL as text. A title with an apostrophe breaks it, and it is open to SQL injection. | Use `PreparedStatement` |
| Lab 7 and final project, login | The database login is written in the code | Read it from a config file or environment variable |
| Final project, replies | The server says the insert, update or delete was successful even if the SQL failed | Let the DAO report the error to the service |
| Final project, "Invalid ID" | `sendToGUI` shows "Invalid ID", but `sendCommand` then replaces it with "Lookup successful" | Set the success message only when a song was found |
| Final project, empty year | `Integer.parseInt` fails on the server and the connection is not closed, so the window waits for a reply that does not come | Check the year in the client, and close the connection in `finally` |
| Final project, the `\|` character | A title with `\|` in it is split in the wrong place | Send a `Song` object in place of text |
