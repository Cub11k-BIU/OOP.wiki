# Assignment 6: Snakes and Ladders (Immutability, History & I/O)

**Due Date: [Insert Date]**

In this assignment, you will design the classic board game **Snakes and Ladders**. You will architect the system with a focus on **State Management**, the **Singleton Pattern**, **Immutability**, **File I/O**, and **Serialization**. 

Instead of a basic game loop that overwrites the current moment, your system must maintain a complete history of the game's progression. This will allow us to serialize the entire match and hypothetically "scroll" through the turns after the game finishes.

## Part 1: Domain Entities & Structural Sharing

You must design the core entities of the game to be memory-efficient. If we save the game state every turn, deep copying every player would waste massive amounts of memory. Instead, we will use **Structural Sharing** via Immutability.

### 1. The BoardEntity Hierarchy
Create an abstract base class `BoardEntity` to represent objects on the board that transport players.
* It must have two `final` integer fields: `start` and `end`.
* Create two concrete subclasses: `Snake` and `Ladder`.
* **Validation:** In the constructor of `Snake`, you must throw an `IllegalArgumentException` if `start <= end` (you slide *down* a snake). In `Ladder`, throw the exception if `start >= end` (you climb *up* a ladder).

### 2. The Board
Create a `Board` class.
* It should have an `int size` (typically 100).
* It should maintain a collection linking a cell to its destination if a `Snake` or `Ladder` exists there.
* Because the board's layout does not change during the game, this class must be **immutable** after construction.

### 3. The Strictly Immutable Player
Create a `Player` class.
* `final String name`
* `final int position` (Starts at 0, representing "off the board").
* **Immutability Requirement:** You are NOT allowed to have a `setPosition(int)` method. Instead, you must implement a method `Player moveTo(int newPosition)` that returns a **brand new instance** of `Player` with the updated position.

## Part 2: Interfaces and Testable Dice

To ensure our game is deterministic and easily testable by the automatic grader, we must tightly control the randomness. If your `GameEngine` is hardcoded to generate random numbers, it becomes impossible to write tests for specific scenarios (like landing on a specific snake).

You must use **Dependency Injection** and program to an interface.

1. **The Interface:** Create an interface `Dice` with a single method: `int roll()`.

2. **The Production Dice (Singleton):** Create a class `RandomDice` that implements the `Dice` interface. 
   * It must use the **Singleton Pattern**. There should only ever be one instance of `RandomDice` in the entire application to prevent issues with random number generator seeding.
   * Its `roll()` method should return a random integer between 1 and 6.

3. **The Testing Dice:**
   Create a class `RiggedDice` that implements the `Dice` interface.
   * This class is *not* a Singleton.
   * Its constructor should accept an array or List of integers (e.g., `new RiggedDice(new int[]{3, 6, 1, 4})`).
   * Every time `roll()` is called, it should return the next number in the sequence. If it reaches the end of the sequence, it should loop back to the beginning.

4. **Engine Injection:**
   Your `GameEngine` constructor must accept a `Dice` interface as a parameter. It must never instantiate `RandomDice` directly. 
   * When running the real game from your `Main` class, you will inject the Singleton: `new GameEngine(..., RandomDice.getInstance())`.
   * When the automatic tests run your game, they will inject a rigged sequence to test specific board interactions.

## Part 3: Game History and Structural Sharing

We want to store the sequence of board states efficiently.

1. **The Turn Snapshot:** Create a `TurnSnapshot` class representing the exact state at the end of a turn. It should contain:
   * The `String` name of the player who just moved.
   * The `int` value they rolled.
   * A `List<Player>` showing everyone's position at that moment. 
   * *Memory Constraint:* Because `Player` is immutable, you do not need to deep copy the players! When creating a new `TurnSnapshot`, your new list should contain the reference to the newly instantiated moving player, and safely reuse the exact same memory references for all the players who did not move.

2. **The Game Engine:** Create a `GameEngine` class that manages the gameplay loop.
   * It must maintain a `List<TurnSnapshot> gameHistory`.
   * **Game Rules:** A player must land *exactly* on the final cell (e.g., 100) to win. If a roll takes them beyond the final cell, their position remains unchanged, and their turn ends. If a player rolls a 6, they get an extra turn immediately.
   * At the end of every valid move (whether it was a normal roll or an extra turn from rolling a 6), generate a `TurnSnapshot` and add it to `gameHistory`.

## Part 4: File I/O and Serialization

1. **Board Configuration (Input):**
   When starting a new game, the system must read the board configuration (the size, and the locations of all snakes and ladders) from a `.json` or `.txt` file using Java's standard `java.io` package.

2. **Save Match History (Output):**
   Implement a `saveHistory(String filename)` method. Once the game concludes, this method must serialize the entire `List<TurnSnapshot> gameHistory` and write it to a file. 

*(Note: You may use basic String manipulation for serialization, or a lightweight JSON library if permitted by the course staff. Ensure you handle `IOException`s safely using `try-with-resources`!)*

## What to Submit
* All `.java` files for your domain entities, engine, and I/O handlers.
* A `Main` class that demonstrates:
    1. Loading a board configuration from a file.
    2. Playing a full game automatically until a player wins.
    3. Saving the full game history to a file named `match_history.json` (or `.txt`).
* Provide the sample configuration file used in your tests.