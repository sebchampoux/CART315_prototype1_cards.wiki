[Download executable here](https://booink.itch.io/cart315-blackjack)

## Changes made to the final version

* **Sum indicator**: as requested by some testers, I added an indicator next to each hand of card to indicate the sum of each respective hand.
* **Sound effects**: I added sound effects to signify some important events in the game.  More precisely, when a player bets, when cards are distributed, and when a player's turn starts.
* **Improved UI**: I stylized a few UI elements which still had their ugly default Unity look.
* **Added an ending condition**: in addition to the game stopping if the player loses all his money, the game now also has a win state, triggered if the player's bankroll exceeds $1500.  I liked the initial play to infinity, but some testers felt that it would be better if the game ended at some point.
* **Fixed the double down**: one tester told me about some issues with the double down (worked even if the player did not have sufficient money, and the bet amount was not updated correctly).  I fixed these issues and I believe that the double down feature now works as it should.