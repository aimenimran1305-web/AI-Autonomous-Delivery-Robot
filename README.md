# AI Autonomous Delivery Robot
### Intelligent Path Planning and Dynamic Obstacle Avoidance

## Project Overview

AI Autonomous Delivery Robot is an Artificial Intelligence-based robotics project designed to navigate automatically from a starting point to a destination while avoiding obstacles.

The system uses the **A* (A-Star) Pathfinding Algorithm** to calculate an efficient route. Python processes the selected route and converts it into movement and turning commands, which are transmitted to an ESP32 microcontroller through serial communication.

When an obstacle is detected, the robot stops, updates the blocked path, and calculates an alternative route to continue towards its destination.

The project demonstrates the practical use of Artificial Intelligence, robotics, pathfinding algorithms, and embedded systems in autonomous delivery applications.

## Project Objectives

- Develop an autonomous robot navigation system.
- Implement the A* pathfinding algorithm.
- Enable automatic movement towards a selected destination.
- Detect obstacles in the robot's path.
- Recalculate alternative routes when obstacles are detected.
- Integrate ESP32 for physical robot control.
- Establish serial communication between Python and ESP32.
- Improve navigation through intelligent path planning.

## Key Features

- **A* Pathfinding Algorithm:** Calculates an efficient route between the starting point and destination.
- **Autonomous Navigation:** Allows the robot to follow calculated movement instructions.
- **Obstacle Detection:** Detects obstacles that block the robot's path.
- **Dynamic Path Recalculation:** Finds an alternative route when the original path becomes blocked.
- **ESP32 Integration:** Controls the physical robot using a microcontroller.
- **Serial Communication:** Transfers movement and turning commands between Python and ESP32.
- **Emergency Stop:** Provides an option to stop robot movement immediately.
- **Real-Time Status Updates:** Monitors robot connection, movement, and navigation status.

## Technologies Used

- Python
- A* Pathfinding Algorithm
- ESP32 Microcontroller
- Serial Communication
- Obstacle Detection Sensor
- Robot Motors

## How It Works

1. The user selects the starting point and destination.
2. Obstacles are identified in the grid environment.
3. The A* algorithm calculates an efficient route.
4. Python converts the calculated route into movement and turning commands.
5. Commands are transmitted to the ESP32 through serial communication.
6. The robot follows the calculated route.
7. When an obstacle is detected, the robot stops and the system updates the blocked path.
8. The A* algorithm calculates an alternative route.
9. The robot continues towards the destination using the updated route.

## Project Structure

```text
AI-Autonomous-Delivery-Robot/
│
├── main.py
├── robot_auto_controller.py
├── robot_communication.py
├── requirements.txt
└── README.md
```

## Installation and Setup

**1. Clone the Repository**

```bash
git clone <repository-url>
```

**2. Navigate to the Project Folder**

```bash
cd AI-Autonomous-Delivery-Robot
```

**3. Install Dependencies**

```bash
pip install -r requirements.txt
```

**4. Connect the ESP32**

Connect the ESP32 to the computer using a USB data cable and select the appropriate COM port.

**5. Run the Application**

```bash
python main.py
```

## Team Members

| Name | Registration No. |
|---|---|
| Aimen Imran | B-29802 |
| Ahad Farooq | B-29944 |
| Aziza Asad | B-30224 |
| Amra Adnan | B-30234 |
| Maryam Ishfaq Ali | B-30378 |

## Future Enhancements

- Wireless communication between the computer and robot.
- Automatic environment mapping.
- Improved navigation in real-world environments.
- Delivery tracking and monitoring.
- Advanced obstacle detection techniques.

## Academic Information

**Department:** Computer Science  
**University:** University of South Asia

**Project:** AI Autonomous Delivery Robot

**Project Domain:** Artificial Intelligence and Robotics

---

*Developed as an academic project at the University of South Asia.*
