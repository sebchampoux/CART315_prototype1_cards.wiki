# Design journal for prototype 1

## Design Questions
I've had the desire to create a card game for a while now, mostly as a programming challenge to myself.  I decided to use this first prototype as an opportunity to do it.

Thus, I created a simplified version of the _Blackjack_ cards game.  My goal was to implement some of the basic mechanisms of the game:
* Managing a deck of cards (shuffling, distributing, drawing)
* Counting points correctly
* Managing money and betting on hands
* Win/lose situations and appropriate response from the game
* Allowing the player to choose their actions through a GUI
* Program a simple dealer AI

I believe the prototype successfully answered the above questions, as all of the points above are present, although some could be improved.

This prototype is playable but far from complete.  A lot would have to be improved and added, if I was to push this forward as my final game.

## Questions for playtesters
* Is the goal of the game clear?
* Can you understand the progression of the game (i.e. what's going on)?
* Are the different playable actions clear?
* Are there any additional actions you wish you could perform?

# Playtest

## Notes from playtesting

Here are some general observations made from my playtesters' answers, for each question:

> Is the goal of the game clear?

Yes, if the playtester had general knowledge of the Blackjack game.  Playtesters that knew the rules figured out the prototype quickly, whereas Che wrote that he had to search for the rules on Wikipedia to understand how to play.  When I made the game, I slapped at the last minute a brief text to explain the goal, to ensure that even a tester not familiar with Blackjack could play my prototype.  Being aware that it was not sufficient is good to know, instructions should not be an afterthought.

> Can you understand the progression of the game (i.e. what's going on)?

My testers in general agreed that the progression of the different rounds, the player's play and the dealer's play were simple to follow.  But, the game felt non-responsive.  More feedback to indicate the player's turn, the dealer's turn, victories & losses would make the flow of the game even smoother.

> Are the different playable actions clear?

As for question 1, yes, if the tester had basic knowledge of Blackjack rules.  I understand that a non-initiated player will not intuitively understand what "Stay", "Hit" and "Double down" mean without further instructions.

> Are there any additional actions you wish you could perform?

I've got some very original suggestions here.  In relation to the conventional game's rules, letting the player choose how much s/he bets would be cool.  Adding the missing Blackjack rules (like splitting) as well.  In the "original" suggestions, here is a subset of what I received:
* Letting the player customize the background, the cards back, and so on
* Variations on standard Blackjack rules, like allowing the player to bet on his opponents' hands
* Giving the option to the player of doing stuff with his money (like buying "souvenirs" or power-ups) to motivate him/her to win
* Adding achievements
* Allowing the player to cheat in some way

Some of these are out of the box of what you would expect of a computer card game, which I liked.  I would definitely try to implement one or many of these if I was to push this prototype further.

## Results analysis

The feedback I received was positive in general.  The basic mechanics of the game worked well.  The issues that were brought to my attention lied in the user experience.  More specifically, areas in need of improvement are the game's aesthetic, adding animations, and most importantly, better instructions and feedback to make the progression of the game clear.