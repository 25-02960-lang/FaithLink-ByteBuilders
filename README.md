# FaithLink

FaithLink is a Java console-based, choice-based romance story game. The player enters a name, meets four characters, and chooses replies during conversations. These choices affect relationship points and determine the ending.

The four romance characters are Aira, Liana, Kai, and Noah. The game does not ask for the player's gender, and every player can choose any character.

## Features

- Player name input
- Four romance characters
- Numbered dialogue choices
- Relationship points that can increase or decrease
- Romance, friendship, and independent endings
- Input checking for menu choices
- Option to play again

## How to Run

### Using Windows File Explorer

Double-click `run-faithlink.bat`.

### Using VS Code

1. Open the FaithLink project folder in VS Code.
2. Open the terminal.
3. Enter:

```powershell
.\run-faithlink.bat
```

The project requires Java 17 or newer.

## Project Structure

```text
FaithLink/
├── src/
│   ├── Main.java
│   ├── Player.java
│   ├── RomanceCharacter.java
│   ├── Aira.java
│   ├── Liana.java
│   ├── Kai.java
│   ├── Noah.java
│   ├── Choice.java
│   ├── ChoiceTone.java
│   └── Scene.java
├── out/
├── .gitignore
├── README.md
└── run-faithlink.bat
```

- `src` contains the Java source files.
- `out` contains compiled files and is created when the game is built.
- `run-faithlink.bat` compiles and runs the game on Windows.

## Main Classes

- **Main** controls the menus, story flow, input checking, and endings.
- **Player** stores the player's name and relationship points.
- **RomanceCharacter** is the abstract parent class of the characters.
- **Aira, Liana, Kai, and Noah** are character classes with their own responses.
- **Scene** stores a story scene and its choices.
- **Choice** stores a reply and applies its result.
- **ChoiceTone** lists the possible tones of a reply.

## OOP Principles

### 1. Encapsulation

Encapsulation means keeping data inside a class and controlling how it is accessed or changed.

In `Player.java`, the player's name and relationship points are private:

```java
private String name;
private final Map<String, Integer> relationshipPoints = new LinkedHashMap<>();
```

The program uses methods such as `setName()`, `addPoints()`, `removePoints()`, and `getPoints()` to work with the data.

### 2. Inheritance

Inheritance allows a child class to receive common features from a parent class.

Aira, Liana, Kai, and Noah extend the `RomanceCharacter` parent class. For example, in `Kai.java`:

```java
public final class Kai extends RomanceCharacter {
```

The parent class contains shared character information, such as name and personality.

### 3. Abstraction

Abstraction means defining a common structure while leaving specific details to other classes.

In `RomanceCharacter.java`, the parent class is abstract:

```java
public abstract class RomanceCharacter {
```

It declares the response method:

```java
public abstract String respondTo(ChoiceTone tone);
```

Each character class provides its own response to the player's choice tone.

### 4. Polymorphism

Polymorphism means the same method can behave differently depending on the object.

Aira, Liana, Kai, and Noah each provide their own version of:

```java
respondTo(ChoiceTone tone)
```

In `Choice.java`, the program calls the method using the selected character:

```java
character.respondTo(tone)
```

The response depends on the actual character. For example, Aira and Kai can give different responses to the same choice tone.

## Java Libraries and Components

The project uses Java's standard library:

- `Scanner` reads the player's input.
- `List` stores characters and scene choices.
- `Map` connects character names to relationship points.
- `LinkedHashMap` keeps the scores in the order the characters were added.
- `Collection` and `Collections` help manage groups of data and provide a read-only view of the scores.

The project does not require an external third-party library.

## Game Endings

The ending depends on the final relationship points with the chosen character:

- **15 or more points:** Romance ending
- **8 to 14 points:** Friendship ending
- **Below 8 points:** Independent ending

The chosen character receives 3 additional relationship points when selected at the end.

## Project Limitations

- The game runs in the console.
- Dialogue and responses are written in advance.
- The game does not use a database, AI-generated replies, online multiplayer, or saved player progress.
