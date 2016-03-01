# Major changes

## Randomization of the character and gem

The character is no longer automatically displayed as boy (char-boy.png), but as one of the 5 possible characters. 

This was done in putting all the links to the images in an array. The program takes one random value between 0 and 4 which becomes the index of the array it should read.

The same principle is applied to the gem class.

## Gem class

The Gem class creates an extra gem object, which gives extra points (currently 25 points).

The Gem class does not a lot of variables.
* _x_ coordinates (which will be automatically generated on a random principle - potential values [0, 100, 200, 300, 400])
* _y_ coordinates (" - potential value [65, 85, 235))
--> This guarantees an place on the rock section
* an _Update_ (Boolean), which tells the program when to update and when not.
* an _init_ (Boolean), which tells the program when to draw the image

In order to update the gem class, two conditions must be satisfied:
* _Update_ must be true
* a random figures must be met (currently 1/150th)

At the beginning of the program: 
* the creation of the gem is authorized (_Update_ = true)
* the drawing isn't (_init_ = false)

When the conditions for update are met,
* the coordinates and the image will be "generated"
* the drawing will be enabled (_init_ = true)

The drawing will stop the update (_Update_ = true).

When the player hits the gem (same coordinates),
* the score will be increased
* the gems coordinates will be sent outside scoring range (otherwise the picture disappear, but the coordinates stays increasing the score each time the player hits the spot until the new gem appears)
* the creation of a new gem is authorized (_Update_ = true)
* the drawing is stopped (_init_ = false)