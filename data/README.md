# BurgerBurn restaurant list

`burgerburn-restaurants.csv` is the same list the iPhone app ships, written out so it can be published.

`mean-it-fr-restaurants.csv` is kept only so older links keep working. It is an exact copy of `burgerburn-restaurants.csv`.

It was made from a Geofabrik United States extract of OpenStreetMap. Places tagged `amenity=fast_food` were kept when the brand matched one of 27 drive-thru chains (68,853 restaurants). Subway, Chipotle, and Domino's are not included. A point and a building outline for the same chain within 35 meters were kept once. Building outlines were turned into a point. Coordinates are rounded to about a meter. Street addresses are included when OpenStreetMap has them (61,885 restaurants). To ask about how it was made, email meanitfr.support@gmail.com.

`DATA_LICENSE.txt` is the Open Database License notice for this list.
