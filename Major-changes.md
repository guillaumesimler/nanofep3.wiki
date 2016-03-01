# Major changes

## Randomization of the character and gem

The character is no longer automatically displayed as boy (char-boy.png), but as one of the 5 possible characters. 

This was done in putting all the links to the images in an array. The program takes one random value between 0 and 4 which becomes the index of the array it should read.

The same principle is applied to the gem class.

## Gem class

The Gem class creates an extra gem object, which gives extra points (currently 25 points).