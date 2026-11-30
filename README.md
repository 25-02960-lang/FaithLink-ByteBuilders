# FaithLink

FaithLink is a console-based Java choice story game. The player enters a name, meets four characters, chooses dialogue options, earns or loses relationship points, and reaches a romance, friendship, or independent ending.

The four characters are Aira, Liana, Kai, and Noah. Every player can choose any character without selecting a gender.

## Problem Analysis

Some simple story games give players limited choices or fixed outcomes. This can make the story feel the same each time it is played.

FaithLink addresses this by allowing the player to choose replies during conversations. These choices affect relationship points and help determine the ending. The player can also choose any of the four characters, regardless of their gender.

The project was developed to provide a short interactive story while demonstrating Java and object-oriented programming principles.

## Project Structure

- `src` contains the Java source files.
- `out` is created automatically for compiled class files.
- `run-faithlink.bat` compiles and runs the game in a separate console window.

## Run the Game

Double-click `run-faithlink.bat` in Windows File Explorer.

Or, open this FaithLink folder in VS Code, choose **Run and Debug**, select **Run FaithLink in Separate Console**, then press F5.

## Main Classes

- **Main** - console menu, story flow, input validation, and endings.
- **Player** - player name and relationship points.
- **RomanceCharacter** - abstract parent class for romance characters.
- **Aira, Liana, Kai, and Noah** - character subclasses with different reactions.
- **Scene, Choice, and ChoiceTone** - story data and player responses.

## Application of OOP Principles

### 1. Encapsulation

Encapsulation means keeping data inside a class and controlling how it is accessed or changed.

In `Player.java`, the player's name and relationship points are private:

```java
private String name;
private final Map<String, Integer> relationshipPoints = new LinkedHashMap<>();
```

The `addPoints()` method checks and updates the points:

```java
public void addPoints(RomanceCharacter character, int points) {
    if (points < 0) {
        throw new IllegalArgumentException("Points to add cannot be negative.");
    }
    changePoints(character, points);
}
```

The data is kept inside the `Player` class, and methods control how it is changed.

### 2. Inheritance

Inheritance allows a child class to receive common features from a parent class.

In `Kai.java`, Kai extends the `RomanceCharacter` parent class:

```java
public final class Kai extends RomanceCharacter {
    public Kai() {
        super("Kai", "calm and creative");
    }
```

The `super()` call sends Kai's name and personality to the parent class. Aira, Liana, and Noah also extend `RomanceCharacter`.

### 3. Abstraction

Abstraction means defining a common structure while leaving specific details to other classes.

In `RomanceCharacter.java`, the parent class is abstract:

```java
public abstract class RomanceCharacter {
    private final String name;
    private final String personality;
```

The same class declares the response method:

```java
public abstract String respondTo(ChoiceTone tone);
```

The parent class defines that characters respond to a choice tone, while the individual character classes provide their specific dialogue.

### 4. Polymorphism

Polymorphism means the same method can behave differently depending on the object.

Aira and Kai both provide a `respondTo()` method, but their warm responses are different. These are excerpts from their methods:

From `Aira.java`:

```java
case WARM -> "Aira smiles. \"That is kind of you to say.\"";
```

From `Kai.java`:

```java
case WARM -> "Kai smiles. \"You have a way of making people feel welcome.\"";
```

In `Choice.java`, the program calls:

```java
return character.respondTo(tone) + System.lineSeparator() + pointMessage;
```

The response depends on the actual character. The same method call can therefore produce different dialogue for Aira, Liana, Kai, or Noah.
