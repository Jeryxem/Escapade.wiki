New features in relation to hunger levels and a timer, as clarified in the project scope, were implemented in the game’s new version. This brought about the addition of new systems that may not have been mentioned in the project’s vision statement – all of which work together to achieve the tasks laid initially, albeit with minor modifications in feature realization.

# Features and rules related to hunger levels:

* A progress bar representing the player’s energy level starts at 100% when the player initiates a game in Single Player Mode, and slowly decreases automatically as the game keeps running.

* Messages informing the player about their hunger status are shown dynamically based on the energy level, to remind the player to purchase food.

* Informative messages indicating how much food needs to be purchased in kilograms to reach 100% of energy are continuously displayed to help the player manage their budget and not spend more than they need to.

* The game ends when the player’s energy level reaches 0%.

* The exchange rate between food (in kilograms) and mineral points (after mining minerals) is shown in the window’s sidebar, and gets updated at every game level.

* Whenever the player makes a transaction involving mineral points for food, the transaction’s balance is kept as balance for the player, and made available in subsequent transactions.

* The player is shown how much food (in kilograms) they can afford in real time, based on the mineral points that they have. This takes into account the current level’s exchange rate.

* Food purchased cannot be refunded, so the maximum amount of food volume that can be purchased in a single transaction is 300kg. This is to help protect the player’s mineral points in the event the requested amount is mistyped (e.g. “899” instead of “89”. -->

* Transaction requests go through a validation process before being granted. Invalid characters, such as letters or special characters, will be rejected. Decimals are also not valid. Requests for food amounts that cannot be afforded due to lack of mineral points are instantly declined.

# Features related to the timer:

The idea to implement a timer was revamped, so that it no longer relies on native Timer objects available in SwinGame, but rather time in general. Though a clock is displayed to help the player measure their performance in every game by looking at how long they were able to stay alive in the mine and how much mineral points they were able to collect in the levels they progress to, it does not directly control the game states.

It is rather the energy (or hunger) progress bar that determines if the player is eligible to keep playing or not, so long as the player has not been destroyed by an enemy. The moment a game in Single Player Mode begins, the energy progress bar starts decreasing gradually, but very slowly, from 100% to 0%.

By looking at the figures in the bottom panel, the player can then plan their transactions to refill their energy level. The challenge here is therefore to manage the available budget of mineral points to keep energy levels high by purchasing enough food, without running low on points to purchase weapons for defence against enemies.

## Logic for energy levels:

The amount of food to purchase is determined by an energy value in the game, which is modified every time the player reaches a new level. To simulate real life situations, however, the amount of food required to keep energy levels high decreases. That is because the more one trains themselves to survive on low amounts of food, the more they can last for long periods without eating, while maintaining enough energy for basic activities.

# Other enhancements by Isaac

* Display of enemies left to destroy at every level
* Display of weapon type purchased by the player (Single Player mode only)
* Display of ammunition/projectiles available in the player’s inventory
* Display of total minerals mined, which are still available
* Display of total minerals mined by value, which are still available
* Display of the total value of minerals (i.e. mineral points), which is still available
* Display of instructions in Two Player Mode
* Control/restriction of features in Two Player Mode
* Formatting of the bottom panel and all panels in the sidebar

# Screenshot
Below is a demonstration of all features at once, highlighted with red rectangles:

![Screenshot of the Escapade game](https://i.ibb.co/WvQ90F2/screenshot.png)



