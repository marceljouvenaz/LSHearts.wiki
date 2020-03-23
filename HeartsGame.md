This is the top level class. 

It holds one property: 
* $myHand instance of HeartsHand. (refactor $myHand to $myhand)

It holds such self explanatory methods like: 
* __construct()
* getMyhand()
* setMyhand()

The less obvious ones are:
* play(), this is the main method that deals and plays hands until someone has lost
* resetHand(), this sets $myHand to no cards have been dealt
* continueHand(), checks whether the game should continue. If a player has 50 or more points it returns false, and the game stops looping
* dealHand(), deals 8 random cards to each player, all cards set to not played
* printHand(), prints each players hand after the cards have been dealt 
* playHand(), actually play the game of Hearts
* printScore(), print the score every time a hand has been played.