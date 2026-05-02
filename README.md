# ✈️ Aircrafts

A comprehensive aircraft management and flight simulation system demonstrating advanced Object-Oriented Programming concepts including inheritance, polymorphism, and the Composite design pattern.

## 🎯 Overview

The Aircrafts project is a Java-based simulation system that models different types of aircraft and their operations. It provides a realistic simulation of aircraft flight mechanics, fuel consumption, range calculations, and specialized aircraft types like gliders. The system demonstrates professional software design patterns and efficient resource management.

## ✨ Features

- **Multiple Aircraft Types**
  - **Planes:** Traditional fuel-powered aircraft with realistic physics
  - **Gliders:** Specialized aircraft that require helper planes for takeoff
  - Custom base aircraft with default specifications

- **Flight Operations**
  - Real-time flight simulation with distance tracking
  - Fuel consumption calculations
  - Dynamic range calculations based on fuel and consumption
  - Flight restriction based on fuel availability

- **Aircraft Management**
  - Aircraft creation and tracking
  - Comprehensive aircraft statistics
  - Aircraft counting by type
  - Aircraft information display

- **Realistic Physics**
  - Fuel consumption per kilometer
  - Dynamic range based on current fuel levels
  - Maximum range limitations
  - Total flight distance tracking

- **Specialized Aircraft**
  - Gliders with helper plane requirements
  - Aircraft-specific characteristics
  - Type-specific flight behavior

## 🛠️ Tech Stack

- **Language:** Java
- **Design Patterns:** Inheritance, Polymorphism, Template Method
- **Architecture:** Object-Oriented Design

## 📋 Requirements

- Java Runtime Environment (JRE) 8 or higher
- Java Development Kit (JDK) for building from source
- ~10 MB disk space

## ⚙️ Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/cago8/Aircrafts.git
   cd Aircrafts
   ```

2. **Compile the project:**
   ```bash
   javac -d bin src/**/*.java
   ```

3. **Run the application:**
   ```bash
   java -cp bin Main
   ```

## 🚀 Getting Started

### Basic Usage

1. **Create Aircraft:**
   ```java
   Plane boeing = new Plane("Boeing 737", 720000, 5600, 200);
   Plane cessna = new Plane("Cessna 172", 50000, 1350, 50);
   Glider glider = new Glider("DG Aviation DG1001Club", 200000, cessna);
   ```

2. **Check Aircraft Information:**
   ```java
   // View all aircraft details including price, range, fuel level
   // Check aircraft count by type
   // Track total flight distances
   ```

3. **Perform Flight Operations:**
   ```java
   // Fly aircraft specified distances
   // Consume fuel based on consumption rates
   // Track cumulative flight distances
   ```

4. **Monitor Fleet Status:**
   ```java
   // Check remaining fuel
   // Calculate current range
   // Display comprehensive aircraft information
   ```

## 📊 Sample Output

```
Total number of Aircrafts before creating aircrafts: 0

Total number of Aircrafts after creating aircrafts: 5
Total number of Planes after creating aircrafts: 4
Total number of Gliders after creating aircrafts: 1

Aircraft Type: Plane
Name: Boeing 737 
Price: 720000.0 $ 
Total Flight Distance: 0.0
Max Range: 5600.0 kms 
Current Fuel Level: 200.0 liters 
Current Range: 1600.0 kms

Aircraft Type: Plane
Name: Cessna 172 
Price: 50000.0 $ 
Total Flight Distance: 0.0
Max Range: 1350.0 kms 
Current Fuel Level: 50.0 liters 
Current Range: 450.0 kms

Aircraft Type: Glider
Name: DG Aviation DG1001Club 
Price: 200000.0 $ 
Total Flight Distance: 0.0
Helper Plane: Cessna 172

Fueled Aircraft Boeing 737 flew 250.0 kilometers, 168.75 liters of fuel left. 
Fueled Aircraft Current Range: 1350.00 kilometers 

Fueled Aircraft Cessna 172 could only fly 325.00 kilometers, 0.00 liters of fuel left. 
Fueled Aircraft Current Range: 0.00 kilometers
```

## 📁 Project Structure

```
Aircrafts/
├── src/
│   ├── Main.java              # Application entry point
│   ├── Aircraft.java          # Abstract base class
│   ├── Plane.java             # Plane implementation
│   ├── Glider.java            # Glider implementation
│   └── AircraftManager.java   # Fleet management (optional)
├── bin/                        # Compiled class files
└── README.md
```

## 🏗️ Class Hierarchy

```
Aircraft (Abstract)
├── Plane (Concrete)
│   ├── Name
│   ├── Price
│   ├── Max Range
│   ├── Current Fuel
│   ├── Consumption Rate
│   └── Total Flight Distance
│
└── Glider (Concrete)
    ├── Name
    ├── Price
    ├── Helper Plane Reference
    └── Total Flight Distance
