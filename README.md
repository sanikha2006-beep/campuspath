# campuspath
To find the shortest path using dsa conce
# 🏫 CampusPath – Smart Campus Route Finder

**CampusPath** is an intelligent campus navigation system designed to help students find the shortest and most convenient walking routes between different campus locations.

The application uses **Graph Data Structures and Dijkstra's Shortest Path Algorithm** to calculate optimal routes based on walkway distances. It also provides a step-free navigation option, allowing users to find alternative routes that avoid stairways.

CampusPath combines algorithmic problem-solving with an interactive visual campus map, making Data Structures and Algorithms concepts practical and easy to understand.

## ✨ Key Features

### 1. Interactive Campus Map
- Provides a visual representation of a fictional campus.
- Displays 12 different campus locations.
- Shows 20 connected walking paths.
- Displays individual walkway distances in metres.
- Allows users to select destinations directly from the map.

### 2. Shortest Route Finder
- Calculates the shortest walking distance between two locations.
- Uses Dijkstra's Shortest Path Algorithm.
- Displays the complete route with intermediate locations.
- Calculates the total walking distance.
- Estimates walking time based on distance.

### 3. Step-Free Navigation
- Provides an alternative route that avoids stairways.
- Automatically excludes stair-connected paths.
- Calculates the shortest available step-free route.
- Compares the shortest route with the step-free route.

### 4. Dynamic Walkway Management
- Allows users to close individual walkways.
- Automatically recalculates routes when a walkway is closed.
- Supports reopening previously closed walkways.
- Provides an option to reopen all walkways.
- Identifies when a destination becomes unreachable.

### 5. Nearby Destination Finder
- Displays reachable campus locations.
- Ranks destinations according to their shortest distance from the selected starting point.
- Uses Stable Insertion Sort to arrange destinations.

### 6. Dijkstra Algorithm Visualization
- Provides a detailed trace of Dijkstra's algorithm.
- Displays the order in which locations are visited.
- Shows calculated distances from the starting location.
- Displays predecessor information for understanding route construction.

### 7. Distance and Time Calculation
- Displays the total journey distance in metres.
- Estimates walking time using a standard assumed speed of 75 metres per minute.
- Displays the distance of each individual route segment.

### 8. Offline Functionality
- Runs directly in a web browser.
- Does not require an internet connection.
- Does not require a backend server or database.
- Uses embedded WebAssembly for browser-based routing calculations.

### 9. Standalone C Console Application
- Includes a complete C11 console-based version.
- Supports interactive menu-driven navigation.
- Provides route comparison and walkway management.
- Includes demonstration and automated testing modes.

### 10. Automated Algorithm Testing
- Includes a dedicated testing mode.
- Compares Dijkstra's algorithm results against Floyd–Warshall.
- Tests different route combinations, travel modes and walkway closures.
- Performs 6,336 route verification checks.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| C (C11) | Core routing logic and DSA implementation |
| HTML5 | Web application structure |
| CSS3 | Styling and responsive interface |
| JavaScript (ES6) | User interactions and map rendering |
| SVG | Interactive campus map graphics |
| WebAssembly (WASM) | Executes compiled C routing logic in the browser |
| Python 3 | Optional WebAssembly build automation |
| Zig Compiler | Compiles the C program into WebAssembly |
| GCC | Compiling and executing the standalone C application |

## 🧠 Data Structures and Algorithms

CampusPath demonstrates several important Data Structures and Algorithms concepts:

- **Graph:** Represents campus locations and connecting walkways.
- **Weighted Adjacency Matrix:** Stores connections and walkway distances.
- **Dijkstra's Algorithm:** Finds the minimum-distance route.
- **Stack:** Reconstructs the final route in the correct order.
- **Insertion Sort:** Ranks reachable destinations by distance.
- **Floyd–Warshall Algorithm:** Independently verifies shortest-path calculations.
- **Greedy Algorithm:** Selects the nearest unvisited vertex during Dijkstra's execution.

## ⚙️ How It Works

1. The user selects a starting location and destination.
2. The application constructs a graph using available walkways.
3. Closed walkways and restricted stairways are excluded according to the selected mode.
4. Dijkstra's algorithm calculates the shortest available distances.
5. A stack reconstructs the route from the destination to the starting point.
6. The application displays the route, total distance and estimated walking time.

## 📂 Project Structure

```text
CampusPath/
│
├── CampusPath.html       # Complete offline web application
├── campus.c              # Core C11 routing algorithm
├── README.md             # Project documentation
├── demo-output.txt       # Sample console output
├── preview.png           # Project preview image
│
└── web/
    ├── viewer.html       # Interactive map interface template
    └── build.py          # WebAssembly build script
```

## 🚀 How to Run the Project

### Run the Web Application

1. Download or clone this repository.
2. Extract the project files.
3. Open `CampusPath.html` in Chrome, Edge or Firefox.
4. Start selecting locations and exploring routes.

No installation, server or internet connection is required for the supplied web application.

### Run the C Console Application

Make sure GCC is installed.

Compile:

```bash
gcc -std=c11 -Wall -Wextra campus.c -o campus.exe
```

Execute:

```bash
.\campus.exe
```

Run the demonstration:

```bash
.\campus.exe --demo
```

Run automated tests:

```bash
.\campus.exe --test
```

## 🎯 Project Objectives

- To implement graph-based navigation using real-world-inspired scenarios.
- To understand and demonstrate Dijkstra's shortest-path algorithm.
- To explore the practical application of stacks, sorting and graph representations.
- To provide alternative routes when certain walkways are unavailable.
- To demonstrate how C programming can integrate with modern web technologies through WebAssembly.

## 🔮 Future Enhancements

- Integration with real campus maps.
- Live location tracking using GPS.
- More detailed accessibility information.
- Multiple transportation and navigation modes.
- Campus building search functionality.
- Real-time obstacle and walkway status updates.

## ⚠️ Project Disclaimer

CampusPath currently uses a fictional campus named Willow Campus with sample locations and walkway distances. Walking-time calculations are estimates, and step-free mode only excludes paths marked as stairways. It does not evaluate gradients, surfaces or actual accessibility conditions.

## 👩‍💻 Developer

Developed as a Data Structures and Algorithms project to demonstrate the practical implementation of graph algorithms, route optimization and modern web technologies.

**CampusPath – Find Your Path, The Smart Way!** 🗺️

---

⭐ If you find this project interesting, consider giving the repository a star!
