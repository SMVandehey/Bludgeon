# What is Bludgeon?

Bludgeon is a light weight and flexible TCG system designed to played alongside an ongoing TTRPG campaign. In Bludgeon, players and game masters are encouraged to be creative, creating their own cards
and encounters that match the setting, themes, and story needs of their individual campaigns. In Bludgeon, players can build collections, create decks, and fight friends and foes alike in a trading card game that becomes that becomes part of the story.

Bludgeon comes with a web based client built using Phaser/Typescript, ASP.NET core and SQLite, allowing players across locations to seamlessly play together. The web client contains two modes, manual and automatic. In Automatic mode, players can use a wide variety of pre-programmed Bludgeon cards, and in Manual Mode users can use any custom created cards with the flexibility to manually adjust game attributes as needed.

## Deck collections
Each player has a collection of cards which can be used to create decks which they within the campaign story and can be used to create decks. 

### Deck structure

Decks can contain [[ Valeon to input here]] cards and contain the following elements
| Type | Description |
| ------- | ----------- |
| Hero | 1 per deck |
| Capital City | 1 per deck |
| Terrain Deck | How does this work??? |
| Equipment Deck? | ???????? |
| Combatant/Building/Spell cards | Everything else |

## Gameplay
The game is played on a game board, with players alternating turns. There can be 2-5 players

### Win/loss conditions
The player wins when they are the last player standing.

A player can lose when their hero's life total is reduced below 0 or when their capital city is captured.

### Game Board

The game board is a [[ X by X]] rectangle containing zones. Each zone contains a building space, a combatant space, and a Terrain space.  


### Setup
1. Every game begins with each zone on game board being randomly assigned terrain cards from the encounter terrain deck.
2. Each player places there capital city and there hero onto a zone (hero and city goes into the same zone, the zone must be in the row closest to the player)
3. Each player draws [[ x cards]]
4. Determine which hero card amongst the players has the highest initiative. That player goes first.

### Turn cycle

Upkeep -> Action Phase -> End phase

Upkeep
* Income is added to the players currency total
* Research points are added according to the player's cumulative research score
* Beginning of turn effects of cards, terrain, etc are resolved. The active player can choose in which order these effects are resolved.

Action Phase - The player can execute these actions is any order and execute them any number of times given they meet all other requirements
* Move - players can move each of the combatants they control up to their movement score, once per combatant per turn
* Action: players can choose one of the following actions once per combatant per turn 
    * Attack - Combatants deal damage to each other equal to their power. 
    * Build - A combatant taking the build action reduces a buildings build timer by 1. If the build timer is <= 0, the card is flipped up. 
    * Explore - [[ ???]]

* Play cards from hand - a player can play any number of cards from their hand as long as they have enough currency to pay the cost.
    * When the card is played, reduce the player's income by the card's cost statistic. 
* Draw Card
    * If the player has drawn 0 cards this turn - they can pay 2 research points to draw a card
    * If the player has drawn 1 or more cards this turn they can pay 4 research points to draw a card
    * If the player has drawn 2 or more cards this they can pay 6 research points to draw a card
* Capture
    * A combatant can take control of an opposing building if they have a the *Capture* keyword

