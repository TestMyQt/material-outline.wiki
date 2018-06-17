## Week 2 - Qt Quick UI:s (31,5h)

_!NB: Page numbers refer to the Qt QML Edition Slide Set!_

### [2.00 QML Hello World](https://github.com/TestMyQt/material-outline/wiki/2.00) (P0 | 0,5h)

* Pages: 14-29

### [2.01 Rectangle, Image, BorderImage, Text](https://github.com/TestMyQt/material-outline/wiki/2.01) (P0 | 2h)

_Objective: Basic types_

* Pages: 14-29, 40-43, 50

### [2.02 Key Handling](https://github.com/TestMyQt/material-outline/wiki/2.02) (P0 | 2h)

* Pages: 83-93

### [2.03 Mouse Handling](https://github.com/TestMyQt/material-outline/wiki/2.03) (P0 | 2h)

* Pages: 67-72

### [2.04 Gestures](https://github.com/TestMyQt/material-outline/wiki/2.04) (P1 | 2h)

* Pages: 78-81

### [2.05 Handlers](https://github.com/TestMyQt/material-outline/wiki/2.05) (P0 | 3h)

* Pages: 107?

### [2.06 Positioners](https://github.com/TestMyQt/material-outline/wiki/2.06) (P1 | 1h)

* Pages: 57?

### [2.07 Anchors](https://github.com/TestMyQt/material-outline/wiki/2.07) (P1 | 1h)

* Pages: 53- 56

### [2.08 Components: Properties, Signals](https://github.com/TestMyQt/material-outline/wiki/2.08) (P0 | 2h)

_Objective: Basic component interface_

* Pages: 99-> ?

### [2.09 Re-usable Components](https://github.com/TestMyQt/material-outline/wiki/2.09) (P0 | 3h)

_Objective: How to create good, re-usable components_

* Pages: 99-> ?

### [2.10 Qt Quick Controls](https://github.com/TestMyQt/material-outline/wiki/2.10) (P0 | 1h)

_Objective: Quick controls_

* Pages: ??

### [2.11 Global Object](https://github.com/TestMyQt/material-outline/wiki/2.11) (P1 | 1h)

_Objective: What is a global object_

* Pages: ??

### [2.12 Behaviour](https://github.com/TestMyQt/material-outline/wiki/2.12) (P1 | 1h)

_Objective: Basic animation_

* Pages: 159

### [2.13 Nested Animations](https://github.com/TestMyQt/material-outline/wiki/2.13) (P1 | 2h)

_Objective: More complicated animation_

* Pages: 163-174

### [2.14 State Machines](https://github.com/TestMyQt/material-outline/wiki/2.14) (P1 | 2h)

_Objective: Fluid UI with state machines_

* Pages: 125-133

### [2.15 Graphics Effects](https://github.com/TestMyQt/material-outline/wiki/2.15) (P2 | 1h)

_Objective: Basic ready-made eye candy_

* Pages: 336?

### [2.16 Basic Particle System: Emitter, Particle](https://github.com/TestMyQt/material-outline/wiki/2.16) (P2 | 3h)

* Pages: 343 ->

### Final Exercise for Part 2 - Reversi

Reversi is a 2-player strategy game, played on board, consisting of 8x8 squares. The game starts with an empty board and players take turns to place 64 discs on the board one at a time. The disks are dark on one site and light on the other. A player places a disk on the board with their assigned colour facing uColours are assign to players. A player places a disk on the board with the player's assigned colour facing up. All disks of the opponent's colour in a straight line and bounded by the disk just placed and another disk of the current player's colour are turned over to the current player's colour. The winner is the player, who has more discs with the player's colour on the board in the end. 

* Create a green board of 64 four green squares and white border line. The board size must react to window size changes.
* Consider creating as re-usable board component as possible.
* Use the QML Flipable type to create disks. Each disk should have a dark and light face, circle-shape, and a border.
* Animate disk opacity and scale, when the disk is flipped. 
* Place the disk on the board, when it is clicked on or touched. Two players can play with a single computer with the same touch or touch device.
* Implement the game logic to flip the disks and determine the winner.
* Use a button to start and pause the game. If the paused game is started, just re-start the game.
* When the game ends, show a dialog to show the winner, the ratio of dark and light disks, and the game time.
* Show at least five last game results: winner, disk colour ratio, and time. Add a push button to show the game results.
* Game results must be persistent. 

