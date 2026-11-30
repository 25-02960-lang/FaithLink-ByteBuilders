# 💛 FaithLink

### A Choice-Based Romance Story Game

Meet four characters, make choices, and discover where your story leads.

---

## Project Description

FaithLink is a Java console-based, choice-based romance story game. The player enters a name, meets four characters, and chooses replies during conversations. These choices affect relationship points and help determine the ending.

The four characters are **Aira, Liana, Kai, and Noah**. The game does not ask the player to select a gender, and every player can choose any character.

---

## Problem Analysis

Some simple story games have limited choices or fixed outcomes. This can make the story feel the same each time it is played.

FaithLink gives the player choices during conversations. These choices affect relationship points and help determine the ending. The player can also choose any of the four characters.

The project was developed to provide a short interactive story while demonstrating Java and object-oriented programming principles.

---

## Project Features

| Feature | Description |
|---|---|
| Player Name | The player enters a name before starting the story. |
| Four Characters | The player meets Aira, Liana, Kai, and Noah. |
| Numbered Choices | The player chooses replies by entering a number. |
| Relationship Points | Choices can add or remove points for a character. |
| Story Branch | The game shows an invitation or a group scene based on the first meeting scores. |
| Extra Conversations | The player can talk to each character one more time. |
| Different Endings | The player can reach a romance, friendship, or independent ending. |
| Input Validation | The game checks the player's name and menu input. |
| Play Again | The player can start a new playthrough after an ending. |

---
## Game Screenshots

### 1. Main Menu and Game Instructions

The player can start the game, read the instructions, or exit.

![Main menu and game instructions](screenshots/ChatGPT%20Image%20Nov%2030,%202026,%2008_40_03%20PM.png)

### 2. Character Conversations

The player meets the characters and selects numbered replies.

![Character conversations](screenshots/ChatGPT%20Image%20Nov%2030,%202026,%2008_40_13%20PM.png)

### 3. Relationship Points

The player can check their relationship points with each character.

![Relationship points](screenshots/ChatGPT%20Image%20Nov%2030,%202026,%2008_40_18%20PM.png)

### 4.  Game Ending

The player receives an ending based on their relationship points with the chosen character.

![Thank-you message](screenshots/ChatGPT%20Image%20Nov%2030,%202026,%2008_42_39%20PM.png)

## OOP Principles Applied

### 🔒 Encapsulation

In `Player.java`, the player's name and relationship points are private. Methods such as `addPoints()` and `getPoints()` control how the data is used.

```java
private String name;
private final Map<String, Integer> relationshipPoints = new LinkedHashMap<>();
```

The `addPoints()` method checks the amount before updating the score:

```java
public void addPoints(RomanceCharacter character, int points) {
    if (points < 0) {
        throw new IllegalArgumentException("Points to add cannot be negative.");
    }
    changePoints(character, points);
}
```

### 🌱 Inheritance

Aira, Liana, Kai, and Noah extend the `RomanceCharacter` parent class. They share common character information, such as name and personality.

Example from `Kai.java`:

```java
public final class Kai extends RomanceCharacter {
    public Kai() {
        super("Kai", "calm and creative");
    }
```

The `super()` call gives Kai's name and personality to the parent class.

### 🎭 Polymorphism

Each character provides a different version of the `respondTo()` method. The same choice tone can produce different responses depending on the character.

Excerpt from `Aira.java`:

```java
case WARM -> "Aira smiles. \"That is kind of you to say.\"";
```

Excerpt from `Kai.java`:

```java
case WARM -> "Kai smiles. \"You have a way of making people feel welcome.\"";
```

In `Choice.java`, the program calls:

```java
return character.respondTo(tone) + System.lineSeparator() + pointMessage;
```

The response depends on the actual character.

### 🧩 Abstraction

`RomanceCharacter` is an abstract class. It defines common character information and declares the `respondTo()` method.

```java
public abstract class RomanceCharacter {
    private final String name;
    private final String personality;
```

```java
public abstract String respondTo(ChoiceTone tone);
```

Each character class provides the specific response.

---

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

- `src/` contains the Java source files.
- `out/` contains compiled files generated when the game is built.
- `.gitignore` tells Git which files to ignore.
- `README.md` contains the project documentation.
- `run-faithlink.bat` compiles and runs the game on Windows.

---

## Main Class Roles

- `Main` controls the menus, input, story flow, and endings.
- `Player` stores the player's name and relationship points.
- `RomanceCharacter` defines common character information and behavior.
- `Aira`, `Liana`, `Kai`, and `Noah` provide character-specific responses.
- `Scene` stores dialogue and choices for a story scene.
- `Choice` stores a player reply and applies its result.
- `ChoiceTone` lists the possible tones of a reply.

---

## UML Class Diagram

