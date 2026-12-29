# Staus of this page

This page is under construction. We are working on translating a Swedish
workshop on designign and re-designing a game with a graphical user
interface to English. The workshop is an introduction to object oriented
analysis and design with UML and reasoning on what classes/objects
should have what responsibilities, different perspectives on these
responsibilities etc.

# The cave game example

We'll work on an old Java assignment for a "cave game" (a version of the
old game Colossal Cave) with a GUI and make a re-design of the
assignment. We'll start with analysing [the old assignment
specification](\_media_Old_specifications_anonymized.pdf.md) and see
what flaws it has, and then we'll move on to a more object oriented
design in three "sprints", each one getting us a step closer to a full
implementation of the cave game.

The plan for this mini-assignment (or mini course) is:

- We'll produce the Cave game in three "sprints":
  - Sprint 1 - Limitied "features" - Move around in the Cave, Pick stuff
    up and Drop things down
  - Sprint 2 - More "features" - Rules for if stuff can be picked up,
    refactoring of some classes, Exceptions
  - Sprint 3 - Even more "features" - Rules for certain special rooms

## Introduction and Sprint 1

In this first sprint, we'll analyse an old specification for writing
this game. As it turns out, this specification isn't perfect and we'll
discuss what can be done better when writing a specification. We'll end
up with a new specification for Sprint 1 with a limited set of features.

After this, we'll also discuss a UML for the classes we'll write during
this first sprint.

### Preparations

Read the [the old assignment
specification](\_media_Old_specifications_anonymized.pdf.md)

See the following video lectures:

