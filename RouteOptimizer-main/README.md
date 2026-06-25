# Flight Route Optimizer

## Overview
Models 25 major Indian airports as graph nodes,
implementing Dijkstra's algorithm to find the
shortest flight route between any two cities.

## Features
- 25 major Indian airports modeled as graph nodes
- Shortest path calculation using Dijkstra's Algorithm
- Displays complete route with total distance in km
- Graph visualization using Gnuplot

## How to Run
g++ main.cpp graph.cpp algorithm.cpp -o main
./main

## Input
Select source and destination city from the list

## Algorithm
- Dijkstra's Algorithm — O(V²) implementation
- Adjacency List representation using vector of pairs
- Path tracing using previousNodes vector

## Acknowledgements
Modified and enhanced for educational purposes