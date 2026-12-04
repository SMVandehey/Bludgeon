# Roadmap to Minimum Viable Product
The goal of this document is provide a series of critical capabilities needed to allow new players to play Bludgeon. This includes, broadly speaking:
1. A dicumented a ruleset that can handle cards with no textbox description outside a list of critical keywords (e.g income generation, power, health, etc.)
2. A web client client that can track player collections, decks, etch and run matches automatically with a curated selection of simplified cards. 
3. A capability to import/parse existing assets into a machine readable format

# Requirements Gathering

In order to create a documented ruleset, we need to answer a few open questions.
1. What are the mechanics present in every game or nearly every game, regardless of what cards the players select for their decks?
2. Are there any features of the gameplay section in the Bludgeon Overview that are missing? I.e explore, building, or deck requirements?
3. What will be the first set of curated cards, suitable for a tutorial or simplified engine? Do they already exist or do we need to design cards explictly for this purpose?


# Web client critical path
In order to create the web client, we need to do the following:

1. Determine what technologies we will use
2. Create a robust data model for the following
    * Users/Players
    * Decks
    * Cards
        * Combatants
        * Terrain
        * Buildings
        * Spells
    * Game state
        * Board state
            * Zones
        * Player state
3. Develop the import functionality
4. Create database and fill it with starting data
5. Develop the abillity to play a match from start to finish
6. Login functionality
7. Aquire/configure public hosting

