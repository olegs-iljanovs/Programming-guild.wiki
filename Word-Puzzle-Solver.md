# Problem Statement:

You are tasked with creating a Word Puzzle Solver. The program will take a grid of letters and a list of target words, then find all occurrences of the words in the grid. Words can be found horizontally, vertically, or diagonally, and in both forward and reverse directions.

## Features:

   Grid Input:
    Accept a grid of letters from the user or load a predefined grid.
    Example:
          grid = [
    ['C', 'A', 'D', 'D'],
    ['A', 'A', 'T', 'E'],
    ['T', 'O', 'G', 'O'],
    ['D', 'E', 'S', 'K']
     ]

   Word List:
    Accept a list of target words to search for.
    Example: ["CAT", "DOG", "DESK", "RATE"]

   Word Search:
    Find each word in the grid in all possible directions:
        Horizontally (left to right and right to left).
        Vertically (top to bottom and bottom to top).
        Diagonally (all diagonal directions).

   Visualize Found Words:
    Highlight found words in the grid (e.g., by replacing their letters with *).

   Interactive Output:
    Display the grid with found words highlighted.
    List all found words with their coordinates and directions.

### Input Parameters:

    1.Grid:

        A 2D list of uppercase letters.

    2.Target Words:

        A list of words to find in the grid.

### Expected Output:

    1.Highlighted Grid:
    * * * D
    * * * *
    E O G O
    * * * *

   2. Found Words:
      CAT: Start(0, 0) -> Direction(0, 1)
      DESK: Start(3, 0) -> Direction(0, 1)
      RATE: Start(1, 0) -> Direction(0, 1)

   3. Missing Words:
      DOG


### Rules:
1. Implement the solution using Object-Oriented Programming (OOP).
2. Develop unit tests for the methods you have added.
3. Do not use AI tools for the implementation.
4. Avoid copying solutions.