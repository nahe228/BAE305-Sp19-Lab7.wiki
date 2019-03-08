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
Using last week's lab deliverables as a reference, create an Arduino program that carries out the desired function. This should require the use of analog and digital read and write and will involve lots of trial and error to get the function running. 

# Test Procedure
After building a program that looks like it will carry out the appropriate function, load it on to the Arduino and place the RedBot on the black tape. If it does not complete the function properly, go back into the code and make any necessary changes. 

# Test Results
The results of the lab include successful programming and successful movement of the vehicle. The car successfully turned around the turn when moving either direction and successfully performed a U-turn when meeting the stop tape at the end of each side of the tape. This allowed the car to continuously run back and forth.

Below is the code we wrote to achieve said function:
`
        const int PWMA = 5;
const int AIN1 = 2;
const int AIN2 = 4;
const int STBY = 3;
const int PWMB = 6;
const int BIN2 = 8;
const int BIN1 = 7;


void setup() {
  // put your setup code here, to run once:
Serial.begin (9600);
  digitalWrite (AIN2, LOW);
  digitalWrite (AIN1, HIGH);
  digitalWrite (STBY, HIGH);
  digitalWrite (BIN1, HIGH);
  digitalWrite (BIN2, LOW);
  analogWrite (PWMA, 175);
  analogWrite (PWMB, 150);
}
void loop() {
  // put your main code here, to run repeatedly:
float leftSensorValue = analogRead(A0)/1024.0*5;
  float rightSensorValue = analogRead(A1)/1024.0*5;
  Serial.print(leftSensorValue);
  Serial.print("\t");
  Serial.println(rightSensorValue);
  if  (leftSensorValue < 4.5 and rightSensorValue < 4.5) {
    digitalWrite (AIN2, LOW);
    digitalWrite (AIN1, HIGH);
    digitalWrite (STBY, HIGH);
    digitalWrite (BIN1, HIGH);
    digitalWrite (BIN2, LOW);
    analogWrite (PWMA, 100);
    analogWrite (PWMB, 80); }
   else if (rightSensorValue > 4.7 and leftSensorValue > 4.65) {
    digitalWrite (AIN2, LOW);
    digitalWrite (AIN1, HIGH);
    digitalWrite (STBY, HIGH);
    digitalWrite (BIN1, LOW);
    digitalWrite (BIN2, HIGH);
    analogWrite (PWMA, 200);
    analogWrite (PWMB, 180);
    delay(900); }
   else if (leftSensorValue > 4.5) {
    digitalWrite (AIN2, LOW);
    digitalWrite (AIN1, HIGH);
    digitalWrite (STBY, HIGH);
    digitalWrite (BIN1, HIGH);
    digitalWrite (BIN2, LOW);
    analogWrite (PWMA, 220);
    analogWrite (PWMB, 80); }
  else if (rightSensorValue > 4.5) {
    digitalWrite (AIN2, LOW);
    digitalWrite (AIN1, HIGH);
    digitalWrite (STBY, HIGH);
    digitalWrite (BIN1, HIGH);
    digitalWrite (BIN2, LOW);
    analogWrite (PWMA, 80);
    analogWrite (PWMB, 220); }
  else {
    digitalWrite (AIN2, LOW);
    digitalWrite (AIN1, HIGH);
    digitalWrite (STBY, HIGH);
    digitalWrite (BIN1, HIGH);
    digitalWrite (BIN2, LOW);
    analogWrite (PWMA, 100);
    analogWrite (PWMB, 80); }
  }
      `

# Discussion
The logic behind the code:
I took the code from last week and revised it to run the car. I changed the calibration for the u-turn so that it was less sensitive to hitting a u-turn. 
I used an if loop to make the decisions. First, I placed the regular run code so that it was pre-set to always run in a straight line. Then I used the u-turn code. I did this second because it needed to be the primary motion above the left or right turn. If the other two were placed first, the car would merely turn one way or another even if both sensors were above the black tape. I then put the code for each sensor individually, and to conclude the code, I made the "else" statement the same as the initial if statement so that the car would regularly run in a straight line.