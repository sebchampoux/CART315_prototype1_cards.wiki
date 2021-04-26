## Choice of prototype

I decided to push this prototype forward because it was the most simple and complete prototype out of the three I made.  Thus, I judged that I could complete this initial concept with a reasonable amount of effort, whereas my two other prototypes would have taken a lot more time to complete.

## Incorporation of P1 feedback into this iteration

Here are some issues that were found in prototype one, and the solutions I implemented to fix them:
* **Unclear instructions**: players unfamiliar with the Blackjack game told me they did not know how to play.  I added the main menu screen, which lets the player start a game, or go to an instructions screen.  This screen contains a description of the basic rules of Blackjack, as well as the different actions the player can do in the game.
* **Non-responsive game**: playtesters told me the game felt non-responsive.  Everything happened instantly and it was not clear what was going on (when the player could play, if he won/lost, how much money, etc.).  I slowed down the distribution of the cards and added a text describing the outcome of each round (win/loss, how much money was won/lost, etc.)
* **Loss state**: playtesters found out that even if a player's bankroll falls to 0, the game continues.  I added a loss state: if the player loses all his cash, the game ends and the user is returned to the main menu.
* **More possible actions from the player**: in prototype 1, the bet was fixed for each round.  In this iteration, I added an option to let players select their initial bet before each round.
* **Improved game aesthetics**: the look of the game was not my concern in prototype 1.  For this second prototype, I improved the look of the game by adding a background, better typography, and nicer buttons.
* **Better ace value algorithm**: this fix is not a result of a playtester's feedback.  My algorithm for selecting the value of aces (1 or 11) was not very good in prototype 1.  I re-wrote this algorithm in order for the value of aces to always maximize the score of a player with respect to the constraint of not busting 21.

In my prototype 1 playtest, I received many great suggestions for enhancing the game (customizable background, possibility to cheat, possibility to do stuff with your money, etc.) I did not incorporate any new features into this iteration.  My goal was to fix the problems of prototype 1 and improve the features already in the game.

## Design questions this prototype answers

The two main issues that arose from prototype one were the lack of instructions and the non-responsiveness of the game.  My goal this time was to fix both problems.  I wanted to see if, with better instructions, the goal and actions of the game would become clear.  I also wanted to see if the results of each round would become clear with additional descriptive text of the game's state.

## Questions for Playtesters

* Did you check out the instructions?  If yes, did they help you understand how to play?
* Is the progression of the game clear?  (Start of a round, initial bet, cards distribution, player action, win/loss)
* Does the game feel responsive? (Good feedback from the game of what's going on)
* Did you try losing all your cash?  If yes, was the ending of the game acceptable to you?

# Playtesting of iteration 1

## Notes from playtesting

> Did you check out the instructions?  If yes, did they help you understand how to play?

Most players already knew the rules of the game, either because they playtested my first prototype or were familiar with the Blackjack game.  Nonetheless, I received positive comments about the instructions that they were helpful, concise and clear.

> Is the progression of the game clear?  (Start of a round, initial bet, cards distribution, player action, win/loss)

Playtesters told me that the new UI looked great and that it was easy to follow the progression of the game.  Chrysoula commented that even though it was possible to see when interaction was necessary (buttons enable/disable), it took her one or two rounds to figure out.  Adding an additional cue, such as a sound effect, to signify when an interaction is required, would be helpful.

> Does the game feel responsive? (Good feedback from the game of what's going on)

Testers said that the game felt responsive to the player's actions, the game's flow was smooth and easy to follow.  One tester said that he would have preferred if the player had the control to end each round (a button "Next round" instead of starting the following round automatically).  One player also commented that it would be helpful to have an indicator for the sum of a player's hand because math is hard.  I do agree with that though and will probably add this feature in my final version.

> Did you try losing all your cash?  If yes, was the ending of the game acceptable to you?

Players said that the ending, when the player ran out of money, was good and completed the game nicely.  Some players did not realize that the game ran to infinity as long as they had money left, and were unsure if there was an ending condition, such as a certain amount of cash to accumulate.

## General analysis of feedback

General feedback of this iteration was positive, it seems that the improvements I made in this version were worth it and greatly improved the player's experience.  A few small tweaks would improve the game even further.  Based on feedback from this playtest, I think I will make the following changes for the final version:
* Add a sum indicator nearby each player's hand;
* Improve the aesthetic of a few UI elements that still have their original ugly Unity look;
* Add a few sound effects to signify when action from the player is required;
* Maybe add an ending condition (something along the lines of player wins after earning $XX).