A guide for changing properties of each room. 

This is assuming that no license of Game Maker Studio will be required. All changes are made through a text file to edit existing elements within a level.

## Before Starting
* Requirements
   * Text editor
* Constraints
   * Unable to create or edit the design of any rooms.
* Things able to change
   * Room
      * Atoms Objects
      * Message
      * Solution
      * Hints

## How to change and edit
Access the file in Atom Puzzler/room_settings.ini

## Limitations
Each room or level have an atom limitation.
For example room 1 solution can only contain 3 atoms (adding anymore atoms will crash the game)<br/>
A list below shows atom limitations per room (this is excluding lab rooms)

* Room 1 - 3 atoms
* Room 2 - 3 atoms
* Room 3 - 4 atoms
* Room 4 - 4 atoms
* Room 5 - 3 atoms
* Room 6 - 4 atoms
* Room 7 - 4 atoms
* Room 8 - 4 atoms
* Room 9 - 5 atoms
* Room 10 - 5 atoms
* Room 11 - 5 atoms
* Room 12 - 5 atoms
* Room 13 - 6 atoms
* Room 14 - 6 atoms
* Room 15 - 6 atoms


### Properties and Definitions
```
[Properties]
message
type
solution
hint
```
* Message
   * A short sentence stating the 'problem' or 'goal' of the room/level
* Type
   * Type '1' is normal room and type '-1' is lab room
* Solution
   * The answer to the problem
* Hint
   * A hint or help feedback for players


### Room Example (Use this as a template)
```
[Room Example]
message="Pick the correct atoms and create methane"
type=1
solution="C, H, H, H, H;"
hint="A natural gas used for fuel for water heaters or cars."
```
* Message
   * 100 characters limit
   * Use [https://wordcounter.net/](https://wordcounter.net/)
* Type
   * This value **MUST NOT BE CHANGED**, all lab rooms have a -1 value and others will have a value of 1.
* Solution
   * Do not do use coefficients or subscripts like "2AlBr3". Use "Br, Br, Br, Al, Al;" instead.
   * The solution is case sensitive 
   * The order or white space does not matter however you MUST use COMMAS to separate each element and END with a SEMICOLON and must be within quotation marks "".
      * Correct Example
         * "Na,O,H;" or "Na, O, H;" or "O, H,Na;"
      * Incorrect Example
         * "na,O,h;" or "Na, O, H" or "o,H, nA;"
* Hint
   * 800 characters limit
   * Use [https://wordcounter.net/](https://wordcounter.net/)