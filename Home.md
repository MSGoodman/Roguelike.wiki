Things to add:

#### Event listeners
Replace the current input method with event listeners
---
#### Enemy awareness, behavior types
Give enemies a range of awareness, as well as behavior types. For instance:
* Aggression type:
    * Passive: Enemy does not attack until attacked first
    * Aggressive: Enemy attacks first when character is in attacking range
* Movement type:
    * Static: Enemy never moves
    * Responsive: Enemy does not move until attacked, at which point they pursue the player
    * Natural: Enemy moves in a preset pattern until attacked, at which point they pursue the player
    * Aggressive: Enemy immediately pursues the player once they are in awareness range
---
#### Make _map an attribute of MapObject, rather than a constantly passed argument
