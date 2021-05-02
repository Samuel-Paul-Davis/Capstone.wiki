What are the mechanics, rules and economies you’re basing your project around? What are the larger meta-structures?
Comprehensively detail these core mechanics and features of your game individually (separate the Power Pellets, Ghosts and Cherries!), and cross link them to one another. 
Present as a clearly and consistently formatted combination of images, diagrams and text.
Sometimes a diagram or flowchart can more quickly communicate mechanical ideas than words alone. Consider also using Finite State Machines (FSMs) in these cases.
Link these pages to and from relevant Trello cards in your team's board, so that team members working on tasks can refer easily to the documentation.

# Table of Contents
 1. [[Controls|The Machinery#controls]]
 1. [[Movement|The Machinery#movement]]
    - [[Walking|The Machinery#walking]]
    - [[Climbing|The Machinery#climbing]]
    - [[Running|The Machinery#running]]
    - [[Jumping|The Machinery#jumping]]
 1. [[Puzzle Interactions|The Machinery#puzzle-interactions]]
    - [[Logic Puzzles|The Machinery#logic-puzzles]]
    - [[Physics Puzzles|The Machinery#physics-puzzles]]
 1. [[Water|The Machinery#water]]
    - [[Swimming?|The Machinery#swimming?]]
    - [[Floating Objects|The Machinery#floating-objects]]

# Camera

- The camera change dynamically as the player exits the frame.

# Controls

#### Directional Keys

Directional keys are relative to the player character and not the camera.

W - Forward

A - Left

S - Back

D - Right

The left analog stick on controllers also moves the character.

# Mouse
The player makes use of a tool in-game that uses a cursor operated by the mouse or right analog stick to manipulate objects in the environment.

# Movement

## Climbing

Most walls will be able to be climbed up by some margin. The player will also be able to grab ledges and pull themselves up if applicable.

## Jumping

Space bar - jump

Hold one of the [[directional keys|The-Machinery#directional-keys]] + space bar to jump in that direction

# Puzzle interactions

## Logic Puzzles

* Currents activated via pressure plate or lever.

* Symbol and colour memorisation and input.

* Rotating objects to create an image or a pattern.

## Physics Puzzles

* While hovering the mouse pointer over a physics object, hold left click for the object to follow the mouse.

* Move objects around by pushing or pulling when in contact with the player character.

* Moving objects around to create or reveal an access point.

# Water

## Swimming

- While in the water the player can swim using the directional keys (WASD)

- The player cannot dive under water and can only swim on the surface

- The player can climb out of the water, but only on ledges at the same height as the water.

## Floating Objects

Certain objects float on top of the water allowing the player to use them as a platform to walk across. These objects include:
- Wooden crates
- Other

# Tools

## Environment scanning device

## Climbing kit

### Rappel Line

### Climbing hooks

## Flashlight

# Third-Party Packages

- [TheFirstPerson Controller by boaheck](https://github.com/boaheck/TheFirstPerson)