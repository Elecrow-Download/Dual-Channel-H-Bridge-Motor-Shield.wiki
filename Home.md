The Dual Channel H-Bridge Motor Shield is composed of 2 discrete MOSFET H-bridge,designed to drive two DC motor with max current 8A.It is made up of 8 N-channel MOSFET IRF3205S and 4 pcs of half bridge motor controller IR2104,to build 2 H-bridge.With this shield and the Arduino board,users can control and drive motors with a max current 8A @ 22V.The universal 7.4-11.1v lipo battery that are popular used in the remote car and model airplane can be applied as well.
The H-Bridge Motor Shield can be controlled by simply applying logic 0 or 1 to the direction pins for that motor and a PWM signal to the speed pin.In this way,speed and direction of two separate motors can be controlled independently.Note that the PWM signal on the P_1 and P_2 can be 0~99%,but 100% high signal(logic 1) not works because of the motor controller IR2104 boost circuit.

![1](https://www.elecrow.com/wiki/images/thumb/3/34/H-bridge_shield.jpg/500px-H-bridge_shield.jpg)

 ![2](https://www.elecrow.com/wiki/images/thumb/8/83/H-bridge_shield2.jpg/500px-H-bridge_shield2.jpg) 

Features:
Uses the IRF3205S MOSFET,which support max current up to 110A.
Uses Half bridge motor controller IR2104,to avoid H-bridge shortage.
2 Channels.

Specifications:

Min logic control voltage: 4.5 v.

Max logic control voltage: 5.5 v.

Min motor supply voltage: 6 v.

Max motor supply voltage: 22 v.

Max output voltage: Vinput-1 v.

Max output current(for each channel):8000mA.

Output duty range:0%-99%.

Dimension: 68.5 x 54.5 x 29.5 mm.

H-Bridge Introduction:

What is H-Bridge?

H-Bridge configuration is commonly used in electrical applications where the load needs to be driven in either direction.Sometimes it is called a "full bridge",the H-Bridge is so named because it has four switching elements at the "corners" of the H and the motor forms the cross bar.The basic bridge is shown in the figure to the right.A typical -Bridge structure is shown below:

![2](https://www.elecrow.com/wiki/images/6/65/H-bridge-1326216112_352_216.png)

The current flows through the load M-Motor in one direction when S1 and S4 switches are closed 