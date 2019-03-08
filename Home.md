Welcome to the BAE305-Sp19-Lab7 wiki!

Logic behind the code:
I took the code from last week and revised it to run the car. I changed the calibration for the u turn so that it was less sensitive to hitting a u turn. 
I used an if loop to make the decisions. First, I placed the regular run code so that it was pre-set to always run in a straight line. Then I used the u-turn code. I did this second because it needed to be the primary motion above the left or right turn. If the other two were placed first, the car would merely turn one way or another even if both sensors were above black tape. I then put the code for each sensor individually, and to conclude the code, I made the "else" statement the same as the initial if statement so that the car would regularly run in a straight line.

# Summary
The purpose of the following lab was to create an Arduino code that would successfully direct the motor vehicle around a U-shaped strip of black tape. This was succeeded by using the two light sensors on the front of the car and deriving a code that used the voltage values read from these lasers to direct the car. After creating a successful code, the car was able to repeatedly drive around the turn and turn around at each end of the tape.
# Materials
- Robot Car
- Black Electric Tape
- Laptop that has Arduino Coding Capabilities
# Assembly Procedure
# Test Procedure
# Test Results
The results of the lab include successful programing and successful movement of the vehicle. The car successfully turned around the turn when moving either direction and successfully performed a U-turn when meeting the stop tape at the end of each side of the tape. This allowed the car to continuously run back and forth.
# Discussion
