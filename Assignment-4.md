# Advanced Parking Lot (OOD & Patterns)

This week, we are taking a major leap forward into Object-Oriented Design (OOD) and Domain-Driven Design (DDD). You will be revisiting your codebase from Assignment 3.

In the real world, requirements change constantly. What if the parking lot management wants to introduce a new pricing model? What if they want to change how cars are assigned to spots? In this assignment, you will refactor your existing system to adhere to SOLID principles and utilize Design Patterns to make your code robust and adaptable.

## Part 1: Layered Architecture (DDD)

Currently, your `ParkingLot` class likely handles both the business logic of parking cars and the formatting of output to the console. This violates the Single Responsibility Principle.

Your first task is to separate your code into distinct layers:

* **Domain Layer:** This layer should contain all the business rules (your `Vehicle`, `ParkingSpot`, and `ParkingLot` logic). It must be entirely decoupled from how data is displayed. Your `ParkingLot` must expose a `getRecords()` method that returns the current parking records so that the UI layer can consume them.
* **UI Layer (`ParkingLotDisplay`):** You must move all display functionality into a dedicated class called `ParkingLotDisplay`. The `displayParkingRecords()` method should no longer live inside your core domain model. Instead, `ParkingLotDisplay` should accept the records from the domain layer and handle all formatting and printing to standard output. The output format must be **one record per line**, formatted as `<spotId> : <licensePlate>`, in insertion order (earliest parked first), with **no leading or trailing blank lines** and no blank lines between records (even after a vehicle in the middle of the order is unparked).

## Part 2: State Management & Design Autonomy

You might notice that we have not provided a strict blueprint for how to link a parked `Vehicle` to its `ParkingSpot`. To support the layered architecture from Part 1, your domain layer must expose parking records via the following interface, which the UI layer will consume:

```java
public interface ParkingRecord {
    Vehicle getVehicle();
    ParkingSpot getSpot();
}
```

You must design and implement your own concrete class that conforms to this interface to track active parked vehicles. The naming and internal structure of your concrete record class are entirely up to you.

Your `ParkingLot` must expose a `getRecords()` method with the signature:

```java
public Collection<ParkingRecord> getRecords()
```

returning the active records in the exact order they were created. The `ParkingLotDisplay.displayParkingRecords(Collection<ParkingRecord> records)` method consumes them via the `ParkingRecord` interface methods.

## Part 3: The Strategy Pattern

To make our parking lot flexible, we will implement the **Strategy Pattern** across three different domains of our application. This allows us to swap out behaviors dynamically without modifying the core `ParkingLot` class.

To ensure compatibility with our automated grading tests, you **must** use the exact interface names and method signatures defined below. However, the internal logic of how your concrete classes implement these methods is entirely up to you.

### 1. `TimingStrategy`

You must add a Strategy pattern for time calculation. This interface is responsible for converting raw parked minutes into billable units.

```java
public interface TimingStrategy {
    /**
     * Calculates the number of billable units (e.g., hours) based on the total minutes parked.
     */
    int calculateBillableTime(int durationInMinutes);
}

```

* **Required Implementation 1 — `HourlyRoundUpTimingStrategy`:** The original logic where 15 minutes or less is 0 billable units, and 16+ minutes rounds up to the nearest full hour.
* **Required Implementation 2 — `CustomTimingStrategy`:** A new strategy of your choice (e.g., billing by the exact minute, or rounding to the nearest half-hour). The internal logic is entirely up to you; only the class name and the `TimingStrategy` interface conformance are checked.

### 2. `FeeStrategy`

You must add a Strategy pattern for fee calculation. This interface calculates the final cost based on the time calculated by the `TimingStrategy`. Each implementation defines its own pricing constant internally.

```java
public interface FeeStrategy {
    /**
     * Calculates the final parking fee.
     * The hourly rate is defined as a constant within each implementation.
     */
    int calculateFee(int billableTime);
}

```

* **Required Implementation 1 — `FlatRateFeeStrategy`:** The standard pricing model where the fee is simply `hourlyRate * billableTime` (with `hourlyRate` defined as a `public static final` constant named `HOURLY_RATE` in the implementation).
* **Required Implementation 2 — `CustomFeeStrategy`:** A new pricing model of your choice (e.g., a VIP strategy that caps the maximum fee, or a strategy that applies a discount). The internal logic is entirely up to you; only the class name and the `FeeStrategy` interface conformance are checked.

### 3. `ParkingStrategy`

You must add a Strategy pattern for parking spot lookup. This interface encapsulates the algorithm used to assign a specific spot to a vehicle.

```java
import java.util.Collection;

public interface ParkingStrategy {
    /**
     * Finds an appropriate, unoccupied ParkingSpot for the given vehicle.
     * Returns null if no suitable spot is found.
     */
    ParkingSpot findSpot(Vehicle vehicle, Collection<ParkingFloor> floors);
}

```

* **Required Implementation 1 — `SmallestFitParkingStrategy`:** The original logic from Assignment 3: iterating floors and spots in ascending order to find the *smallest possible spot* that fits the vehicle.
* **Required Implementation 2 — `ClosestToEntranceParkingStrategy`:** A new algorithm that finds the *closest available spot* to the entrance. "Closest" is defined as the spot with the lowest floor number first, then the lowest Spot ID on that floor. Unlike the first strategy, this algorithm picks the **first fitting spot** regardless of whether a smaller spot exists further away.

## Part 4: System Integration

Add a new constructor to your `ParkingLot` class that accepts these strategies as parameters:

```java
public ParkingLot(ParkingStrategy parkingStrategy, TimingStrategy timingStrategy, FeeStrategy feeStrategy)
```

Keep the default no-argument constructor from Assignment 3, which should use the original Assignment 3 behaviors as default strategies. Your `parkVehicle` and `unparkVehicle` methods must now rely entirely on these injected interfaces rather than hardcoded rules.

Note that the hourly rate constant previously defined in `ParkingLot` (Assignment 3) should now be moved into the `FeeStrategy` implementations, since pricing is now the strategy's responsibility.

The `-1` return behavior of `unparkVehicle` when no vehicle with the given license plate is found (as defined in Assignment 3) must be preserved.

Spot occupancy is tracked on the `ParkingSpot` itself: when a vehicle is parked, the chosen spot must have `setOccupied(true)` called on it; when a vehicle is unparked, the spot must have `setOccupied(false)` called. This ensures `ParkingSpot.isOccupied()` is the authoritative source of truth for whether a spot is currently free.