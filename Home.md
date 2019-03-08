## Lab 7
***
### By Julia Parker, Mollye Malone & Nicholas Henry
### February 28, 2019

# Summary
The purpose of the following lab was to create an Arduino code that would successfully direct the motor vehicle around a U-shaped strip of black tape. This was succeeded by using the two light sensors on the front of the car and deriving a code that used the voltage values read from these lasers to direct the car. After creating a successful code, the car was able to repeatedly drive around the turn and produce a u-turn around each end of the tape.

# Materials
- Robot Car
- Black Electric Tape
- A laptop that has Arduino Coding Capabilities
# Assembly Procedure
Using last week's lab deliverables as a reference, create an Arduino program that carries out the desired function. This should require the use of analog and digital read and write. Furhtermore, it will involve lots of trial and error to get the function running correctly. These trails included properly calibrating the output pulse width modulation (PWM) voltages.

# Test Procedure
After building a program that looks like it will carry out the appropriate function, load it on to the Arduino and place the RedBot on the black tape. If it does not complete the function properly, go back into the code and make any necessary changes. 
![](https://github.com/nahe228/BAE305-Sp19-Lab7/blob/master/IMG_0850.PNG)

The changes that were made primarily included modifications to the code that re-calibrated the PWM values. Once a running code was created, the remainder of the testing procedure consisted of a trial and error process with calibrations.
# Test Results
The results of the lab include successful programming and successful movement of the vehicle. The car successfully turned around the turn when moving either direction and successfully performed a U-turn when meeting the stop tape at the end of each side of the tape. This allowed the car to continuously run back and forth.

[Click here](https://github.com/nahe228/BAE305-Sp19-Lab7/blob/master/Lab_7.ino) to view the exact code we wrote to achieve said function.

As seen by the following two pictures, the car was able to successfully produce a u-turn at the end of the tape:

![](https://github.com/nahe228/BAE305-Sp19-Lab7/blob/master/IMG_0847.PNG)

![](https://github.com/nahe228/BAE305-Sp19-Lab7/blob/master/IMG_0848.PNG)

# Discussion
The code that was created utilizes a logic that produces immediate motor responses by the vehicle when there are variations in the light sensor readings. In the following description, the logic behind the code will be explained:

The code begins with initializing all of the desired constants, which will direct the Arduino to use the appropriate pins when the respective input of output voltages are experienced.

The setup writes the analog and digital aspects for the pins that will control each of the motor wheels. 

The void loop of the code includes multiple if statements that will direct the vehicle around the tape. The first if statement drives the car to move on the white tile. Whenever the car is in contact with the white tile, the voltage readings on both of the readers will be lower than 4.5, so this statement simply instructs the car to move in a straight line whenever these are the respective readings.

The first else if statement dictates the u-turn motion for the vehicle. It states that whenever the left sensor has a value above 4.65 and the right one has a value above 4.7 at the same time, which only occurs whenever each sensor is directly above black tape, the left wheel will move in reverse, while the right wheel will speed up. This produces a complete 180 degree turn by the car. The difference in the voltage readings is due to calibration differences in the readers. The readers are too sensitive to have lower values, so in order to prevent spontaneous u-turns from occurring during the large turn while following the tape, these values were modified to lessen the sensitivity of producing a u-turn. In order to assure that the car will begin to move in a straight line after a u-turn, the delay function at the end of the if statement is calibrated to perform a perfect 180 degree turn.

The second else if statement directs the car to adjust its movement whenever the left sensor produces a reading above 4.5. This would occur whenever the left sensor is directly above the black tape, so the car is programmed to speed up the left wheel to straighten the car's path. 

The third else if statement is the same logic as the second else if statement, except it is in respect of the right wheel. 

The last statement, which is an else statement, is a repeated statement as the first if statement. This is included to direct the car to move as if there is not any tape present. This statement is included for a situation where none of the other statements are met, and the car needs direction to move. Also, the else statement is required to conclude the code.

A final remark that needs to be made about the code pertains to the order of each statement. It was found during the testing of the car that the location of the u-turn else if statement was very important within the code. If this statement was placed after the two else if statements that adjust the cars movement by varying the speed of a single wheel respectively, the car would not produce a u-turn whenever it approached the flat piece of black tape. This is due to the fact the one of the else if statements about a single sensor was being met whenever both sensors were above the tape. So, in order to fix this error, the else if statement that requires both of the sensor values to be above the threshold was placed before the else if statements for each of the single sensor else if statements. 
