# Iteration 1 Design journal

Prototype 1 design journal has been moved [here](https://github.com/sebchampoux/CART315_prototype1_cards/wiki/Prototype-1-Design-Journal).

## Choice of prototype

I decided to push this prototype forward because it was the most simple and complete prototype out of the three I made.  Thus, I judged that I could complete this initial concept with a reasonable amount of efforts, whereas my two other prototypes would have taken a lot more time to complete.

## Incorporation of P1 feedback into this iteration

Here are some issues that were found in prototype one, and the solutions I implemented to fix them:
* **Unclear instructions**: players unfamiliar with the Blackjack game told me they did not know how to play.  I added a main menu screen, which lets the player start a game, or go to an instructions screen.  This screen contains a description of the basic rules of Blackjack, as well as the different actions the player can do in the game.
* **Non-responsive game**: playtesters told me the game felt non-responsive.  Everything happened instantly and it was not clear what was going on (when the player could play, if he won/lost, how much money, etc.).  I slowed down the cards distribution and added a text descripting the outcome of each round (win/loss, how much money was won/lost, etc.)
* **Loss state**: playtesters found out that even if a player's bankroll falls to 0, the game continues.  I added a loss state: if the player loses all his cash, the game ends and the user is returned to the main menu.
* **More possible actions from the player**: in prototype 1, the bet was fixed for each round.  In this iteration, I added an option to let players select their initial bet before each round.
* **Improved game aesthetics**: the look of the game was not my concern in prototype 1.  For this second prototype I improved the look of the game by adding a background, better typography, and nicer buttons.
* **Better ace value algorithm**: this fix is not a result of a playtester's feedback.  My algorithm for selecting the value of aces (1 or 11) was not very good in prototype 1.  I re-wrote this algorithm in order for the value of aces to always maximize the score of a player with respect to the constraint of not busting 21.

In my prototype 1 playtest, I received many great suggestions for enhancing the game (customizable background, possibility to cheat, possibility to do stuff with your money, etc.) I did not incorporate any new features into this iteration.  My goal was to fix the problems of prototype 1 and improve the features already in the game.  If all goes well with this iteration, I will try to incorporate new features into my final version.

## Design questions this prototype answers

The two main issues that arose from prototype one were the lack of instructions, and the non-responsiveness of the game.  My goal this time was to fix both problems.  I wanted to see if with better instructions, the goal and actions of the game would become clear.  I also wanted to see if the results of each round would become clear with additional descriptive text of the game's state.

## Questions for Playtesters

* Did you checkout the instructions?  If yes, did they help you understand how to play?
* Is the progression of the game clear?  (Start of a round, initial bet, cards distribution, player action, win/loss)
* Does the game feel responsive? (Good feedback from the game of what's going on)
* Did you try losing all your cash?  If yes, was the ending of the game acceptable to you?

# Playtesting of iteration 1

## Notes from playtesting

## General analysis of feedback