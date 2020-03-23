This class handles the behaviour of the separate cards

properties:
* $number, runs from 0 to 31 for 32 cards in the short deck, 42 means number has not been set
* $status, 0 for undefined (an errorstate), 1 for played, 2 for dealt but not played

every other aspect of a card is not a property but a calculated value. 
methods:
* __constructor()
* getters and setters for $number and $status
* getSuit(), calculated from $number, returns an int 
* getFace(), calculated from $number, returns a string 
* getPoints(), a list with points for scoring, returns an int