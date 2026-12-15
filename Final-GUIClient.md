Part of the [final project](https://github.com/hossain8078/Programming_Concept_Java/wiki/Final-Project).

The layout was made with the NetBeans form editor, so `initComponents()` is generated code and I do not edit it by hand. `GUIClient.form` is the file the editor opens.

## Method index

- [`public GUIClient()`](#1-guiclient)
- [`public void setBadError(String text)`](#2-setbaderror)
- [`public void setGoodMessage(String text)`](#3-setgoodmessage)
- [`private void btnSelectActionPerformed(java.awt.event.ActionEvent evt)`](#4-btnselectactionperformed)
- [`private void btnUpdateActionPerformed(java.awt.event.ActionEvent evt)`](#5-btnupdateactionperformed)
- [`private void btnInsertActionPerformed(java.awt.event.ActionEvent evt)`](#6-btninsertactionperformed)
- [`private void btnDeleteActionPerformed(java.awt.event.ActionEvent evt)`](#7-btndeleteactionperformed)

## GUIClient

`class extends JFrame, with main` · [source](https://github.com/hossain8078/Programming_Concept_Java/blob/main/final-project/submitted/src/finalproject/GUIClient.java)

**What it is:** The window of the program.

**Its job:** Shows the song fields, reads the buttons and displays messages.

**Who uses it:** I run this class after the server.

| Field | Meaning |
| --- | --- |
| `client` | The `Client` that talks to the server. |
| `txtTitle, txtArtist, txtAlbum, txtYear` | The text boxes. |
| `comboGenre` | The genre list. |
| `btnSelect, btnUpdate, btnInsert, btnDelete` | Lookup, Update, Insert and Delete. |
| `lblError` | The message line. Green for success, red for an error. |

### 1. GUIClient()

Constructor `public GUIClient()`

**What it does:** Builds the window and fills the genre list.

```java
public GUIClient() {
    initComponents();

    //populate combobox on start
    comboGenre.addItem("R&B");
    comboGenre.addItem("Rock");
    comboGenre.addItem("Hip Hop");
    comboGenre.addItem("Country");
    comboGenre.addItem("Pop");
    comboGenre.addItem("Reggae");
}
```

**How it works, step by step**

1. `initComponents()` creates the controls.
2. Add six genres. The order must match the genre IDs 1 to 6 in the database.

### 2. setBadError()

Public `public void setBadError(String text)`

**What it does:** Shows a red message.

```java
public void setBadError(String text) {
    lblError.setOpaque(true);
    lblError.setForeground(Color.red);
    lblError.setBackground(new Color (0,0,120));//To display message on dark blue background
    this.lblError.setText(text);
}
```

**How it works, step by step**

1. `setOpaque(true)` is needed, or the background colour of a label does not show.
2. Set the colours and the text.

### 3. setGoodMessage()

Public `public void setGoodMessage(String text)`

**What it does:** Shows a green message.

```java
public void setGoodMessage(String text)
{
     lblError.setOpaque(true);
    lblError.setForeground(Color.green);
    lblError.setBackground(new Color (0,0,120));//To display message on dark background
    this.lblError.setText(text);
}
```

**How it works, step by step**

1. Same as above with green text.

### 4. btnSelectActionPerformed()

Private `private void btnSelectActionPerformed(java.awt.event.ActionEvent evt)`

**What it does:** Runs when I press Lookup.

```java
private void btnSelectActionPerformed(java.awt.event.ActionEvent evt) {
   //popup asking for id to search
    String id = JOptionPane.showInputDialog("Enter id to lookup");
    //create lookup command
    String command = client.createLookupCommand("#select", Integer.parseInt(id));
    //send command to server
    client.sendCommand(command);
}
```

**How it works, step by step**

1. Ask for the ID in a pop-up.
2. Build the `#select` command and send it.

**Why it matters:** This one has no `try / catch`, so Cancel or a letter causes an error in the console. The other three buttons catch it.

### 5. btnUpdateActionPerformed()

Private `private void btnUpdateActionPerformed(java.awt.event.ActionEvent evt)`

**What it does:** Runs when I press Update.

```java
private void btnUpdateActionPerformed(java.awt.event.ActionEvent evt) {
    // TODO add your handling code here:
    try {
        String command = client.createUpdateCommand(
        "#update",
        getTxtTitle(),
        getTxtArtist(),
        getTxtAlbum(),
        getTxtYear(),
        comboGenre.getSelectedIndex() + 1
        );
        client.sendCommand(command);
    } catch (Exception e) {
        setBadError("Invalid input for update");
    }
}
```

**How it works, step by step**

1. Read the text boxes.
2. `getSelectedIndex() + 1` turns the list position into the genre ID.
3. Build the command and send it.

### 6. btnInsertActionPerformed()

Private `private void btnInsertActionPerformed(java.awt.event.ActionEvent evt)`

**What it does:** Runs when I press Insert.

```java
private void btnInsertActionPerformed(java.awt.event.ActionEvent evt) {
    // TODO add your handling code here:
    try {
        String command = client.createInsertCommand(
        "#insert",
        getTxtTitle(),
        getTxtArtist(),
        getTxtAlbum(),
        getTxtYear(),
        comboGenre.getSelectedIndex() + 1
        );
        client.sendCommand(command);
    } catch (Exception e) {
        setBadError("Invalid input for insert");
    }
}
```

**How it works, step by step**

1. Same as update, but without an ID.

### 7. btnDeleteActionPerformed()

Private `private void btnDeleteActionPerformed(java.awt.event.ActionEvent evt)`

**What it does:** Runs when I press Delete.

```java
private void btnDeleteActionPerformed(java.awt.event.ActionEvent evt) {
    // TODO add your handling code here:
    try {
        String id = JOptionPane.showInputDialog("Enter ID to delete");
        String command = client.createDeleteCommand(
        "#delete",
        Integer.parseInt(id)
        );
        client.sendCommand(command);
    } catch (Exception e) {
        setBadError("Invalid input for delete");
    }
}
```

**How it works, step by step**

1. Ask for the ID in a pop-up.
2. Build `#delete` and send it.
3. If the input is not a number, show the message.
