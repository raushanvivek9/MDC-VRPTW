# MDC-VRPTW
The Multi-Depot Capacitated Vehicle Routing Problem with Time Windows
ABSTRACT
Efficient routing of vehicles plays a fundamental role in reducing operational costs, meeting delivery deadlines, and improving customer satisfaction. This project focuses on solving the Multi-Depot Capacitated Vehicle Routing Problem with Time Windows (MDC-VRPTW) using a hybrid optimization technique.

First, the optimal routes are computed using Mixed Integer Linear Programming (MILP)
through the CBC (Coin-or Branch and Cut) solver. 

Next, real-time disruptions such as traffic congestion, accidents, or heavy rainfall are simulated by updating road-travel costs. To quickly recompute feasible routes, the system uses Dijkstra’s shortest-path algorithm for dynamic re-routing.

This hybrid solution provides a robust, scalable approach that combines the global optimality of MILP with the speed of Dijkstra, thereby enabling real-time logistics planning under uncertain conditions. 
1	Introduction

1.1.	Purpose and Objectives

This report documents the development, implementation, and validation of a hybrid opti- mization system for complex vehicle routing in dynamic urban environments. The primary objectives were:

1.	To develop a mathematically rigorous solution for the MDC-VRPTW
2.	To incorporate real-time traffic adaptability into traditional optimization frame- works
3.	To  demonstrate practical feasibility through constraint-compliant  routing
4.	To establish a foundation for scalable logistics optimization systems

1.2.	Problem Context
Given:
•	Several depots
•	A set of customers with demands and time windows
•	A fleet of vehicles with limited load capacity
•	A fully connected transportation graph
Find:
•	Optimal assignment of customers to vehicles
•	Optimal sequence of visits
•	 Minimum total route distance
•	Feasible schedules within time windows
•	Real-time updated routes during traffic or heavy rain
•	Additionally, the system must support dynamic re-routing to handle unexpected events.

1.3.	Methodology Overview
The hybrid approach is executed in two sequential yet interdependent phases
1.3.1 Dual-Phase Hybrid Architecture
The proposed methodology operates through a carefully designed two-phase architecture:
Phase 1: Global Optimization using MILP
•	Objective: Compute optimal baseline routes considering all static constraints
•	Technique: Mixed Integer Linear Programming (MILP)
•	Solver: CBC (Coin-or Branch and Cut) via PuLP interface
•	Output: Globally optimal routes, schedules, and assignments
Phase 2: Dynamic Adaptation using Graph Algorithms
•	Objective: Rapid response to real-time disruptions
•	Technique: Dijkstra’s shortest path algorithm
•	Trigger: Traffic events, weather conditions, road closures
•	Scope: Local re-routing of affected segments only
•	Output: Updated feasible routes maintaining original assignments
