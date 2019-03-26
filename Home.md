# Lab 8 - Transistors and Transistor Switches

# By: Olivia Lohre and Chrissy Witt
# Summary
The goal of this lab is to program a fan to remain off for 10 seconds, ramp up for 30 seconds, stay at full speed for 10 seconds, and then ramp down for 30 seconds, repeating this process over and over again. We also build 5 different circuits using 5V.

# Materials
- Arduino
- Fan
- Circuit wires

# Assembly Procedures
1. Build circuit 1

![Picture1](https://user-images.githubusercontent.com/46691724/54951021-06e5a200-4f19-11e9-903c-07592b8639ef.png)

2. Build circuit 2

![pic2](https://user-images.githubusercontent.com/46691724/54951069-21b81680-4f19-11e9-9423-c8019d0ff61e.png)

3. Build circuit 3

![pic3](https://user-images.githubusercontent.com/46691724/54951094-309ec900-4f19-11e9-9386-4c9a804326ea.png)

4. Build circuit 4

![pic4](https://user-images.githubusercontent.com/46691724/54951113-3bf1f480-4f19-11e9-8be0-78b2e772a828.png)

5. Build circuit 5

![pic5](https://user-images.githubusercontent.com/46691724/54951137-47ddb680-4f19-11e9-8424-324b750f88eb.png)

# Test Equipment
- DMM multimeter
- Power supply
- Arduino
-Potentiometer

# Test Procedures
1. First we tested different locations on the first circuit and measured the voltage running across the different locations with the switch turned on and off. 
2. We then build the 2nd circuit and again tested the voltage running through at different locations with the switch turned on and off. 
3. For the 3rd circuit, we used a potentiometer to adjust our LED to 4 different settings and measure the voltages across different locations for each of those 4 settings.
4. We built circuit 4 and measured the voltage across the transistors and resistors. 
5. We added a fan into the circuit and used a potentiometer to measure the voltage at 4 different settings across the different transistors and resistors.
6. We created a code using a counter in order to have the fan perform all of the tasks. We then uploaded the code onto the board and keep the cable connected to the fan.

# Test Results
Actual Resistor Values

<img width="175" alt="lab8-1" src="https://user-images.githubusercontent.com/46691734/54969813-1b945b00-4f56-11e9-82d5-4aa1cac861f2.PNG">⋅⋅

CIrcuit 1-

<img width="478" alt="lab8-2" src="https://user-images.githubusercontent.com/46691734/54969853-3f57a100-4f56-11e9-9766-e0b6b066c5a0.PNG">

Circuit 2-

<img width="481" alt="lab8-3" src="https://user-images.githubusercontent.com/46691734/54969877-5e563300-4f56-11e9-83c2-7b3c2b851806.PNG">

Circuit 3-

<img width="476" alt="lab8-4" src="https://user-images.githubusercontent.com/46691734/54969897-75952080-4f56-11e9-861b-e589c093835b.PNG">

Circuit 4-

<img width="478" alt="lab8-5" src="https://user-images.githubusercontent.com/46691734/54969921-8c3b7780-4f56-11e9-89fe-dc94b2f38822.PNG">

Circuit 5-

<img width="477" alt="lab8-6" src="https://user-images.githubusercontent.com/46691734/54969947-a8d7af80-4f56-11e9-89fd-8b000cb20146.PNG">

# Discussion
After hitting a couple of roadblocks, such as incorrect wiring and our code not being correct, we were successfully able to get the fan to complete all of the tasks. The current between the button from circuit 1 to circuit 2 decreased. 

Discussion questions: With the switch on, the current in circuit 1 was .006 mA whereas the current in circuit 2 was .003 mA. When the LED switch is on, the voltage drop across Q1 is .016V, which is way lower than 1.2V as desired. For circuit 4, the voltage drop across Q1 was .077V with the switch on which is considerably higher than in circuit 2. 