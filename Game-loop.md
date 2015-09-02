Each element has a controller (cpu, player). Processor has the game with the elements:

1. Gets all the controllers
1. Stores them for the current turn
1. For each one:
  * Passes control for some action (move, interact) via channel
  * Gets the new Game with the changes and what was done via channel
  * Delay (?)
  * Feedback
  * Pass the turn to the next?
1. Back to 3

Group AI turns together (?).