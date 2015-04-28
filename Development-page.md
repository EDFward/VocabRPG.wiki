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

# Milestones

## Week 6 (3/16 – 3/20/2015)


1. Start to develop the user data management system [ √ ]
2. Show the user’s status in the screen [ √ ]

## Week 7 (3/23 – 3/27/2015)

1. Continue to finish the memory model (presentation) [ √ ] 
2. Pick Word Mechanism [ √ ]  
3. Design the level transition  [ √ ]  
    - Add one monster and a scene  [ √ ]  

## Week 8 (3/30 – 4/3/2015)

1. Display the relationship between character and memory model [ √ ]
    - Hero's HP and attack strength [ √ ]
2. Design difficulty change [ √ ]
3. Design and refine the level transition mechanism [ √ ]

## Week 9 (4/6 – 4/10/2015)
1. Design and implement different monsters and different word choosing mechanism [ √ ]
2. Implement most levels [ √ ]

## Week 10 (4/13 – 4/17/2015)
1. Polish and finish the user data management system and memory model [ √ ]

## Week 11 (4/20 – 4/24/2015)
1. Design and implement the start page of the game [ √ ]
2. Integrated Analytics [ √ ] 

## Week 11 (4/27 – 5/1/2015)
1. Prepare for the game presentation [ √ ] 