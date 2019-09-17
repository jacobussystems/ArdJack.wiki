# [[shield.png | width=100px | alt=Shield]] Shields

A 'Shield' is a user object that allows a Device's Parts to be changed to correspond to those of a shield added to an Arduino board.

ArdJack includes code for two shields:

* Arduino Multi-Function Shield (AMFS).
* ThinkerShield (MAAS, https://thinkershield.maas.museum/).


## Interacting with Shields

* Use the ADD command to create a Shield.
* Use the CONFIGURE command to configure a Device to use a Shield.
* Use the DELETE command to delete a Shield.
* Use the DISPLAY command to view a Shield (or just type the Shield's name as a command).
* Use the DISPLAY SHIELDS command to view all current Shields.


## Examples

To create a Shield for the `ThinkerShield` product and setup Device `ard` to use it, using the ADD and CONFIGURE commands:

`add shield shield0 thinker`
`configure ard shield=shield0`


## Implementation

Class | Source files
--- | ---
`Shield` | Shield.h <br/> Shield.cpp
`ShieldManager` | ShieldManager.h <br/> ShieldManager.cpp

