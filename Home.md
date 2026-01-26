# Laboratory Report for Lab 1 of BAE305 Spring 2026
# Lab 1 – Knowing your Instruments
By: Ada Lasley and Allison Lundy

Submitted 1/26/2026
# Introduction
The primary purpose of this lab was to learn or, more likely, revisit how to use the measurement instrumentation that will be important in the upcoming labs of this semester. The work performed in lab consisted of using these devices on multiple passive circuit elements. This allowed for the proper procedure of each device to be learned or reviewed and for a discussion of appropriate tolerances to be considered. A familiarity with each device was established as an outcome of this lab. While completed outside of lab time and independently, this lab also include the creation of the GitHub account that will be necessary for lab reports in this class. This section of the lab is not commented on in this report. 

# Materials 
The materials used for this lab consisted of a digital multimeter (DMM), oscilloscope (o-scope), function generator (FG), direct current power supply (DCPS), 4 resistors, 1 electrolytic capacitor, and 3 ceramic capacitors. 

# Methods/Tests 
To begin, we measured and verified the quality of all resistors and capacitors. First, we used the resistor color code chart provided in class via the lab manual to determine the theoretical value of each resistor. Then, using the last color band on each resistor and its ideal value, we calculated the acceptable range of resistance for each. Lastly, we used the DMM to measure each resistor by attaching the clamps to the resistor legs. This method can also be seen below as used on the 4.7M ohm resistor. 

<p align="center">
  <img width="280" height="315" alt="image" src="https://github.com/user-attachments/assets/bcf9e45a-ccba-4868-9342-5f2f62f73c29"/> 
  <br>
  <em>
Figure 1. DMM to 4.7M ohm resistor connection.</em>
</p>


The same process was followed for each capacitor. The expected capacitance is printed on each capacitor. The DMM was used to measure the actual capacitance and the determine if the element is in acceptable condition or not based on an exact comparison to its expected value. The pictures below show this measurement process on one ceramic and on the electrolytic capacitor. It was noted that the direction of connection to the DMM did not matter for the electrolytic capacitor. 

<p align="center">
  <img width="280" height="315" alt="image" src="https://github.com/user-attachments/assets/5904d9a5-b42d-4543-812a-116ae2e80669" 
  <br>
  <em> 
  <br>Figure 2. The connection of DMM to ceramic capacitor.</em>
</p>

<p align="center">
  <img width="280" height="315" alt="image" src= "https://github.com/user-attachments/assets/98efb96e-142b-436c-8da2-7cbf14ec2e8f" 
  <br>
  <em>
  <br> Figure 3. The connection of DMM to electrolytic capacitor. </em>
</p>


Next, we measured the output of the FG and DCPS. The DMM was connected to the DCPS's main channel at 1.5V, 7.0V, and 12V. Then, the 12V port was measured. Lastly, the port was changed to the 3V/5V and we measured both signals. An image of the measurement made for the 12V port is shown below. 

<p align="center">
  <img width="380" height="315" alt="image" src= "https://github.com/user-attachments/assets/b7b4a648-179c-45b4-bd37-715c8853b7eb" 
  <br>
  <em>
  <br> Figure 4. DMM connection to DCPS </em>
</p>

For the FG, we were able to apply four different methods to measure its output. To set it up, a 10 kohm resistor was connected to the FG while it was set on a 2kHz sine wave with maximum amplitude. The first three methods of measurement used the o-scope. First, "counting squares" was a method in where we arranged the sine graph to have an apex in a convenient spot on the graph, and counted the squares down to the trough of the curve. 

Next, we used the cursors on the o-scope. There are vertical cursors used to measure the horizontal distance (time). The horizontal cursors measure the vertical distance (amplitude). The dial on the top left of the right side of the o-scope allowed us to position each cursor at the the peaks surrounding one period of the graph. 

<p align="center">
  <img width="380" height="355" alt="image" src= "https://github.com/user-attachments/assets/07407350-ecbc-4860-b182-94f9087c1855" 
  <br>
  <em>
  <br> Figure 5. Measurement of amplitude on o-scope. </em>
</p>

<p align="center">
  <img width="380" height="365" alt="image" src= "https://github.com/user-attachments/assets/373090ee-c631-4932-9972-5ffade7bf33c" 
  <br>
  <em>
  <br> Figure 6. Measurement of time on o-scope. </em>
</p>

Third, we were able to use the measurement features on the o-scope itself. On the picture below, the measured amplitude and frequency can be seen for channel 1. 

<p align="center">
  <img width="380" height="315" alt="image" src= "https://github.com/user-attachments/assets/afe7b019-65c0-41dd-8328-3d403f6a4d64" 
  <br>
  <em>
  <br> Figure 7. The front of the o-scope showing where the measurements are listed on the instrument. </em>
</p>

Lastly, the DMM was connected directly to the resistor on the FG via the clamps of the DMM, and the displayed amplitude and frequency were measured and recorded. 

<p align="center">
  <img width="380" height="315" alt="image" src= "https://github.com/user-attachments/assets/9811ddde-3a73-4d66-9613-a6ca6ecfae06" 
  <br>
  <em>
  <br> Figure 8. The connection of DMM to o-scope. </em>
</p>


# Results

 Cable resistance of DMM: 0.1 ohm

