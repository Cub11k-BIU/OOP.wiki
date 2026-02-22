# Advanced Parking Lot (OOD & Patterns)

This week, we are taking a major leap forward into Object-Oriented Design (OOD) and Domain-Driven Design (DDD). You will be revisiting your codebase from Assignment 3.

In the real world, requirements change constantly. What if the parking lot management wants to introduce a new pricing model? What if they want to change how cars are assigned to spots? In this assignment, you will refactor your existing system to adhere to SOLID principles and utilize Design Patterns to make your code robust and adaptable.

## Part 1: Layered Architecture (DDD)

Currently, your `ParkingLot` class likely handles both the business logic of parking cars and the formatting of output to the console. This violates the Single Responsibility Principle.

Your first task is to separate your code into distinct layers:

* **Domain Layer:** This layer should contain all the business rules (your `Vehicle`, `ParkingSpot`, and `ParkingLot` logic). It must be entirely decoupled from how data is displayed.
* **UI Layer:** You must move all display functionality into a dedicated UI layer. The `displayParkingRecords()` method should no longer live inside your core domain model. Instead, your domain should return data structures that the UI layer then formats and prints to standard output.

## Part 2: State Management & Design Autonomy

You might notice that we have not provided a strict blueprint for how to link a parked `Vehicle` to its `ParkingSpot`. You must design your own state management mechanism or entity to track active parked vehicles. This design must support retrieving the records in the exact order they were created for the UI layer to display.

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

* **Required Implementation 1:** The original logic where 15 minutes or less is 0 billable units, and 16+ minutes rounds up to the nearest full hour.
* **Required Implementation 2:** A new strategy of your choice (e.g., billing by the exact minute, or rounding to the nearest half-hour).

### 2. `FeeStrategy`

You must add a Strategy pattern for the hourly rate choice. This interface calculates the final cost based on the lot's base rate and the time calculated by the `TimingStrategy`.

```java
public interface FeeStrategy {
    /**
     * Calculates the final parking fee.
     */
    int calculateFee(int hourlyRate, int billableTime);
}

```

* **Required Implementation 1:** The standard pricing model where the fee is simply `hourlyRate * billableTime`.
* **Required Implementation 2:** A new pricing model of your choice (e.g., a VIP strategy that caps the maximum fee, or a strategy that applies a discount).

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

* **Required Implementation 1:** The original logic from Assignment 3: iterating floors and spots in ascending order to find the *smallest possible spot* that fits the vehicle.
* **Required Implementation 2:** A new algorithm that finds the *closest available spot* (e.g., the absolute lowest Spot ID that fits the vehicle, regardless of whether a smaller spot exists further away).

## Part 4: System Integration

Update your `ParkingLot` class to accept these strategies via its constructor. Your `parkVehicle` and `unparkVehicle` methods must now rely entirely on these injected interfaces rather than hardcoded rules.