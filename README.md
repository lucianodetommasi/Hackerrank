# HackerRank N-Puzzle

N-Puzzle Solver Using A* Algorithm
This project is a Python implementation of an N-Puzzle solver using the A* search algorithm with Manhattan distance as the heuristic.

The N-Puzzle (e.g., 8-puzzle, 15-puzzle) consists of a grid of numbered tiles with one empty space. The goal is to slide tiles into the correct order using the fewest moves possible.

Features:
Solves N×N sliding tile puzzles.
Uses A* (A-star) search algorithm with Manhattan distance.
Automatically checks if the puzzle is solvable.
Moves the blank tile to the top-left corner for consistency before solving.
Optionally includes step-by-step visual output in Jupyter notebooks.
Clean and modular Python functions.

Algorithm Details:
Heuristic: Manhattan Distance
Search: A* (priority queue using heapq)
Solvability Check:
Odd N: even number of inversions.

Even N: inversion count + row of blank must be odd.

