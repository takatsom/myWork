 ## Notes Application

🗒️ An interactive note-taking application in which you may view, store and delete notes from a specified collection.


## Project Overview
This is a Command-Line note-taking application in Java. It supports note-taking and persistent note management in a collection.

✅ **Key Features:**

- *Interactive Command-line interface* 
- *View, Add, and Delete notes*
- *Persistent Storage (separate file per collection)*
- *Help menu with usage instructions*

The program should run continuously and if you get stuck a help message will be displayed.
The program can be exited by selecting the exit option in the main menu.

## Installation Prerequisites

🛠️ Java 8 or later

## Usage and Example Commands

To run the program for the first time open command line in a new terminal and run:

```
javac Notes.java
java Notes [COLLECTION] 
```


📑 **View Notes**

Select *option 1* to view notes.
If no notes exist within the collection, a message will be displayed like below:

```
Select operation:

1. Show notes
2. Add a note
3. Delete a note
4. Exit

Enter operation: 
$> 1

Notes in collection: playlists
No notes in this collection.

```

📌 **Add a Note**

To add a note, select *option 2* and enter the note name when prompted.

```
Select operation:

1. Show notes
2. Add a note
3. Delete a note
4. Exit

$> 2

Please enter the note:
$> mellow moments

"mellow moments" added to playlists
```

🗑️ **Delete a Note**

To delete a note, select *option 3* and enter the note name when prompted. This action is not reversible.

```
Select operation:

1. Show notes
2. Add a note
3. Delete a note
4. Exit

$> 3

Select a note to delete:
1. mellow moments
2. jazzy blues
3. beachside ballads
4. rave vibes

$> 4

"rave vibes" deleted.
```

## Contributers

Lauri Musto\
Takatso Joanne Mohlakoana
