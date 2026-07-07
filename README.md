# Vehicle rental system

Java bonus task, project idea 6. Amaan Nizam, student ID 4024096. Presentation on 03.07.2026.

## What it does

A console program for a small vehicle rental shop. From a text menu you can:

- list all vehicles, or only the ones that are free,
- register customers and list them,
- rent a vehicle to a customer for a number of days,
- return a vehicle,
- see all rental agreements.

The price is worked out automatically. A rental of seven days or more gets a 10 percent discount.

## Scope

I kept the program to the concepts from the course. A few limits are deliberate:

- No graphical interface. Everything runs in the terminal, which the task allows.
- Data lives in memory for one run. Nothing is written to a file or a database.
- Storage is fixed-size arrays (100 each), which is more than enough for a demo.
- The demo uses valid input, so there is no handling for bad input.

## Classes

The program has nine classes and a Main class.

- Vehicle is the base class. It holds the id, model, daily rate, and whether the vehicle is free, and it prints one vehicle line.
- Car, Truck, and Motorcycle each extend Vehicle and add one field: number of doors, cargo capacity, and whether it has a sidecar. Each one prints its own line so it can show its extra field.
- Customer holds an id, a name, and a licence number.
- RentalAgreement is one rental. It keeps the rented Vehicle and the Customer, the number of days, and the total price.
- CostCalculator works out the price. It is a small helper with one static method.
- RentalShop is the core of the program. It stores the vehicles, customers, and agreements in arrays and does the renting, returning, searching, and listing.
- Menu is the user interface. It reads the menu choice with a Scanner and calls the matching method on RentalShop.
- Main starts the Menu and does nothing else.

## Relationships

The design uses the main object-oriented relationships:

- Inheritance: Car, Truck, and Motorcycle are types of Vehicle.
- Association (has-a): a RentalAgreement holds a Vehicle and a Customer.
- Aggregation: RentalShop holds arrays of vehicles and customers.
- Composition: RentalShop creates and owns RentalAgreement objects.
- Composition: Menu also owns the RentalShop instance it drives.
- Dependency: RentalAgreement calls CostCalculator to get the price.

When RentalShop loops over the vehicles and calls displayInfo(), each object runs its own version, so a car prints its doors and a truck prints its cargo capacity. That is polymorphism.

## Architecture

```mermaid
flowchart TD
    Main["Main (entry point)"] --> Menu["Menu (Scanner input + text menu)"]
    Menu --> Shop["RentalShop (data + rent / return logic)"]
    Shop --> V["Vehicle[]"]
    Shop --> C["Customer[]"]
    Shop --> A["RentalAgreement[]"]
    V --> Sub["Car / Truck / Motorcycle (inherit Vehicle)"]
    A --> Cost["CostCalculator (price)"]
```

Main starts the Menu. The Menu reads a choice with a Scanner and calls the right method on RentalShop. RentalShop works on its arrays and prints the result.

## Class diagram

```mermaid
classDiagram
    class Vehicle {
        +int id
        +String model
        +double dailyRate
        +boolean available
        +statusText() String
        +displayInfo() void
    }
    class Car {
        +int numDoors
        +displayInfo() void
    }
    class Truck {
        +double cargoCapacity
        +displayInfo() void
    }
    class Motorcycle {
        +boolean hasSidecar
        +displayInfo() void
    }
    class Customer {
        +int id
        +String name
        +String licenseNumber
        +displayInfo() void
    }
    class RentalAgreement {
        +int agreementId
        +int days
        +double totalCost
        +Vehicle vehicle
        +Customer customer
        +displayInfo() void
    }
    class CostCalculator {
        +calculateCost(double, int) double
    }
    class RentalShop {
        +int vehicleCount
        +int customerCount
        +int agreementCount
        +addVehicle(Vehicle) void
        +rentVehicle(int, int, int) void
        +returnVehicle(int) void
        +findVehicleById(int) Vehicle
    }
    class Menu {
        +Scanner scanner
        +RentalShop shop
        +run() void
    }
    class Main {
        +main(String[]) void
    }

    Vehicle <|-- Car
    Vehicle <|-- Truck
    Vehicle <|-- Motorcycle
    RentalAgreement --> Vehicle : has-a
    RentalAgreement --> Customer : has-a
    RentalAgreement ..> CostCalculator : uses
    RentalShop o-- "*" Vehicle : holds
    RentalShop o-- "*" Customer : holds
    RentalShop *-- "*" RentalAgreement : owns
    Menu *-- RentalShop : runs
    Main ..> Menu : starts
```

CostCalculator.calculateCost and Main.main are static, so they are called on the class without an object.

## Use case: renting a vehicle

