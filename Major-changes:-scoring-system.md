## Scoring System

The score will:
* slowly increase while staying on the _rocks_
* jump by 10 points while reaching the _sea_. This will also reset the player on the _grass_.
* skyrocket by 25 points by catching a gem. 

This is driven by one variable (_player.score_) and two functions (_checkCollision()_ and _increaseScore()_).
* _checkCollission()_ manages the hits (gem or bucks)
* _increaseScore()_ manages (i) the small increase of the score as well as (ii) its display (red for negative scores, green for positive ones)

**Update 2016 03 02**
As the score is an attribute of the sole player, the function can be encapsulated as a part of the object (simplifying its use)