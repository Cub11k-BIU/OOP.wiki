# Snakes and Ladders (Testing a Provided Engine)

In the previous assignments you *built* systems. This time you will **complete and test** one. Writing good tests — choosing scenarios that pin down behavior, controlling non-determinism, and catching bugs before they ship — is one of the most valuable skills in software engineering, so this assignment is built around it.

You are given a **reference implementation** of a Snakes and Ladders engine, complete except for a set of clearly-marked stub methods spread across the `Board`, `Snake` / `Ladder`, `Player`, and `GameEngine` classes. Your job has two halves:

1. **Complete the stubs** — small, well-specified methods the engine depends on.
2. **Write a thorough JUnit test suite** that proves the engine obeys every rule below.

You do **not** need to design the architecture from scratch — the class structure, immutability scheme, the Singleton dice, the turn loop, and the file I/O are all provided. Read the provided code carefully before you start; understanding how the pieces fit together is part of the exercise.

## Part 1: The Game and Its Rules

The provided engine models the classic board game. You must understand these rules precisely, because both your implementation and your tests depend on them.

* **Board:** Cells `1..size` (typically 100). Some cells are the `start` of a `Snake` (slides you *down*: `start > end`) or a `Ladder` (climbs you *up*: `start < end`).
* **Players:** At least 2, taking turns in list order, cycling back to the first after the last. Every player starts at position `0` ("off the board"); the first roll moves them to `roll_value`.
* **Movement:** On a turn, the current player rolls the dice and advances by the rolled value. If they land on a cell that is the `start` of a snake or ladder, they are immediately transported to its `end`.
* **Winning:** A player must land **exactly** on the final cell to win. A roll that would overshoot the final cell leaves their position **unchanged** (an *overshoot*).
* **Extra turn:** Rolling a 6 grants an immediate extra turn — even if the player was transported by a snake or ladder. **But** if the roll resulted in an overshoot, the turn ends with no extra turn.
* **Snapshots:** At the end of every turn (overshoots and extra turns included), the engine records an immutable `TurnSnapshot` of the moment.

### The provided classes

Read these before writing anything. Items marked **(stub)** are the ones you must implement in Part 2; everything else is provided and working.

* `BoardEntity` (abstract) with `Snake` and `Ladder` subclasses — immutable `start` / `end`. **Constructor validation is a (stub).**
* `Board` — immutable; extends the provided `AbstractBoard` (which supplies `getSize()`); `getDestination(int cell)` is a **(stub)**.
* `Player` — immutable; extends the provided `AbstractPlayer`, which supplies `getName()` / `getPosition()`. Your `Player` file holds only its constructor and the `moveTo(int)` **(stub)**.
* `Dice` interface with `RandomDice` (Singleton, `getInstance()`) and `RiggedDice` (constructed from an `int[]`, cycles through it). **`RiggedDice` is your primary testing tool** — it makes the game deterministic. Both are provided.
* `TurnSnapshot` — immutable; `getName()`, `getRolled()`, `getPlayers()` (unmodifiable). Provided.
* `GameEngine` — extends the provided `AbstractGameEngine`, which supplies the turn loop (`playTurn()`), `isGameOver()`, `getWinner()`, `getCurrentPlayer()`, `getHistory()`, and `saveHistory(String)`. You implement `isOvershoot(int, int)`, `applyRoll(int, int)`, and `isWinningPosition(int)` **(stubs)**.
* The provided base classes `AbstractBoard`, `AbstractPlayer`, and `AbstractGameEngine` hold the supplied functionality; your `Board` / `Player` / `GameEngine` extend them and fill in only the Part 2 stubs. Do not modify the bases.
* Board configuration loading (`board.txt`) and `saveHistory` output are provided and working.
* `GameFactory` (provided) — static factory methods `board(...)`, `snake(...)`, `ladder(...)`, `player(...)`, `engine(...)` that build the stub-backed types. They return the shared base types, so use `var` for the results. **Your tests must create these objects through `GameFactory`** (see Part 3).

## Part 2: Complete the Engine (Implement the Stubs)

The provided code compiles, but the methods below are left as stubs whose bodies return placeholder values. The engine's `playTurn()` loop (provided) calls into them, so the game does not behave correctly until they are implemented. Most are **pure** functions — ideal unit-testing targets — and the two entity constructors are about validation.

### `Board`

```java
public int getDestination(int cell)
```

Return the destination after applying any `Snake` or `Ladder` whose `start` equals `cell`. If no entity starts at `cell`, return `cell` unchanged.

### `Snake` & `Ladder` (validation)

```java
public Snake(int start, int end)    // throw IllegalArgumentException if start <= end (you slide DOWN)
public Ladder(int start, int end)   // throw IllegalArgumentException if start >= end (you climb UP)
```

### `Player`

```java
public Player moveTo(int newPosition)
```

