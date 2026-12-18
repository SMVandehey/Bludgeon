# Roadmap to Minimum Viable Product
The goal of this document is provide a series of critical capabilities needed to allow new players to play Bludgeon. This includes, broadly speaking:
1. A documented a ruleset that can handle cards with no textbox description outside a list of critical keywords (e.g income generation, power, health, etc.)
2. A web client client that can track player collections, decks, etch and run matches automatically with a curated selection of simplified cards. 
3. A capability to import/parse existing assets into a machine readable format

# Requirements Gathering

In order to create a documented ruleset, we need to answer a few open questions.
- [ ] What are the mechanics present in every game or nearly every game, regardless of what cards the players select for their decks?
- [ ] Are there any features of the gameplay section in the Bludgeon Overview that are missing? I.e explore, building, or deck requirements?
- [ ] What will be the first set of curated cards, suitable for a tutorial or simplified engine? Do they already exist or do we need to design cards explictly for this purpose?


# Web client critical path
In order to create the web client, we need to do the following:

- [x] Determine what technologies we will use
- [ ] Create a robust data model for the following
  - [ ] Users/Players
  - [ ] Decks
  - [ ] Cards
    - [x] Combatants
    - [ ] Terrain
    - [ ] Buildings
    - [ ] Spells
  - [ ] Game state
    - [ ] Board state
      - [ ] Zones
    - [ ] Player state
- [ ] Develop the import functionality
  - [x] Create import agent
  - [ ] Implement skills
    - [x] Combatants
    - [ ] Terrain
    - [ ] Buildings
    - [ ] Spells
- [ ] Create database and import existing cards
- [ ] Develop player story for building decks
- [ ] Develop user story for starting match
- [ ] Define and develop core gameplay loop for a match cycle
- [ ] Login functionality
- [ ] Acquire/configure public hosting
