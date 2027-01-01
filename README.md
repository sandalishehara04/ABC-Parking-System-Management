# ABC Parking System Management

A console-based Java application developed to automate vehicle parking operations, including slot allocation, ticket generation, and billing calculations. Built using core Object-Oriented Programming (OOP) principles.

## Features
- **Vehicle & Driver Registration:** Register drivers and generate unique reference numbers (`C1001+` for Cars, `M2001+` for Motorcycles, `H3001+` for Heavy Vehicles).
- **Slot Allocation:** Manages 20 parking slots categorized by vehicle type (10 Cars, 5 Motorcycles, 5 Heavy Vehicles).
- **Parking & Exit Management:** Tracks vehicle entry/exit and automatically frees slots upon exit.
- **Automated Billing:** Calculates parking fees based on vehicle base rates and total duration parked using `java.time`.
- **Admin Main Menu:** Passkey-protected (`1234`) view for currently parked vehicle details and real-time slot availability.

## OOP Concepts Applied
- **Encapsulation:** Private fields with controlled getters/setters and state-changing methods (`Reserve()`, `free()`).
- **Inheritance:** `Car`, `Motorcycle`, and `HeavyVehicle` subclasses extending the base `Vehicle` class.
- **Polymorphism:** Uniform handling of different vehicle types via `Vehicle[]` arrays and overloaded constructors.
- **Abstraction:** Abstract `Vehicle` class and modular service separation (`ParkingManager`, `BillingService`).
- **Enum:** `VehicleType` enum for type-safe vehicle categorization.

## Project Structure
- `ParkingApp.java` – Main entry point and console menu interface
- `ParkingManager.java` – Core logic for registration, slot allocation, and ticketing
- `BillingService.java` – Fee calculation and receipt printing
- `Vehicle.java` – Abstract base class (`Car.java`, `Motorcycle.java`, `HeavyVehicle.java`)
- `ParkingSlot.java` – Represents individual parking slots
- `ParkingTicket.java` – Stores entry time and slot assignment
- `Driver.java` – Stores driver information
- `VehicleType.java` – Enum for vehicle categories

## How to Run
1. Clone or download this repository.
2. Open a terminal in the folder containing the `.java` files.
3. Compile and run:
   ```bash
   javac *.java
   java ParkingApp