```

## 🔧 Core Components

### Aircraft (Abstract Base Class)
- Properties: name, price, total flight distance
- Abstract methods for flight operations
- Common aircraft statistics

### Plane
- Extends Aircraft
- Manages fuel consumption
- Tracks fuel levels and range
- Implements realistic flight physics

- **Key Attributes:**
  - `maxRange`: Maximum distance on full tank
  - `currentFuel`: Current fuel level
  - `consumptionRate`: Liters per kilometer
  - `totalFlightDistance`: Cumulative flight distance

- **Flight Logic:**
  - Calculates distance based on fuel and consumption
  - Updates remaining fuel after each flight
  - Recalculates range based on current fuel
  - Prevents flights with insufficient fuel

### Glider
- Extends Aircraft
- Requires a helper plane for operations
- Unlimited range (no fuel constraints)
- Specialized flight characteristics

- **Key Features:**
  - Helper plane dependency
  - Independent flight capability
  - No fuel management required

## 💡 Flight Physics

### Fuel Consumption Calculation
```
Fuel Per Km = Current Fuel / Max Range
Distance = (Current Fuel) / (Fuel Per Km)
```

### Range Calculation
```
Current Range = Current Fuel / Fuel Consumption Rate
```

### Flight Constraints
- Cannot fly beyond current fuel capacity
- Cannot fly beyond aircraft maximum range
- Fuel consumption affects subsequent flights
- Gliders have different constraints

## 📊 Aircraft Specifications

### Planes (Included in Sample)

| Aircraft | Price | Max Range | Fuel | Type |
|----------|-------|-----------|------|------|
| Boeing 737 | $720,000 | 5600 km | 200L | Commercial |
| Cessna 172 | $50,000 | 1350 km | 50L | Small |
| Diamond DA42 | $75,000 | 3000 km | 150L | Twin-engine |

### Gliders

| Aircraft | Price | Helper Plane |
|----------|-------|--------------|
| DG Aviation DG1001Club | $200,000 | Cessna 172 |

## 🎯 Key Operations

### Create Aircraft
```java
Aircraft plane = new Plane("Boeing 737", 720000.0, 5600.0, 200.0);
```

### Perform Flight
```java
plane.fly(250.0);  // Fly 250 km, update fuel and range
```

### Display Aircraft Info
```java
plane.displayInfo();  // Show all aircraft details
```

### Check Aircraft Type
```java
if (aircraft instanceof Plane) {
    // Handle plane-specific logic
}
```

## 🧪 Simulation Scenarios

The application demonstrates:
1. **Multiple aircraft creation** with different specifications
2. **Sequential flights** with fuel depletion
3. **Range calculations** based on current fuel
4. **Aircraft type management** (counting planes vs gliders)
5. **Flight limitations** (running out of fuel)
6. **Glider operations** with helper plane requirements

## ⚙️ Customization

### Add New Aircraft Models
Extend the `Aircraft` or `Plane` class:
```java
public class AirbusA380 extends Plane {
    public AirbusA380(String name, double price, double maxRange, double initialFuel) {
        super(name, price, maxRange, initialFuel);
        // A380-specific initialization
    }
}
```

### Adjust Flight Parameters
Modify consumption rates and range values:
```java
Plane customPlane = new Plane("Custom", 100000, 2000, 75);
```

### Extend Glider Functionality
Add more specialized aircraft types:
```java
public class Paraglider extends Aircraft {
    // Paraglider-specific implementation
}
```

## 📈 Scalability

The system can be extended to support:
- Flight route planning
- Fuel optimization algorithms
- Maintenance scheduling
- Cost calculations
- Carbon footprint tracking
- Weather impact simulation
- Traffic management

## 🔐 Data Integrity

- Aircraft specifications are immutable after creation
- Fuel cannot exceed tank capacity
- Flight distances are cumulative and cannot be reset
- Type checking prevents invalid operations

## 🤝 Contributing

We welcome contributions! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/NewAircraft`)
3. Commit your changes (`git commit -m 'Add new aircraft type'`)
4. Push to the branch (`git push origin feature/NewAircraft`)
5. Open a Pull Request

## 📧 Contact

For questions or feedback:
- **Email:** [cagribilginer60@gmail.com](mailto:cagribilginer60@gmail.com)
- **GitHub:** [cago8](https://github.com/cago8)

## 📜 License

This project is open source and available under the MIT License.

## 🎓 Learning Outcomes

This project is excellent for understanding:
- **Inheritance:** Aircraft hierarchy and specialization
- **Polymorphism:** Different aircraft behaviors
- **Encapsulation:** Private fields and public interfaces
- **Abstract Classes:** Designing extensible aircraft systems
- **Object-Oriented Design:** Professional software architecture
- **Physics Simulation:** Real-world problem modeling in code
- **Resource Management:** Fuel and fleet management

---

**Made with ❤️ by Çağrı BİLGİNER**

*Reach new heights with good code! 🚀*