**Table 1: Resistance Values**
| Color code and measured resistance | Expected resistance | Minimum Values Given Tolerance | Maximum Values Given Tolerance | Measured Resistance | Within tolerance? | Resistance without wire | Within tolerance? |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | ---: |
|Brown black orange gold | 10000 ohm +/- 5% | 9500 ohm | 10500 ohm | 10330 ohm | Yes | 10329.9 ohm | Yes |
|Blue grey red silver | 6800 ohm +/- 10% | 6120 ohm | 7480 ohm | 7310 ohm | Yes | 7309.9 ohm | Yes |
|Yellow purple green gold | 4.7*10^6 ohm +/- 5% | 4.465*10^6 ohm | 4.935*10^6 ohm | 4.892*10^6 ohm | Yes | 4.892*10^6 ohm | Yes |
|Red red gold gold | 2.2 ohm +/- 5% | 2.09 ohm | 2.31 ohm | 2.3 ohm | Yes | 2.2 ohm | Yes |

**Table 2: Capacitance Values**
| Capacitor type | Expected capacitance | Measured capacitance | Does the instrument agree? |
| :--- | :---: | :---: | ---: |
| Electrolytic | 100 uF | 102 uF | Yes |
| Ceramic | 10*10^3 pF | 10*10^3 pF | Yes |
| Ceramic | 10*10^5 pF | 10.2*10^5 pF | Yes |
| Ceramic | 22 pF | 320 pF | No |

**Table 3: DC Power Supply Values**
| Reading of DC power supply (V) | Reading with DMM on main (V) | % Error |
| :--- | :---: | ---: |
|1.5 | 1.472 | 1.87 |
| 7 | 6.97 | .429 |
| 12 | 11.99 | .0833 |
| 3.3 | 3.391 | 2.758 |
| 5 | 5.162 | 3.24 |
| 12 | 11.98 | .167 |

**Table 4: Function Generator Measurements**
|    | Counting squares method | Moveable cursors method | Measurement features method | Fluke DMM method |
| :--- | :---: | :---: | :---: | ---: |
| Amplitude (V) | 21 | 20 | 19.8 | 7.14 |
| Frequency (kHz) | 1.818 | 1.82815 | 1.804 | 1.8031 | 

In preparation for the submission of this lab, each group member made a practice repository using the GitHub "Hello World" tutorial. The finished practice repositories are linked below:
<br>
https://github.com/acla-uky/hello-world
<br>
https://github.com/allison-lundy/hello-world


# Discussion

Measuring the resistance each of the four resistors using the Fluke DMM, we found that each resistor did lay within tolerance, as seen in Table 1, both with and without taking into consideration the .1 ohm resistance of the digital multimeter. When measuring the capacitors, however, we observed that the DMM reading of the 22 pF capacitor did not align with the expected capacitance, instead reading as 320 pF as shown in Table 2. When we measured the capacitance of the empty leads, that read as 320 pF—so taking an accurate measurement of the tiny capacitor would be impossible with this tool, given that capacitors in parallel add and the large capacitance of the empty leads would entirely swallow the smaller value of the measured component. Interestingly, when we measured the capacitance of the electrolytic capacitor using the DMM, it read the same from both ends, showing that lead position does not affect the measured value of the capacitor.

When we measured the voltage output of the DC power supply with the DMM, the measurements generally agreed with each other but did not read as the same exact voltages, with a maximum of 3.24% error being observed as shown in Table 3. One possible reason for this discrepancy is the fact that the wires, being imperfect real wires, will have some inherent resistance of their own, leading to a slightly lower voltage being read on the DMM. However, the second and third smallest voltages that we measured, 3.3 V and 5 V on the power supply, had a DMM reading higher than the stated value on the power supply, meaning that some other source of error is at play here. One potential explanation could be that the power supply itself is outputting a higher voltage on its 3.3 V and 5 V outputs only, which share a trait of being voltages that were selected using the pre-set output switch on the back of the device and output through Aux 1 instead of instead of being set with the voltage knob or read with Aux 2. 

When using the four different methods for reading the amplitude and frequency of the 2 kHz sine wave on the function generator, the reading for the frequency generally stayed constant throughout all of them as seen in Table 4. However, for the amplitude, the DMM read a voltage of 7.14 V where every other method measured roughly 20 V. This is due to the fact that the digital multimeter we were using was specifically a Root Mean Square multimeter, which is not designed to measure the maximum amplitude since the majority of use cases for a multimeter are more interested in the power delivered, which is determined through the root mean squared. The root mean squared of a sinusoidal wave is (sqrt(2))^-1, which is .707 of the function’s maximum amplitude, and because it is squared, all positive. Keeping this in mind, the amplitude reading of 7.14 makes a lot more sense, as (20)*(.707)/2 = 7.07, which is much closer to the DMM’s read value.

# Conclusion
There were several things we gathered from this lab that we felt were important. The first of these is what we consider as acceptable quality for any element we use. When determining the expected versus actual value of the resistors and capacitors, tolerance defined a line for an element was "good" or not. This was a great reminder that we need to be aware of component tolerances and choosing parts for our future circuits because it might make a difference in what the outcome is. We also realized that the connection of wires played a role in what values we were measuring. They have a resistance of their own that may shift the measured value of a resistor away from its actual capability. Lastly, we learned that the DMM we use measures voltage on a root mean square, so if we choose to use this measurement method in the future, we need to account the difference in expectation based on the other methods. All in all, this lab completed the initial purpose of allowing us to refamiliarize ourselves with common instrumentation, and it will certainly be applied to the future labs of this class.



