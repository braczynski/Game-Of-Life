# Game of Life in LabVIEW

This repository contains an implementation of Conway's Game of Life, developed entirely in NI LabVIEW. The application allows users to simulate the evolution of cellular automata on a grid, based on a set of configurable rules.

## Features

*   *Classic Simulation:* Simulates the standard rules of Conway's Game of Life.
*   *Configurable Rules:* Customize the birth and survival rules for the cells.
*   *Adjustable Board:* Set the dimensions of the simulation grid.
*   *Custom Colors:* Change the colors for active cells and the background.
*   *Save & Load States:* Save the current board configuration and initial patterns to a CSV file, and load them back into the simulation.

## How to Run

### Prerequisites

*   NI LabVIEW 2025 or a newer version.

### Steps

1.  Clone this repository to your local machine:
    
    git clone https://github.com/braczynski/Game-Of-Life.git
    
2.  Open the game_of_life.lvproj file using the LabVIEW Project Explorer.
3.  From the project tree, open main.vi.
4.  Run main.vi to start the simulation. You can interact with the controls on the front panel to modify the simulation in real-time.

## Configuration

The simulation can be configured through the front panel of main.vi or by loading a .csv file.

### Loading from a File

The application can load an initial state from a CSV file (e.g., files/test1.csv). The file format is a key-value pair, as shown below:

| Key              | Description                                                                 | Example Value |
| ---------------- | --------------------------------------------------------------------------- | ------------- |
| Life           | The number of neighbors required for a live cell to survive.                | 23          |
| Birth          | The number of neighbors required for a dead cell to be born.                | 3           |
| X Dim Scale    | The width of the grid.                                                      | 50          |
| Y Dim Scale    | The height of the grid.                                                     | 50          |
| Color Background | The background color in decimal format.                                     | 16448250    |
| Color Active   | The active cell color in decimal format.                                    | 0           |
| Init condition | A flattened 1D array representing the initial state of the 2D grid. | 0,0,1,1...  |

## Project Structure

*   main.vi: The main VI that serves as the entry point and user interface for the application.
*   game_of_life.lvproj: The LabVIEW project file that organizes all the VIs and dependencies.
*   /vis: A directory containing the core functional VIs for the simulation, including grid evolution (Evolve_Grid.vi), drawing (draw.vi), and file I/O (SpreadsheetString_to_setup.vi).
*   /controls: Contains custom LabVIEW controls used in the front panels.
*   /files: Includes example .csv files for loading initial patterns.