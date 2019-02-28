Welcome to the BAE305-Sp19-Lab7 wiki!

Logic behind the code:
I took the code from last week and revised it to run the car. I changed the calibration for the u turn so that it was less sensitive to hitting a u turn. 
I used an if loop to make the decisions. First, I placed the regular run code so that it was pre-set to always run in a straight line. Then I used the u-turn code. I did this second because it needed to be the primary motion above the left or right turn. If the other two were placed first, the car would merely turn one way or another even if both sensors were above black tape. I then put the code for each sensor individually, and to conclude the code, I made the "else" statement the same as the initial if statement so that the car would regularly run in a straight line.