```mermaid
flowchart TD
    A(["User chooses 'Rent a vehicle'"]) --> B["Show available vehicles"]
    B --> C[/"Enter vehicle id, customer id, days"/]
    C --> D{"Vehicle found?"}
    D -- No --> E["Print 'Vehicle not found'"] --> Z(["Back to menu"])
    D -- Yes --> F{"Customer found?"}
    F -- No --> G["Print 'Customer not found'"] --> Z
    F -- Yes --> H{"Vehicle available?"}
    H -- No --> I["Print 'Already rented'"] --> Z
    H -- Yes --> J["CostCalculator.calculateCost(rate, days)"]
    J --> K["Create RentalAgreement object"]
    K --> L["Set vehicle.available = false"]
    L --> M["Print agreement details"] --> Z
```

Worked example: a VW Golf at 45 per day for seven days is 45 times 7, which is 315, minus 10 percent, so 283.5. A Yamaha at 35 per day for three days is 105, with no discount because three is under seven.

## How to compile and run

All files sit in one folder. From that folder:

```bash
javac *.java
java Main
```

You need Java 21 or a newer JDK. Pick a menu option by typing its number and pressing Enter.

## Demo walkthrough

Start the program and enter these in order:

1. 1: list the available vehicles. Each type prints in its own format.
2. 5, then 1, 100, 7: rent the VW Golf for seven days. The price comes out as 283.5.
3. 3, then 200, Krisha, DL-99: register a new customer.
4. 5, then 4, 200, 3: rent the Yamaha for three days. The price is 105.
5. 7: show both agreements.
6. 6, then 1: return the VW Golf.
7. 2: list all vehicles. The Golf is free again, the Yamaha is still rented.
8. 0: exit.

## Design notes

A few choices worth explaining:

- I used plain arrays with a counter variable instead of a list, since arrays are what the course covered. The counter tracks how many slots are filled, so the loops never touch empty slots.
- Each vehicle subclass overrides displayInfo() so it can print its own extra field in the vehicle line.
- Vehicle is a normal class, not abstract, because abstract classes were not part of the course. I never create a plain Vehicle. Every vehicle is a Car, a Truck, or a Motorcycle.
- The pricing rule sits in its own CostCalculator class, so it is in one place and easy to change.
- A vehicle cannot be rented twice at once. Renting sets its available flag to false, and it only goes back to true on return. rentVehicle checks that flag before it creates an agreement.

## Developer Manual Additions

Functional Requirements

The system shall provide the following functions:

FR-1: Vehicle Management

* The system shall store vehicles in memory.
* The system shall support different vehicle types:
    * Car
    * Truck
    * Motorcycle
* The system shall display all vehicles.
* The system shall display only available vehicles.

FR-2: Customer Management

* The system shall register new customers.
* The system shall store customer information in memory.
* The system shall display all registered customers.

FR-3: Vehicle Rental

* The system shall allow renting a vehicle to a customer.
* The system shall verify that the vehicle exists.
* The system shall verify that the customer exists.
* The system shall verify that the vehicle is available.
* The system shall calculate the rental cost automatically.
* The system shall create a rental agreement.

FR-4: Vehicle Return

* The system shall allow returning a rented vehicle.
* The system shall change the vehicle status back to available.

FR-5: Rental Agreement Management

* The system shall store rental agreements.
* The system shall display all rental agreements.

FR-6: Price Calculation

* The system shall calculate the rental cost based on:
    * daily rental rate,
    * number of rental days.
* The system shall apply a 10% discount for rentals of seven days or longer.

⸻

User Requirements

The user of the system shall be able to:

* Start the application from the command line.
* View all available vehicles.
* View all vehicles.
* Register a customer.
* View all customers.
* Rent a vehicle.
* Return a vehicle.
* View all rental agreements.
* Exit the application safely.

The user interface shall:

* use a simple text menu,
* require only keyboard input,
* provide readable output,
* operate entirely inside the terminal.

⸻

Non-Functional Requirements

Performance

* The program shall respond immediately for all operations.
* The program shall support up to 100 vehicles, customers, and rental agreements.

Usability

* The menu shall be easy to understand.
* Output shall be human-readable.
* Input shall follow a simple numeric menu structure.

Reliability

* A vehicle shall never be rented twice simultaneously.
* Rental prices shall always be calculated consistently.

Maintainability

* Business logic shall be separated into classes.
* Pricing logic shall exist in one dedicated class.
* Vehicle types shall be extendable through inheritance.

Portability

* The program shall run on any operating system supporting Java 21 or newer.

⸻

Assumptions and Constraints

Assumptions

* Users enter valid input.
* The number of objects will not exceed 100.
* The application is used by one employee at a time.
* All vehicles have a positive daily rental rate.

Constraints

* Only concepts covered in the course are used.
* No graphical user interface.
* No database.
* No file storage.
* No collections framework (ArrayList, HashMap, etc.).
* Fixed-size arrays only.
* Single-threaded execution.
* Console-based interaction only.

⸻

