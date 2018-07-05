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

Reversi is a 2-player strategy game, played on the board, consisting of 8x8 squares. Players take turns to place 64 discs on the board one at a time. The discs are dark on one site and light on the other. Players agree, which side they play. The game starts with four discs placed on the board: two light discs on squares (4, 4) and (5, 5) and two dark ones on squares (5, 4) and (4, 5). The first square is (1, 1). 

A player places a dick on the board with the assigned colour facing up. The placed disc must create a horizontal, vertical or diagonal line with another disc of the same colour in such a way that between the discs, there is one or more discs with the opponent's colour. All opponent's discs bounded by the placed disc and another disc with the same colour are flipped to show the current player's colour. If the player cannot place any disc, the turn changes to the opponent. 

The game ends, when the board becomes full or neither player can place new discs on the board. The player, who has more discs with the assigned colour on the board, wins. 

* Create a green board of 64 four green squares and white border line. The board size must react to window size changes.
* Consider creating as re-usable board component as possible.
* Use the QML Flipable type to create discs. Each disc should have a dark and light face, circle-shape, and a border.
* Animate disc opacity and scale, when the disc is flipped. 
* Place the four initial discs on the board when the game is started.
* Allow the player to place discs on legal positions only.
* Change the turn to another player either after the current player has placed one disc or clicked on a button, which gives the turn to the opponent. 
* Implement the game logic to implement the moves and to determine the game winner in the end. 
* Add a button to start and another button to pause the game. Measure the game duration. When paused, the game duration time should be paused as well. 
* Add a button to finish the game in case no more discs can be placed on the board. Let the players decide, when to use it. No logic implementation required. 
* When the game ends, show a dialog to show the winner, the ratio of dark and light disks, and the game duration.
* Show at least five previous game results: winner, disc colour ratio, and time. Add a push button to show the game statistics. Either custom buttons or Qt Quick Controls can be used.