Return a **new** `Player` instance with the updated position. The original instance must remain unchanged (immutability / structural sharing).

### `GameEngine`

```java
public boolean isOvershoot(int currentPosition, int rollValue)
```

Return `true` iff `currentPosition + rollValue` is past the final cell (i.e. `> size`).

```java
public int applyRoll(int currentPosition, int rollValue)
```

If `isOvershoot(currentPosition, rollValue)`, return `currentPosition` unchanged. Otherwise return `getDestination(currentPosition + rollValue)` (apply snake/ladder transport). This method must **not** touch turn order, snapshots, or the winner.

```java
public boolean isWinningPosition(int position)
```

Return `true` iff `position` is the board's final cell.

**How they fit together:** the provided `playTurn()` rolls the dice, computes the new position with `applyRoll`, updates the player with `moveTo`, records a `TurnSnapshot`, decides the winner with `isWinningPosition`, and grants an extra turn when the roll is a 6 and `isOvershoot` is `false`. Read it so you can see exactly how your methods are used — and so you know what to test.

## Part 3: Write the Test Suite

Write a JUnit test suite (`GameEngineTest`, plus any other test classes you need) that verifies the engine against every rule in Part 1. Use `RiggedDice` to script exact dice sequences so each scenario is deterministic and repeatable.

**Required — construct stub-backed objects via `GameFactory`, not `new`.** Anywhere your tests would create a `Board`, `Snake`, `Ladder`, `Player`, or `GameEngine`, call the provided factory instead:

```java
var board = GameFactory.board(100, List.of(GameFactory.ladder(5, 45), GameFactory.snake(99, 2)));
var alice = GameFactory.player("Alice");
var engine = GameFactory.engine(board, List.of(alice, GameFactory.player("Bob")), new RiggedDice(new int[]{3}));
```

Constructing through `GameFactory` is **required**. The test-quality portion of the grade runs your suite against a reference implementation that `GameFactory` chooses for you; a test that builds the stub-backed types directly with `new` (e.g. `new GameEngine(...)`) is permanently bound to your own classes, so it is **not exercised during test-quality grading and earns no credit there**. `RiggedDice` is provided as-is, so you may construct it directly with `new`.

**Unit tests** — test your Part 2 methods directly, across their edge cases:

1. `Board.getDestination` — a cell with a snake, a cell with a ladder, and a cell with neither.
2. `Snake` / `Ladder` constructors — valid arguments succeed; invalid arguments (`start <= end` for a snake, `start >= end` for a ladder) throw `IllegalArgumentException`.
3. `Player.moveTo` — returns a new instance at the new position, and the original instance is unchanged.
4. `GameEngine.isOvershoot` — boundary values: a roll landing exactly on the final cell is **not** an overshoot; a roll one past it **is**.
5. `GameEngine.applyRoll` — plain move, move onto a snake/ladder (transport applied), exact-final-cell move, and an overshooting move (position unchanged).
6. `GameEngine.isWinningPosition` — the final cell is winning; other cells are not.

**Integration tests** — drive full turns through `playTurn()` with a `RiggedDice`:

7. **Plain movement** — a roll with no snake/ladder advances by exactly the rolled value.
8. **Ladder** — landing on a ladder's `start` transports to its `end`.
9. **Snake** — landing on a snake's `start` transports to its `end`.
10. **Overshoot** — a roll past the final cell leaves the position unchanged, the turn ends, and a snapshot is still recorded.
11. **Exact win** — landing exactly on the final cell makes `isGameOver()` true and `getWinner()` that player.
12. **Extra turn on 6** — rolling a 6 lets the same player roll again before the next player.
13. **No extra turn on an overshooting 6** — a 6 that overshoots ends the turn with no extra roll.
14. **Transport + extra turn** — a 6 that also lands on a snake/ladder both transports *and* grants the extra turn.
15. **Snapshot correctness** — `getName()`, `getRolled()`, and `getPlayers()` positions match the turn that just happened, and `getPlayers()` rejects mutation.

**Test quality counts.** Your suite is graded on how thoroughly and precisely it verifies the rules above — aim to assert the exact expected behavior for each scenario, not merely that the code runs without error.

## Ground Rules

* Implement **only** the Part 2 stubs. Do not change their signatures, and do not modify the provided engine, dice, snapshots, or I/O.
* You submit only your stub files and your tests (see below); the rest of the project is supplied for you, so there is nothing else to edit.

## What to Submit

Submit **only** the following. Do **not** submit the provided engine files — they are supplied for you, and any you include are ignored.

* Your implementations of the Part 2 stubs — the editable stub files designated by the starter project (covering the `Board`, `Snake` / `Ladder`, `Player`, and `GameEngine` stub methods).
* Your test classes (`GameEngineTest`, etc.).
* The sample `board.txt` you used in your tests.
