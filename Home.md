# Lab 8- Transistors and Transistor Switches

# By: Chris Sanders and Brad Ballard

# Summary
The purpose of this lab was to learn about the use of transistors as switches and current control devices. In the lab, we had to build 5 different circuits, all of which had a transistor. We then had to measure different voltages in the circuit with respect to ground. After that, voltages through each component of the circuit was measured. Once all the circuits were made, an arduino code was written to rev a fan up, keep it at max speed, and then decelerate and stop all within a time frame.

# Materials

1x DC Power Supply


1x Breadboard


3 Different Resistors: 270 Ohms, 1K Ohms, and 2.2 Ohms


1x 1K potentiometer


1x Push Button


1x LED Bulb


1x Circuit Fan


1x TIP-31C Transistor


1x Diode


1x Redboard


Arduino Program


1x Micro-USB Cord


Various Wires



 # Assembly Procedures
The first part of to measure the actual resistances of the 3 different resistors. This was needed for the calculations later on in the lab. The first circuit we had to build was with the 270 Ohm resistor, LED bulb, and the switch in that order in series. This first circuit below was connected to the DC power supply set to 5 volts. The multimeter red probe was then connected to various points along the circuit with the black probe being left in the ground port.


![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/1.jpg)


The next circuit we had to assemble used a transistor where the switch was in the previous circuit and the switch was connected to the transistor and branched off from the previous circuit. Both branches were connected to the DC power supply set to 5 volts. The multimeter was then hooked up the same way as before and the following areas were tested.


![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/2.jpg)


The third circuit we had to assemble replaced the switch from the second circuit with a 1k potentiometer. The multimeter was hooked up like before and voltage measurements were taken from different points. The potentiometer was then adjusted slightly to get 5 different resistances and the voltages were recorded.


![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/3.jpg)


The fourth circuit was built similarly to the second circuit. The switch is brought back to the circuit. The 270 Ohm resistor was replaced with a 2.2 Ohm resistor. In place of the LED, there was a small motor driven fan and a diode connected in parallel to one another. Same measurement procedure was used as before. Both the switch and the 2.2 Ohm resistor are connected to the DC power supply set to 5 volts.


![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/4.jpg)


The fifth circuit we built just replaced the switch in the previous circuit with a 1K potentiometer. The rest of the circuit is identical to the one from the fourth section. The multimeter probes were used to take the voltage measurements again. These voltages were recorded.


![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/5.jpg)



The final part of this lab was to take the potentiometer out of the lab and replace it with our Redboard. The redboard was hooked up to the circuit in place of the potentiometer and the wire was connected to the Digital 3 pin and the ground pin on the redboard. We then had to type out a code that would cause the fan to rev up to full speed in 30 seconds. The fan would then have to hold that speed for 10 more seconds and then start to decelerate. The fan needed to decelerate for 30 seconds until it stopped completely.


#Test Equipment

1x Fluke Multimeter

1x Stopwatch

![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/6.jpg)


![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/7.jpg)


# Test Procedures

The test procedures for the first five parts were all the same. Once the exact values each of the three resistors used in this lab, the multimeter was used to measure voltages throughout each circuit. The black probe on the multimeter was kept on the ground port of the breadboard and the red probe was moved to each of the different “T” points on the circuit as shown above. The voltage drops were then recorded on the tables provided on the lab sheet. For the third and fifth part, the potentiometer was slightly adjusted several times in order to get five midpoint measurements and the values were recorded. For all the parts, voltages were also measured across each component of the circuit and recorded.

Once the Arduino board was connected to the circuit, we had to test the circuit to make sure we had the board connected properly. We then had to type the code out for the arduino, download it to the board and test it to make sure it worked properly. We had to adjust our code several times in order to get it to accomplish the task from the last part.  The final code we used is below.


![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/8.png)


This code is able to have the fan be off for 10 seconds, ramp up the speed for 30 seconds, run at full speed for 10 seconds, ramp speed down for 30 seconds, and repeat.


# Test Results

First off, we have the resistor values:

![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/9.png)


For circuit 1, we have:

![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/10.png)

For circuit 2, we have:

![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/11.png)


Discussion Question: The current through the button (switch) on circuit 2 when compared to circuit 1 is about 4 milliamps when compared with 11 milliamps in circuit 1.  Here we see the transistor in action, allowing us to control the larger amperage from circuit 1 with the smaller amperage.


Discussion Question: One of the questions we were asked about circuit 2 was “what is the voltage drop across the transistor when the LED is on?”  This voltage is the same as Vce, or the same voltage as at test point 3.  This was .025 volts.  The datasheet for the transistor mentions a max voltage drop of 1.2V.  Since our voltage is less than a quarter of this value, this is ideal.









For circuit 3, we have:

![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/12.png)


For circuit 3, we have also plotted the gains, currents, and Vce for the input voltages, seen below.


![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/13.png)


For circuit 4, we have the following:






![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/14.png)


Discussion Question:  The voltage drop across the transistor when the motor is on is .098V.  In the circuit that switched the LED, the transistor voltage drop was .025V.  This means the transistor starts using more power when the circuit is using more as a whole also.


Discussion Question:  There are 62.5 milliamps running through the motor.  The LED used 11 milliamps.  If the switch was just barely able to meet the needs for current that the LED needed, then it could not support the much larger current the motor needs, and thus the transistor is required.





For circuit 5, we have:

![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/15.png)


For circuit 5, we also have a similar graph as before for the Ib, Ic, Gain, and Vce for the various input voltage values.

![](https://github.com/csandersc142/BAE305-Sp19-Lab8/blob/master/16.png)



# Discussion

Saturation voltages for both circuits varied quite a bit.  Overall, it seems like saturation voltages were generally almost an entire volt higher for the LED circuit with the potentiometer versus the motor with potentiometer.  Gains also varied quite a bit.  Gain for the motor circuit varied between around 16 and 140 and gain for the LED circuit varied between 2.5 and about 120.  This makes me believe that the transistor used here kind of does a better job achieving  what it is capable of when compared with the LED circuit, where some of the saturation voltages were even getting a bit too high.  Interestingly, very small gains were accomplished when the switch was installed rather than the potentiometer in either situation.  Vce was also always within the appropriate range with the switch.


One of the largest problems we had was connecting the Arduino to the circuit itself and actually being able to analog write through a digital pin.  Thankfully, by the end of class we realized that only some digital pins on the Arduino board are actually able to analog write.  Next to these pins is the “~” symbol.  Now that we know this, we can make better decisions based on better knowledge.

Also, since some of our lab team had advising, we did not at first know how to start coding for the increases and decreases in fan speed.  Upon reviewing the lab manual, we realized that we should be using a “for” loop.  This allows one to keep running a loop as long as one condition is true.  This was particularly helpful for this lab since we had to have a counting loop going on until the number reached a certain appropriate timed value.
