# Flight Booking System

A console-based flight booking management system built with Java that allows users to register passengers, view available flights, book flights, and search for flights based on routes.

## Description

The Flight Booking System is a Java application designed to manage flight bookings efficiently. It provides a menu-driven interface for administrators to perform various operations including passenger registration, flight management, booking creation, and flight searches.

## Features

- **Passenger Registration**: Register new passengers with their name and contact information
- **View Available Flights**: Display all available flights with flight numbers, routes, and prices
- **Book Flights**: Book flights for registered passengers with specific travel dates
- **View All Bookings**: Display all current bookings with passenger and flight details
- **Search Flights**: Search for flights based on source and destination
- **User-friendly Menu**: Interactive console-based menu system

## Project Structure

```
Flight-Booking-System/
├── bin/
│   └── com/FlightBookingSystem/
│       ├── Admin.class
│       ├── Booking.class
│       ├── Flight.class
│       ├── FlightBookingApp.class
│       ├── Passenger.class
│       ├── User.class
│       ├── package-info.class
│       └── module-info.class
└── src/
    └── com/FlightBookingSystem/
        ├── Admin.java
        ├── Booking.java
        ├── Flight.java
        ├── FlightBookingApp.java
        ├── Passenger.java
        ├── User.java
        ├── package-info.java
        └── module-info.java
```

## Classes Overview

### 1. FlightBookingApp
The main application class containing the main method and the primary logic for the flight booking system.

### 2. User (Abstract Class)
Base class that provides common functionality for users of the system.

### 3. Admin
Extends User class and manages the system menu and administrative functions.

### 4. Flight
Represents a flight with properties:
- Flight Number
- Source
- Destination
- Price

### 5. Passenger
Represents a passenger with properties:
- ID
- Name
- Contact Information

### 6. Booking
Represents a flight booking linking a passenger to a flight with a travel date.

## Prerequisites

- Java Development Kit (JDK) 8 or higher
- Java Runtime Environment (JRE)

## How to Run

### Using Command Line:

1. **Clone the repository**
   ```bash
   git clone https://github.com/PraveenJayaprakash-JP/Flight-Booking-System.git
   cd Flight-Booking-System
   ```

2. **Compile the Java files** (if not already compiled)
   ```bash
   javac -d bin src/com/FlightBookingSystem/*.java
   ```

3. **Run the application**
   ```bash
   java -cp bin com.FlightBookingSystem.FlightBookingApp
   ```

### Using an IDE (Eclipse/IntelliJ IDEA):

1. Import the project as a Java project
2. Navigate to `FlightBookingApp.java`
3. Right-click and select "Run As" → "Java Application"

## Usage

When you run the application, you'll see a menu with the following options:

```
Welcome <name> - Flight Booking System
1. Register Passenger
2. View Flights
3. Book Flight
4. View Bookings
5. Search Flights
6. Exit
```

### Menu Options:

1. **Register Passenger**: Enter passenger name and contact to register a new passenger
2. **View Flights**: See all available flights with their details
3. **Book Flight**: Select a passenger and flight to create a booking
4. **View Bookings**: Display all existing bookings
5. **Search Flights**: Find flights by entering source and destination
6. **Exit**: Close the application

## Sample Flights

The system comes pre-loaded with the following flights:

| Flight No | Source      | Destination | Price (Rs.) |
|-----------|-------------|-------------|-------------|
| AI101     | Chennai     | Nepal       | 6,000       |
| Ek505     | Salem       | Thailand    | 10,000      |
| AK007     | Coimbatore  | America     | 20,000      |
| VK018     | Namakkal    | Korea       | 30,000      |

## Technologies Used

- **Language**: Java
- **Concepts**: Object-Oriented Programming (OOP)
  - Inheritance
  - Abstraction
  - Encapsulation
  - Polymorphism
- **Data Structures**: ArrayList
- **Input/Output**: Scanner for console input

## Future Enhancements

- Add database integration for persistent storage
- Implement flight cancellation feature
- Add passenger authentication system
- Include seat selection functionality
- Generate booking confirmations (PDF/Email)
- Add payment processing integration
- Implement GUI using JavaFX or Swing

## Author

**Praveen Jayaprakash**
- GitHub: [@PraveenJayaprakash-JP](https://github.com/PraveenJayaprakash-JP)

## License

This project is open source and available for educational purposes.

## Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

---

*Note: This is a console-based application developed as a learning project to demonstrate Java programming concepts and OOP principles.*