Source File Relationships

```mermaid
graph TD
    Main[Main.java] --> Menu[Menu.java]
    Menu --> RentalShop[RentalShop.java]

    RentalShop --> Vehicle[Vehicle.java]
    RentalShop --> Customer[Customer.java]
    RentalShop --> RentalAgreement[RentalAgreement.java]

    RentalAgreement --> Vehicle
    RentalAgreement --> Customer
    RentalAgreement --> CostCalculator[CostCalculator.java]

    Car[Car.java] --> Vehicle
    Truck[Truck.java] --> Vehicle
    Motorcycle[Motorcycle.java] --> Vehicle
```
⸻

Dependency Diagram

```mermaid
graph LR
    Main --> Menu
    Menu --> RentalShop

    RentalShop --> Vehicle
    RentalShop --> Customer
    RentalShop --> RentalAgreement

    RentalAgreement --> Vehicle
    RentalAgreement --> Customer
    RentalAgreement --> CostCalculator

    Car --> Vehicle
    Truck --> Vehicle
    Motorcycle --> Vehicle
```


⸻

Data Flow

```mermaid
flowchart LR
    User((User)) --> Menu
    Menu --> RentalShop

    RentalShop --> Vehicles[Vehicle Array]
    RentalShop --> Customers[Customer Array]
    RentalShop --> Agreements[Rental Agreement Array]

    Agreements --> CostCalculator
    CostCalculator --> Agreements
```

⸻
Runtime Object Structure

```mermaid
graph TD
    Main --> Menu
    Menu --> RentalShop

    RentalShop --> Vehicles[Vehicle Array]
    RentalShop --> Customers[Customer Array]
    RentalShop --> Agreements[Rental Agreement Array]

    Vehicles --> Car
    Vehicles --> Truck
    Vehicles --> Motorcycle

    Agreements --> Vehicle
    Agreements --> Customer
    Agreements --> CostCalculator
```
⸻
OOP Relationship Diagram

```mermaid
classDiagram
    Vehicle <|-- Car
    Vehicle <|-- Truck
    Vehicle <|-- Motorcycle

    RentalAgreement --> Vehicle
    RentalAgreement --> Customer
    RentalAgreement ..> CostCalculator

    RentalShop o-- Vehicle
    RentalShop o-- Customer
    RentalShop *-- RentalAgreement

    Menu *-- RentalShop
    Main ..> Menu
```
⸻
Program Workflow

1. Main creates the Menu object.
2. Menu creates the RentalShop object.
3. RentalShop loads demo data.
4. The user selects a menu option.
5. Menu calls the corresponding RentalShop method.
6. RentalShop updates arrays and object states.
7. Results are printed to the console.
8. The process repeats until Exit is selected.

⸻

## Object-Oriented Concepts Used

| OOP Concept | Implementation in the Project |
|-------------|------------------------------|
| **Encapsulation** | Each class stores its own data and behavior together. For example, `Vehicle` encapsulates `id`, `model`, `dailyRate`, `available`, and methods such as `displayInfo()`. |
| **Inheritance** | `Car`, `Truck`, and `Motorcycle` extend the `Vehicle` class and inherit its common properties and methods. |
| **Polymorphism** | Each vehicle subclass overrides `displayInfo()`. When `RentalShop` calls `displayInfo()` on a `Vehicle` reference, the correct subclass method runs automatically. |
| **Association** | `RentalAgreement` has a relationship with both `Vehicle` and `Customer`, because one agreement connects one customer with one vehicle. |
| **Aggregation** | `RentalShop` aggregates collections of `Vehicle` and `Customer` objects using arrays. These objects can exist independently of the shop. |
| **Composition** | `RentalShop` creates and owns `RentalAgreement` objects. The agreements exist only as part of the rental shop. |
| **Dependency** | `RentalAgreement` depends on `CostCalculator` to calculate the rental price. |
| **Abstraction** | `Vehicle` provides the common properties and behaviors shared by all vehicle types, hiding implementation details from other classes. |

### Visual Representation

```mermaid
classDiagram
    Vehicle <|-- Car
    Vehicle <|-- Truck
    Vehicle <|-- Motorcycle

    RentalAgreement --> Vehicle
    RentalAgreement --> Customer

    RentalAgreement ..> CostCalculator

    RentalShop o-- Vehicle
    RentalShop o-- Customer

    RentalShop *-- RentalAgreement

    Menu *-- RentalShop
    Main ..> Menu
```

⸻

Error Prevention Rules

The system prevents the following invalid states:

* A vehicle cannot be rented twice.
* A rental cannot exist without a customer.
* A rental cannot exist without a vehicle.
* A returned vehicle automatically becomes available.
* Rental prices are always calculated through CostCalculator.
* Empty array positions are ignored using counter variables.

⸻

Checkout More info and my portfolio at LaSahil.in
