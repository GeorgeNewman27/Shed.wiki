# Welcome to the Shed Card Game wiki!

### Current features include:
* Load a deck from a csv file (custom cards can be added as long as are called special and have a value of 15, but are yet to be implemented fully)
* Deal cards to up to 6 players (more players coming in the future, with doubled-up decks)
* Play cards from hand to pile, matching certain rules (see implemented rules below)
* If not all of the deck is dealt, pick up from the deck until 3 in hand while a deck remains
* When playing from hand or face ups, if multiple cards have the same value then they are played at the same time (right now you MUST play them at the same time, will fix)
* Once you have no cards in your hand, play from face-ups
* If you pick up with face ups, keep face up to play in face ups and pick up to hand (this differs from pick up with face downs, where you play the face down and pick up the pile and the played card to hand)
* If you can't play from face-ups or hand, pick up pile
* The entire game works with players taking turns

### Implemented rules:
* Playing a 2 resets the deck. 2s can be played on anything
* Playing a 3 is invisible (see top card and play card). 3s can be played on anything
* Playing an 8 skips the next person (and playing multiple 8s skip multiple people). 8s can be played on 8s and lower
* Playing a 9 forces players to play equal to or lower than a 9. 9s can only be played on 9s. If a 3 is played on a 9, the next player must play lower
* Playing a 10 burns the pile and gives another turn

### Rules to implement:
See issues tab
