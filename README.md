# 🏙️ CityLink – Smart City Network Planner

![Java](https://img.shields.io/badge/Language-Java-orange)
![Data Structures](https://img.shields.io/badge/Subject-Data%20Structures-blue)
![Status](https://img.shields.io/badge/Status-Under%20Development-yellow)
![Platform](https://img.shields.io/badge/Platform-VS%20Code-blue)

**CityLink** is a Java-based Smart City Network Planner that uses Graph Algorithms and Hashing to manage city locations, road networks, emergency routes, and network connectivity.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Features](#-features)
- [Algorithms Used](#-algorithms-used)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Menu Preview](#-menu-preview)
- [Time Complexity](#-time-complexity)
- [Screenshots](#-screenshots)
- [Technologies](#-technologies-used)

## 🌆 Project Overview

CityLink helps city authorities manage and analyze a city's road network. It provides efficient location searching, road management, network connectivity checking, minimum-cost fibre planning, emergency dispatch, and fire station location recommendations.

The city is represented as a weighted, undirected graph where locations are vertices and roads are weighted edges.

## ✨ Features

| Module | Functionality |
|---|---|
| Location Directory | Custom Hashing, Search, Add and Delete |
| City Map | Adjacency List and Matrix |
| Network Check | BFS, DFS and Connectivity |
| Fibre Network Planner | Kruskal and Prim |
| Emergency Dispatch | Dijkstra's Shortest Path |
| Fire Station Planner | Floyd-Warshall |

## 🧠 Algorithms Used

- **Hashing:** Fast location searching using a custom hash function and separate chaining.
- **BFS:** Visits locations level by level.
- **DFS:** Explores connected locations.
- **Kruskal:** Finds a Minimum Spanning Tree using Disjoint Set.
- **Prim:** Builds a Minimum Spanning Tree using a custom Min-Heap.
- **Dijkstra:** Finds the shortest emergency route.
- **Floyd-Warshall:** Calculates shortest distances between all pairs of locations.

## 📁 Project Structure

```text
CityLink/
│
├── Main.java
│
├── data/
│   └── city.txt
│
└── README.md
```

## ⚙️ How to Run

**Requirements:**
- Java JDK 17 or later
- Visual Studio Code
- Extension Pack for Java

**Step 1:** Clone the repository.

```bash
git clone https://github.com/YOUR-USERNAME/CityLink.git
```

**Step 2:** Open the project folder in VS Code.

**Step 3:** Compile the program.

```bash
javac Main.java
```

**Step 4:** Run the program.

```bash
java Main
```

Make sure `data/city.txt` exists in the project folder before running.

## 🖥️ Menu Preview

```text
====================================
       CITYLINK NETWORK PLANNER
====================================

1. Location Directory (Hashing)
2. City Map (Graph)
3. Network Check (BFS & DFS)
4. Fibre Network Planner (MST)
5. Emergency Dispatch (Dijkstra)
6. Fire Station Planner (Floyd-Warshall)
0. Exit

Enter choice:
```

## ⏱️ Time Complexity

Let V represent the number of vertices and E represent the number of edges.

| Algorithm | Time Complexity |
|---|---|
| Hash Search | O(1) Average, O(V) Worst |
| BFS | O(V²) |
| DFS | O(V²) |
| Kruskal | O(E²) in this implementation |
| Prim | O((V² + E) log E) |
| Dijkstra | O(V²) |
| Floyd-Warshall | O(V³) |

*Note: BFS, DFS and Dijkstra use an adjacency matrix. Kruskal uses a simple sorting technique.*

## 📸 Screenshots

Add screenshots of your actual program output here after testing.

<details>
<summary>📍 Module 1: Location Directory</summary>

Add your Hash Table and location search screenshots here.

</details>

<details>
<summary>🗺️ Module 2: City Map</summary>

Add adjacency list and adjacency matrix screenshots here.

</details>

<details>
<summary>🔍 Module 3: Network Check</summary>

Add BFS, DFS and connectivity screenshots here.

</details>

<details>
<summary>🌐 Module 4: Fibre Network Planner</summary>

Add Kruskal and Prim screenshots here.

</details>

<details>
<summary>🚑 Module 5: Emergency Dispatch</summary>

Add Dijkstra route screenshots here.

</details>

<details>
<summary>🚒 Module 6: Fire Station Planner</summary>

Add Floyd-Warshall and fire station recommendation screenshots here.

</details>

## 🛠️ Technologies Used

- Java
- Visual Studio Code
- Graph Data Structures
- Hash Tables
- File Handling
- Graph Algorithms

## 🎓 Academic Information

**Course:** Data Structures Lab (CS216L)  
**Project Type:** Individual Mini Project  
**Project Name:** CityLink – Smart City Network Planner  
**Language:** Java

---

**Made as part of the Data Structures Lab Project.**
