---

## ?? Air Hockey Machine with Arduino

This project simulates a real Air Hockey game using an **Arduino Mega 2560**. It features a countdown timer, score detection using IR sensors, a 7-segment display for showing scores, and a start button. The entire circuit is **simulated using Proteus**.

---

### ?? Features

* Countdown timer to control game duration
* Start button to begin the match
* Score detection via **IR sensors** placed in each goal
* Real-time score display on **7-segment displays**
* Uses **7448** and **ULN2803** ICs for driving the 7-segment displays
* Fully simulated in **Proteus**
* Code written in **C++** using the Arduino framework

---

### ?? Hardware Requirements

* Arduino Mega 2560
* 2x IR Sensors (one for each goal)
* 2x 7-Segment Displays (one for each player)
* 7448 IC (BCD to 7-segment decoder)
* ULN2803 IC (for current driving)
* Push button (Start Game)
* Power supply
* Breadboard and jumper wires
* **Proteus software** for simulation

---

### ?? How It Works

1. Pressing the **Start** button begins the countdown timer.
2. Each time the puck enters a goal, the corresponding **IR sensor** detects it and increases the **opponent's score**.
3. Scores are updated in real-time on 7-segment displays.
4. When the time runs out, the game stops automatically.

---

### ??? Proteus Simulation

The full circuit and game logic are simulated using **Proteus**. The project includes both the Arduino code and the simulation file.

---

### ?? Project Structure

```
AirHockey-Project/
?
??? code/
?   ??? air_hockey.ino         ? Arduino code
?
??? simulation/
?   ??? air_hockey.pdsprj      ? Proteus simulation file
?
??? README.md
??? ...
```

---

### ? How to Run

1. Open the `.ino` file in Arduino IDE and upload it to the **Arduino Mega 2560**.
2. Open the Proteus `.pdsprj` file to run the simulation.
3. Use virtual buttons or signals in Proteus to simulate goals and test functionality.

---

### ?? License

This project is licensed under the **MIT License**. You are free to use, modify, and distribute it. Please keep attribution to the original author.

---

### ?? Contributing

Feel free to contribute to this project by submitting pull requests or opening issues — for example, adding new features like sounds, LCD screens, wireless control, etc.

---

Let me know if you want a downloadable `.md` version or if you'd like a **badge section** (e.g., Arduino, Proteus, License badges) added at the top for extra GitHub polish.
