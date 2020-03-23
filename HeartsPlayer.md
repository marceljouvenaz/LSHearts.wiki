this class holds the name of the player and which 8 cards he/she holds

properties
* $mycards array of HeartsCard
* $name string

methods
* __constructor()
* getters and setters, enforce the types
* countCards(), counts the number of cards in the player holds, used by HeartsHand->dealCardToPlayer()
* printPlayerCards(), prints the 8 cards the player holds, used by HeartsHand->printHands()
* addCard(int $i), adds card $i to the players cards, used by HeartsHand->dealCardToPlayer(int $i), sets the card to not played
* playCard(int $suit), plays a card for the player, used by HeartsHand->playSingleRound(), if $suit == 0, it plays a random card, otherwise it tries to play a card in a matching suit. 
