#Game Design for VocabRPG

##Objective

The whole game should be a full RPG in a traditional sense featuring reasonable character development, a rewarding inventory system, challenging level designs and a good plot. However in the combat system, attacks are made by matching words and their meanings as quick as possible, which is to encourage players to memorize English vocabulary. Therefore the target players for this game should be those who use English as a second language. 

On the other hand, the early development of this game (which is in the scope of course 14-836) should be focused on the combat system, so as this design document.

##Gameplay Mechanics

The game with only the combat system should also be a fully featured game. In the simplistic case, only one character could be operated to fight against opponents.

The game should contain two views separated vertically. The upper screen should reflect the combat scene where the character could make normal attacks, special attacks or magic based how they match the words and their meanings. The lower screen is where players do the real word matching, and produce different effects according to the matching speed, patterns and other attributes. For example, some difficult words could have special representations (like a glowing effect) and can make critical attacks for the character.

##Level Design

The level designs should consider opponents of different difficulties, along with the character development like level upgrades, new skills and new equipment.

#Technical

##Scenes

- Main Menu
- Level Select
- Combat Scene
- Character Information
- Inventory System

##Controls/Input

- Touch based controls
- Connect words and meanings to make attacks or magic
- Touch to select items, skills or equipment

##Classes/CCBs

- Scenes
    - Main Menu
    - Level Select
    - Combat Scene
    - Character Information
    - Inventory System
- Nodes/Sprites
    - Entity (abstract superclass)
        - Main character
        - Monsters
    - WorldObject (abstract superclass)
        - Items
        - Equipment
        - Word/Meaning blocks

#Milestones

###Week 1 (2/11 - 2/17/2015)

- Finish Game Design Document

###Week 2 (2/18 - 2/24/2015) - finishing a playable build

- Build simple characters and enemies
- Develop matching mechanism in the lower screen
- Connect matching and combat actions
- Finish basic combat scene

###Week 3 (2/25 - 3/3/2015)

- Add HP and MP to characters and monsters
- Design different actions according to the matching operations in terms of time, pattern and types of blocks

###Week 4 (3/4 - 3/10/2015) - finishing core gameplay

- Finish combat system
- Develop different enemies for different levels

###Week 5 (3/11 - 3/17/2015)

- Develop Level select scene
- Develop inventory system
- Design character development systems

###Week 6 (3/18 - 3/24/2015) - finishing the polish

- Add more effects for matching and fighting
- Integrate analytics
- Screenshots
- Write game description for App store