- *Video collection - a lot of videos - see below for PDFs*: [Cave
  Game - Sprint 1](https://vimeo.com/channels/1242822)
  - [Cave - Sprint 1 - Analyzing the old specification
    I](https://vimeo.com/216824379) (sid 1-7 i
    [pdf](\_Media_Analysing_the_old_specification.pdf.md))
  - [Cave - Sprint 1 - Analyzing the old specification
    II](https://vimeo.com/216824359) (sid 7-13 i pdf)
  - [Cave - Sprint 1 - Analyzing the old specification
    III](https://vimeo.com/216824338) (sid 13-24 i pdf)
  - [Cave - Sprint 1 - Analyzing the old specification
    IV](https://vimeo.com/216824320) (sid 24-30 i pdf)
  - [Cave - Sprint 1 - Analyzing the old specification
    V](https://vimeo.com/216824296) (sid 31-41 i pdf)
  - [Java Cave Game - Sprint 1 - Designing
    1](https://vimeo.com/218012348)
  - [Java Cave Game - Sprint 1 - Designing
    2](https://vimeo.com/218012388)
  - [Java Cave Game - Sprint 1 - Designing
    3](https://vimeo.com/218012370)
  - [Java Cave Game - Sprint 1 - Designing
    4](https://vimeo.com/218012359)
  - [Java Cave Game - Sprint 1 - Designing
    5](https://vimeo.com/218012334)
  - [Java Cave Game - Sprint 1 - UML 1](https://vimeo.com/218155177)
  - [Java Cave Game - Sprint 1 - UML 2](https://vimeo.com/218155152)

### Lectures

- Lecture: [Analysing the old specification
  (PDF)](\_Media_Analysing_the_old_specification.pdf.md)
  - [the old specification is
    here](\_media_Old_specifications_anonymized.pdf.md)
- Lecture: Re-interpretation of the old specification and Javadoc for
  the new classes
  - Hand-out - [Sprint 1 -
    Specification](\_Media_Sprint_1\_-\_Specification.pdf.md) - limited
    features of the game
- Lecture: [Designing the Sprint 1 version and UML
  (PDF)](\_Media_Designing_the_Sprint_1_version.pdf.md)
- Lecture: [Sprint 1 UML - Walk-through - a tiny introduction to
  UML(TM)](\_Media_Sprint_1_UML\_-\_Walk-through.pdf.md)

### Practice

- Students implement the UML classes (with help of the Javadoc)
  - Resource:
    [javadoc](https://github.com/progund/design-patterns-extra/tree/master/doc)
    and [UML for Sprint 1](\_Media_UML_for_Sprint_1.pdf.md).
  - Resource: - PNG with the UML: [UML for Sprint 1
    classes](https://github.com/progund/design-patterns-extra/blob/master/resources/uml/Version1Cave.png)
  - Resource: - Some classes we have written for you: (CaveInitializer
    and Things) and some GUI code (MainGui, MainFrame etc)
    - Download from <https://github.com/progund/cave-sprint-1>
  - You need to write the classes (by looking at the UML and Javadoc):
    Player and Room (Thing is given to you)

## Sprint 2

We'll discuss Player movements between rooms, how to decide what
class/object has what responsibilities, how to add rules for which
things can be picked up etc.

### Preparations

See the following video lectures:

- [Java Cave Game - Sprint 2 - Player movements
  1](https://vimeo.com/218446014)
- [Java Cave Game - Sprint 2 - Player movements
  2](https://vimeo.com/218445993)
- [Cave Game - Sprint 2 - Determining responsibilities
  1](https://vimeo.com/218445981)
- [Cave Game - Sprint 2 - Determining responsibilities
  2](https://vimeo.com/218445952)
- [Java Cave Game - Sprint 2 - Implementing Rules
  1](https://vimeo.com/218617007) (pdf pages: 1-8)
- [Java Cave Game - Sprint 2 - Implementing Rules
  2](https://vimeo.com/218617092) (pdf pages: 9-15)
- [Java Cave Game - Sprint 2 - Implementing Rules
  3](https://vimeo.com/218617073) (pdf pages: 15-17)
- [Java Cave Game - Sprint 2 - Implementing Rules
  4](https://vimeo.com/218617053) (pdf pages: 18-22)
- [Java Cave Game - Sprint 2 - Implementing Rules
  5](https://vimeo.com/218617041) (pdf pages: 23-26)
- [Java Cave Game - Sprint 2 - Implementing Rules
  6](https://vimeo.com/218617024) (pdf pages: 27-30)
- [Java Cave Game - Sprint 2 - Implementing Rules
  7](https://vimeo.com/218616976) (pdf pages: 31-35)

All videos in one channel:

- [Java - Cave Game Sprint 2](https://vimeo.com/channels/1247752) (Vimeo
  channel, English)

### Lectures

- Lecture: Analysing Sprint 1 (we'll talk about your solution and a
  proposed solution)
  - Proposed solution to Sprint one - starting point for Sprint 2 - if
    you didn't make it in time:
    [github](https://github.com/progund/design-patterns-extra/tree/master/sprint-2/se/itu/game/cave)
    (includes working implementations of Room/Player/Thing etc)
- Lecture: How to move on with Sprint 2
- Lecture: Should the Player be allowed to move in a direction where
  there is no Room? [About the Player
  movements](\_Media_About_the_Player_movements.pdf.md)
  - Up until now, we've settled with throwing a RuntimeException when
    this happens (IllegalArgumentException)
  - What if the GUI teams ignores this (catch and forget)?
  - How can we *force* the GUI team to care about this case?
- Lecture: Rules for picking things up [Implementing Rules for
  Thing:s](\_Media_Implementing_Rules.pdf.md)
  - What is a Rule for a Thing, really?
  - Where do we store the Rules?
  - How are rules usually stored in a board game (and in real life)?
- Lecture: Who should have the responsibility for what
  behavior(methods)? [Determining
  responsibilities](\_Media_Determining_responsibilities.pdf.md)
  - - Should the GUI know about the Room class?
  - Also: OO-principle - Law of Demeter
- Lecture: We have arrived in a Specification for Sprint 2 [Sprint 2
  Specification](\_Media_Sprint_2_Specification.pdf.md)
  - UML for
    - ThingRule and Rules
      <https://github.com/progund/cave-sprint-2/blob/master/uml/Player_with_RuleViolationException.png>
  - Illegal movements
    <https://github.com/progund/cave-sprint-2/blob/master/uml/Player_and_Exception_example.png>
  - New responsibilities - New methods in Player - We'll have to change
    the GUI too, since Player has been changed

### Activities

- Implement the Sprint 2 design according to the specification and UML

## Sprint 3

In this sprint, we'll add rules for special rooms.

### Preparations

See the following video lectures:

- [Java Cave Game - Sprint 3 - RoomRule 1](https://vimeo.com/218787042)
- [Java Cave Game - Sprint 3 - RoomRule 2](https://vimeo.com/218787190)
- [Java Cave Game - Sprint 3 - RoomRule 3](https://vimeo.com/218787162)
- [Java Cave Game - Sprint 3 - RoomRule 4](https://vimeo.com/218787125)
- [Java Cave Game - Sprint 3 - RoomRule 5](https://vimeo.com/218787077)
- [Java Cave Game - Sprint 3 - Design RoomRule
  1](https://vimeo.com/218787245)
- [Java Cave Game - Sprint 3 - Design RoomRule
  2](https://vimeo.com/218787315)
- [Java Cave Game - Sprint 3 - Design RoomRule
  3](https://vimeo.com/218787276)
- [Java Cave Game - Sprint 3 - Design RoomRule
  4](https://vimeo.com/218787220)

Reading:

- Read on Oracle - Abstract classes - [Tutorial at Oracle - Abstract
  classes](https://docs.oracle.com/javase/tutorial/java/IandI/abstract.html)

### Lectures

- Lecture: Analysis of sprint 2 - What was new, and what did we also
  have to change in the GUI
- Lecture: What's next? - The Snake and Dragon rooms have special rules
  to them
- Lecture: Producing UML for Sprint 3 - Room Rules
  - RuleBook - changes (storing and fetching also RoomRule:s, default
    rule for most rooms!)
  - Refactoring of Player and Room? - When to check for RoomRule:s?
  - New version of the Cave Initializer - Adding of RoomRule:s to the
    RuleBook
- Sammanfattning vi sammanfattar analys och design från sprint 1-3

### Föreläsningar och presentationer under dagen

- Hand-out: [Sprint 3
  Specification](\_Media_Sprint-3-specification.pdf.md)
- Föreläsning: [Snakes and Dragons - Room
  rules](\_Media_RoomRule\_-\_Snakes_and_Dragons.pdf.md)
- Föreläsning: [Designing the RoomRule
  class](\_Media_Designing_the_RoomRules.pdf.md)
- Hand-out: [UML for Sprint 3](\_Media_UML-Sprint-3.pdf.md)
- Hand-out: Skeleton code för RoomRule and RuleBook (för dem som inte
  vill skriva helt själva)
- Hand-out: A working version for Sprint 2
- Hand-out: CaveInitializer for Sprint 3 - adds RoomRule:s to the
  RuleBook, so the RuleBook have better be modified ;-)
- Hand-out: A working GUI (för dem som inte vill skriva själva)

### TODO

- Fix the rule for the Pirate Chest Room (250) so that when you win, it
  says "You Won!" and all doors close
  - Hint: When have you won? The objective is to be able to pick up the
    chest (requires all keys), but when have you won?
- Fix the death rooms (see "analyzing the old specification"):
  - Set the description to "You are dead, game over, man!" and close all
    doors
- Challenges:
  - Portals - make a room's exit transport you to the first room
  - Sounds - make the Bird sing - Perhaps louder and louder, the closer
    you are to it? (how to decide proximity?)
  - Play a triumphant sound when the chest is picked upp and the user
    wins
  - Play Chopin's death march when the player "dies"
  - Add a menu for saving and loading games - See Serializable - what is
    the game "state"? What classes/objects must be saved?
