I'm not sure if this is the best way to do this but to load maps i named each tmx (map) file testxy, with x and y being any whole number. The game starts off on map test10.tmx (so x=1 and y=0). Moving left a map and right a map causes x to decrease or increase by 2, respectively. Moving up a map and down a map cause x and y to increase by 1 or x and to decrease by 1, respectively.
The following is an example map order:<br>
72  52  32   22   02<br>
61  41  21   01  -20<br>
50  30  10  -10  -30<br>