This diagram shows the main classes and how they are connected. The arrows with triangles show inheritance.

```mermaid
classDiagram
    class Main {
        -characters : List~RomanceCharacter~
        +main(String[] args) void
        -startGame() void
        -showEnding(Player player, RomanceCharacter finalChoice) void
    }

    class Player {
        -name : String
        -relationshipPoints : Map~String, Integer~
        +getName() String
        +addPoints(RomanceCharacter character, int points) void
        +removePoints(RomanceCharacter character, int points) void
        +getPoints(RomanceCharacter character) int
    }

    class RomanceCharacter {
        <<abstract>>
        -name : String
        -personality : String
        +getName() String
        +getPersonality() String
        +respondTo(ChoiceTone tone) String
    }

    class Aira {
        +respondTo(ChoiceTone tone) String
    }

    class Liana {
        +respondTo(ChoiceTone tone) String
    }

    class Kai {
        +respondTo(ChoiceTone tone) String
    }

    class Noah {
        +respondTo(ChoiceTone tone) String
    }

    class Scene {
        -sceneNumber : int
        -title : String
        -dialogue : String
        -choices : List~Choice~
        +showScene(Player player) void
        +showChoices() void
        +getChoice(int number) Choice
        +getChoiceCount() int
    }

    class Choice {
        -number : int
        -text : String
        -relationshipChange : int
        +getNumber() int
        +getText() String
        +applyTo(Player player) String
    }

    class ChoiceTone {
        <<enumeration>>
        WARM
        HONEST
        PLAYFUL
        SUPPORTIVE
        RESERVED
        DISMISSIVE
    }

    RomanceCharacter <|-- Aira
    RomanceCharacter <|-- Liana
    RomanceCharacter <|-- Kai
    RomanceCharacter <|-- Noah

    Main --> RomanceCharacter : keeps characters
    Main ..> Player : creates
    Main ..> Scene : plays
    Player ..> RomanceCharacter : checks points for
    Scene --> Choice : has choices
    Scene ..> Player : displays name
    Choice --> RomanceCharacter : may affect
    Choice --> ChoiceTone : has tone
    Choice ..> Player : changes points
    RomanceCharacter ..> ChoiceTone : responds to
```

---

## Java Libraries and Components

The project uses Java's standard library:

- `Scanner` reads the player's input.
- `List` stores characters and scene choices.
- `Map` connects character names to relationship points.
- `LinkedHashMap` keeps scores in the order the characters were added.
- `Collection` and `Collections` help manage groups of data and provide a read-only view of the scores.

The project does not require an external third-party library.

---

## How to Run the Program

### Requirements

- Java Development Kit (JDK) 17 or newer
- Windows to use `run-faithlink.bat`

### Steps

1. Open the FaithLink project folder.
2. Double-click `run-faithlink.bat`.
3. Choose **1. Start Game** from the menu.

You can also open a terminal in the project folder and run:

```powershell
.\run-faithlink.bat
```

Alternatively, compile and run the source files:

```powershell
javac --release 17 -d out src/*.java
java -cp out Main
```

---

## Sample Output and Highlights

### Main Menu

```text
=== FaithLink ===
A Choice-Based Romance Story Game
1. Start Game
2. Instructions
3. Exit
```

### Relationship Status

```text
--- Check Relationship Points ---
Aira: 12 points
Liana: 10 points
Kai: 4 points
Noah: 5 points
```

### Input Validation

If a player enters a number outside the available choices, the program asks again:

```text
Your reply: 4
Please enter a number from 1 to 3.
Your reply:
```

---

## Game Endings

The chosen character receives 3 additional points when selected at the end.

| Final Relationship Points | Ending |
|---|---|
| 15 or more | Romance ending |
| 8–14 | Friendship ending |
| Below 8 | Independent ending |

---

## Project Limitations

- The game runs in the console.
- Dialogue and responses are written in advance.
- The game does not use a database, AI-generated replies, online multiplayer, or saved player progress.

---

## Team Members

**Byte Builders — Team 8**

| Name | SR-Code | GitHub Username |
|---|---|---|
| Harvie S. Dela Roca | 25-08177 | 25-08177-pixel |
| Gabriel U. Leyma | 25-02960 | 25-02960-lang |
| Joana Marie Pol | 25-03719 | Joana20-coder |
| Mark Liester M. Verdadero | 25-02351 | Liester374 |

---

## Acknowledgment

FaithLink was created as part of our Object-Oriented Programming course. We are grateful to Ma'am Fatima for guiding us as we learned to turn our ideas into a working Java program.

We also thank our classmates, families, and everyone who encouraged us throughout this project.

---

## 💛 Thank You!

Every choice begins a story, and ours would not have been possible without the people who supported us along the way.

Thank you, Ma'am Fatima, for your guidance and patience.

**— Byte Builders**
