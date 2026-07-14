# Parking System

A desktop parking management application built with **Java Swing**, developed as the final term project for the **Java Programming** course — Year 3, Semester 2.

## About the Project

This is a GUI-based parking management system that simulates real-world operations of a multi-floor parking facility: checking vehicles in and out, booking spots in advance, tracking parking fees, and viewing income reports — all through a NetBeans-generated Swing interface.

## Features

- Multi-floor, multi-spot parking layout (3 floors x 5 spots)
- Vehicle check-in and check-out by license plate
- Spot booking in advance, with booking date validation
- Automatic cancellation of expired bookings
- Live spot status colors (available / occupied / booked)
- Search for a parked vehicle by plate number
- Real-time date and time display
- Fee calculation based on duration parked, with:
  - Free parking for the first hour
  - Hourly rate after that, capped at a daily maximum
  - Flat overnight/multi-day rate
  - Extra surcharge for pre-booked spots
- Income report window showing fee records by date

## Tech Stack

- **Language:** Java (JDK 21)
- **UI Toolkit:** Java Swing (built with the NetBeans GUI Builder)
- **Build Tool:** Apache Ant (NetBeans default project structure)
- **IDE:** Apache NetBeans

## Project Structure

```
parking-system/
├── build.xml                          # Ant build script
├── manifest.mf                        # JAR manifest
├── nbproject/                         # NetBeans project configuration
└── src/
    └── parking/
        └── system/
            ├── Parking_System.java    # Application entry point
            ├── ParkingSystem.java     # Main GUI: check-in/out, booking, spot grid
            ├── Income.java            # Income report window
            ├── Income.form            # NetBeans form layout for Income
            ├── ParkingSystem.form     # NetBeans form layout for ParkingSystem
            └── FeeRecord.java         # Fee record data holder
```

## Getting Started

### Prerequisites

- [JDK 21](https://www.oracle.com/java/technologies/downloads/) or later
- [Apache NetBeans IDE](https://netbeans.apache.org/) (recommended, since this project uses NetBeans' generated GUI forms)

### Running the project

**Using NetBeans (recommended):**
1. Clone the repository
   ```bash
   git clone https://github.com/HeangSengtray/parking-system.git
   ```
2. Open NetBeans → **File → Open Project** → select the cloned `parking-system` folder
3. Right-click the project → **Run**

## License

This project was developed for academic purposes as part of a university course requirement and is not intended for commercial use.
