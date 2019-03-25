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
- Arduino Serial Monitor

# Test Procedures
In order for the program to recognize the difference in the two surfaces (tape and tile), the serial.print command, found above in the code, was used to see the output voltages of the light sensors in Arduino. 
1. Upload the code onto the board and keep the cable connected. For this step, the board and robot need to be on but the wheels do not need to be moving so a separate code with just the serial print for both the light sensors is optional.
2. Open the Serial Monitor located on the upper right-hand side of the Arduino program. In this window, both the right and left sensors should be spitting out numbers simultaneously.
3. Move the right and left sensors over both the tile and the tape and compare the minimum and maximum values for each.
4. Determine the cutoff between each surface. This value will be used in the code in order to tell the robot when to turn, stop and readjust. Note the cutoff voltage could differ between each light sensor which can easily be accommodated in the code.

# Test Results
The results of this experiment depended on whether or not the robot ran two times successfully on the provided tape track.

# Discussion
With quite a few road blocks hit, we were unable to successfully run a full time around the track without difficulties. Though our code appeared that it should run smoothly, each time there was a problem with one of the steps. Even after editing the code countless times, changing our voltage ranges, and ensuring every piece of our equipment was working properly, we were unsuccessful. We stayed for the entirety of the lab and even with the assistance of several others including our TA, our robot could not complete the task.