Welcome to the PC-Based-IC-Tester wiki!

> **# PC Based Integrated Circuit (IC) Tester**
> ## Bachelor's Degree Final Project


> by

> Addisu Hailegiorgis Desta

> Ermias Yosef Habte

> Project Advisor

> Mesfin Mulugeta

> Addis Ababa university

> Faculty of Technology

> Electrical and Computer Engineering Department

> June, 1999 

# Introduction 

Testing is an essential part of the overall realization of an Integrated Circuit (IC). This is particularly so if the device is one that will be sold, either as discrete component or as part of a larger system. For a manufacturer to ensure product quality, he/she must have the confidence that it will work correctly and reliably. There is of course a cost associated with quality assurance, both in the time and effort involved in the testing procedure. 

Many of the IC failure mechanism is dependent on variables such as temperature, moisture and electrostatic discharge, and so a circuit that may have been functioning correctly when first manufactured will fail at some later time. So the aim of this project is to construct a simple PC based digital IC tester. 

# CHAPETR 1 

## General PC based Testing 

In the production area the need for an efficient, reliable, quality and cost effective testing is unquestionable. But how is such an efficient, reliable, quality and cost effective testing of products is achieved? 
Human intervention in the testing procedure is one of the main sources of error. So by decreasing human intervention in the process, i.e. by handling most of the things through either software or a dedicated hardware, it is possible to reduce errors introduced in the process. Again avoiding human intervention is not sufficient, the testing process should a/so guarantee reliability, efficiency, speed and reduced cost. To ensure the above mentioned things the testing procedure has to be software controlled. 

To see how cost efficient is to make the testing process software controlled rather than making it a dedicated hardware, let's take an example of testing the IC 7400,which has four NAND gates (14 pins). The fully hardware version does not work for another IC ,say 7400, which has again four NAND gates(14 pins) but with different pin configuration. But the software controlled one can is easy to be modified as one can select whatever pin he/she wants as an input or as an output. So by making the testing procedure software controlled which is, of course ,easy for modification just by writing a few lines of code rather than making a fully new dedicated for simple modification reduces cost to a great extent. 
Another advantage of making the testing process software controlled is reliability of the test. As human intervention is reduced when the software handles most of the things, the probability that error will occur is low. 
As in the case of IC 7400, which has 4 NAND gates or 8 input pins and 4 output pins, if the testing is done by hand, then it is cleat to see that how much time will be spent by plugging and unplugging the output device. But if we use software controlled testing design, each output sending and input receiving cycle may take only micro to a few milliseconds of time. Software controlled testing procedure is much faster. 

Another big advantage of making the testing procedure software controlled is greater flexibility. Once the hardware for the general case is designed, if one wants to test a new kind of IC, all he has to do is write a piece of code for the new IC by either using or not using the already existing structures or classes (in object oriented terms). If we have simple gate classes for NAND, OR gates, and if we are given the an IC which has a two NAND and A NOR gate in combination, then we can write a new class for the new IC by using two NAND and one OR gate as a private member. 


# Chapter 2
## Faults in Digital Circuits 
### 2.1 Failures and Faults 
A failure is said to have occurred in a circuit or system if it deviates from its specified behavior. A fault, on the other hand, is a physical defect that mayor may not cause a failure. A fault is characterized by its nature, value, extent and duration. The nature of a fault can be classified as logical or non logical. A logical fault causes the logic value at a point in a circuit to become apposite to the specified value. Non logical faults include the rest of the faults, such as the malfunction of the clock signal, power failure, and so forth. The value of the logical fault at a point in the circuit indicates whether the fault creates fixed or varying erroneous logical values. The extent of a fault specifies whether the fault is localized or distributed. A local fault affects only a single variable, whereas a distributed fault affects more than one. A logical fault, for example, is a local fault, whereas the malfunction of the clock is a distributed fault. The duration of a fault refers to whether the fault is permanent or temporary. 

### 2.2 Modeling of faults 

Faults in a circuit may occur due to defective components, breaks in signal lines, lines shortened to ground or power supply, short-circuiting of signal lines , excessive delays, and so forth. Besides errors or ambiguities in design specifications, design rule violations, among other things, also result in faults. Poor designs may also result in hazards races, or metastable flip-flop behavior in a circuit; such faults manifest themselves as "Intermittent" throughout the life of the circuit. 

In general, the effect of a fault is represented by means of a model, which represents the change the fault procedures in circuit signals. The fault models in use today are: 
1.	Stuck-at fault 
2.	Bridging fault 
3.	Stuck-open fault 

#### 2.2.1. Stuck-at faults 

The most common model used for logical faults is the single stock-at faults. It assumes that a fault in a logic gate results in one of its inputs or the output being fixed at either a logic 0 (stuck-at 0) or a logic 1 (stuck-at 1). Stuck-at-O and stuck - at -1 faults are often abbreviated to s-a-O and s-1-1 ,respectively. 
:5-a-1) ~NAND ~ 
Fig 2.1 A NAND gate with stuck at 1 
Let us consider a NAND gate with input A s-a-1 (fig 2.1). The NAND gate perceives the input A as a 1 irrespective of the logic value placed on the input. The output of the NAND gate in fig 2.1 is 0 for the input pattern shown, when the s-a-1 fault is present. The fault-free gate has an output of 1. Therefore, the pattern shown in fig 2.1 can be used as a test for the A impute s-a-1, because there is a difference between the output of the fault-free and the faulty gate. 

### 2.2.2 	Bridging faults 

Unintended shorts between the lines from a class of permanent faults, known as bridging faults, which cannot be modeled as stuck-at faults. It has been observed that physical defect in MOS(Metal oxide semiconductor) circuits are manifested as bridging faults more than as any other type of fault. 

# Chapter 3 

## Programmable Parallel Ports and Handshake input/output 

Port devices are used to input parallel data to the microprocessor and to output parallel data from the microprocessor. Most of the available port devices, such as the 8255A, contain two or three ports which can be programmed to operate in one of several different modes. The different modes allow you to use the devices for many common types of parallel data transfer. First we will discuss some of these common methods of transferring parallel data, and they we will show how the 8255A is initialized and used in a variety of I/O operations (In our case printer port). 
Methods of Parallel data Transfer 
a) 
Simple Input and output 
When we need to get digital data from a simple switch into a microprocessor, all we have to do is connect the switch to an input port line and read the port. 
Likewise, when we need to output data to a simple display device such as a LED, all we have to do is connect the input of the LED buffer on an output port pin and output the logic level required to turn on the light. 
The timing waveform in (fig-1) represents this situations. The crossed lines on the wane form represent the time at which a new data byte becomes valid on the output lines of the port. 
_x------ 
Data 
Fig 3.1. A timing diagram for simple I/O operation 

