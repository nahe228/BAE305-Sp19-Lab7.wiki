## Lab 7
***
### By Julia Parker, Mollye Malone & Nicholas Henry
### February 28, 2019

# Summary
The purpose of the following lab was to create an Arduino code that would successfully direct the motor vehicle around a U-shaped strip of black tape. This was succeeded by using the two light sensors on the front of the car and deriving a code that used the voltage values read from these lasers to direct the car. After creating a successful code, the car was able to repeatedly drive around the turn and turn around at each end of the tape.

# Materials
- Robot Car
- Black Electric Tape
- A laptop that has Arduino Coding Capabilities
# Assembly Procedure
Using last week's lab deliverables as a reference, create an Arduino program that carries out the desired function. This should require the use of analog and digital read and write. Furhtermore, it will involve lots of trial and error to get the function running correctly. These trails included properly calibrating the output pulse width modulation (PWM) voltages.

# Test Procedure
After building a program that looks like it will carry out the appropriate function, load it on to the Arduino and place the RedBot on the black tape. If it does not complete the function properly, go back into the code and make any necessary changes. 

The changes that were made primarily included modifications to the code that re-calibrated the PWM values. Once a running code was created, the remainder of the testing procedure consisted of a trial and error process with calibrations.
# Test Results
The results of the lab include successful programming and successful movement of the vehicle. The car successfully turned around the turn when moving either direction and successfully performed a U-turn when meeting the stop tape at the end of each side of the tape. This allowed the car to continuously run back and forth.

[Click here](https://github.com/nahe228/BAE305-Sp19-Lab7/blob/master/Lab_7.ino) to view the exact code we wrote to achieve said function.

# Discussion
The code that was created utilizes a logic that produces immediate motor responses by the vehicle when there are variations in the light sensor readings. 


The logic behind the code:
I took the code from last week and revised it to run the car. I changed the calibration for the u-turn so that it was less sensitive to hitting a u-turn. 
I used an if loop to make the decisions. First, I placed the regular run code so that it was pre-set to always run in a straight line. Then I used the u-turn code. I did this second because it needed to be the primary motion above the left or right turn. If the other two were placed first, the car would merely turn one way or another even if both sensors were above the black tape. I then put the code for each sensor individually, and to conclude the code, I made the "else" statement the same as the initial if statement so that the car would regularly run in a straight line.