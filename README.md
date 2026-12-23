# Aircrafts

A small Java simulation of planes and gliders, written for a university lab in 2023 to practise abstract classes, interfaces and inheritance.

- Planes burn fuel as they fly, stop when the tank is empty and can be refuelled.
- A glider has no engine. A helper plane tows it for a quarter of the distance, so it only flies if that plane has enough fuel.
- Aircraft age with distance. A plane retires at 20 and a glider at 10.

`Aircraft` is the abstract base class. `FueledAircraft` adds the tank, and `Plane` and `Glider` are the concrete types. `Test.java` creates a few aircraft and flies them.

## Run

Needs JDK 8 or newer.

```bash
git clone https://github.com/cagribilginer/Aircrafts.git
cd Aircrafts
javac -d out src/*/*.java
java -cp out work.Test
```
