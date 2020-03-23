This is the level that holds the information on the four players.

* $myplayers is an array of 4 HeartsPlayer, which will hold the name of the player and their 8 cards.
* $myscore keeps track of the scoreline.
* $startingplayer keeps track of who should open the next round (each player playing 1 card).

methods:
* __constructor()
* getters and setters, used to enforce types as PHP does not enforce the type of objects in an array.
* resetPlayers(), sets the players to holding no cards, executing the logic for HeartsGame->resetHand()
* dealCards(), loops over all cards and deals them to the players (easier than picking random cards and dealing them to players in order, this way the game doesn't have to ask every player whether a card has been dealt before dealing it), executing logic for HeartsGame->dealHand()
* dealCardToPlayer(int $i), takes card $i and deals it to a random player, testing whether that player does't have 8 cards yet. 
* printHands(), prints the name of the players and their cards, executes logic for HeartsGame->printHand(),
* playHand(), plays the game, executes logic for HeartsGame->playHand()
* playSingleRound(), every player plays 1 card, output in an array of HeartsCard,
* printSingleRound(array $round), print what happened in playSingleRound(), 
* calcScore(array $round), calculate the points from playSingleRound(), also edits $myscore,
* printScore(), prints total score from $myscore,



