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

The current flows through the load M-Motor in one direction when S1 and S4 switches are closed and current flows in the other direction when S2  and S3 switches are closed.Controller these switches on/off would be surly control the current directly,thus to control the motor rotation.As you see,4 switches would be needed for a H-Bridge,that is way you can see 8 Mosfet on the elecrow dual channel H-Bridge motor shield.

Why H-Bridge Shield But Not Driver IC Solution Such As L298?

Actually,there are many Integrated motor driver IC such L298 that maybe easy to use and cheaper,but if your application need larger drive current ,for example,5A current to drive quadrotor,using discrete device to build H-Bridge would be a better solution,they support larger current with lower heat dissipation and higher switching speed.The popular used motor driver IC L298P or L298N can only support a max current of 2 A,with terrible heat dissipation that may burn you,but this Elecrow Dual Channel H-Bridge Motor Shield would support a minimum of current 8A,with a little heat dissipation,the peak current can be even to 15 A. Actually, if i have a more powerful power resource to test this shield,i believe it would supply a larger driver current.

Interface Function:

![4](https://www.elecrow.com/wiki/images/thumb/a/a3/Motor_shield-hard3.jpg/800px-Motor_shield-hard3.jpg)

Motor Supply Voltage:External power supply for the Motor Shield,could be 6-22 V depending on the motor you used.

Power Indicator:LED indicator for the external power supply.

H-Bridge Driver:8 High-power MOSFET to build H-Bridge.

Motor_1&2 Connector:Connect your motors here,the H-Bridge motor shield can drive 2 motors simultaneously,of course it can also drive a 4-wire stepper.

Motor Control Pins: Arduino pins used to control the motor direction&speed as belows:

Motor_1:
Pin name:
         
          1A;Arduino pin:D4;Description: D4=0,D5=1 -> clockwise;
          
          1B;Arduino pin:D5;Description:D4=1,D5=0 -> anticlockwise;  
         
          P_1;Arduino pin:D9;Description:Motor_1 speed control, duty can be 0%~99%

Motor_2:
Pin name:

          2A;Arduino pin:D7;Description:D7=0,D8=1 -> clockwise;

          2B;Arduino pin:D8;Description:D7=1,D8=0 -> anticlockwise;

          P_2;Arduino pin:D10;Description:Motor_2 speed control, duty can be 0%~99%;

Motor_1 and Motor_2:
Pin name:EN;Arduino pin:D6;Description:Motor Shield Output Enable, Should be set to "1" while working.

Usage:

The Dual-Channel H-Bridge Motor Shield is easy to use,plug on the motor shield onto Croduino,connect your motors to motor shield via the motor_1 and motor_2 connect,and then connect the Crowduino to PC via USB.

![5](https://www.elecrow.com/wiki/images/thumb/d/d8/Hbridge_connection1.jpg/400px-Hbridge_connection1.jpg)

And then,connect the power supply for motors,via the power supply screws.

![6](https://www.elecrow.com/wiki/images/thumb/d/df/Hbridge_connection3.jpg/400px-Hbridge_connection3.jpg)

Important,be careful about the polarity of the power supply as the wrong connection may destroy the motor controller especially when using high voltage power supply.

![7](https://www.elecrow.com/wiki/images/thumb/c/ca/Hbridge_connection2.jpg/400px-Hbridge_connection2.jpg)
 
The Arduino control the 2 motors as belows:

void setup() {                
 // Motor_1 controll pin initiate;
 pinMode(4, OUTPUT);     
 pinMode(5, OUTPUT);    
 pinMode(9, OUTPUT); // Speed control
 // Motor_2 controll pin initiate;
 pinMode(7, OUTPUT);     
 pinMode(8, OUTPUT);    
 pinMode(10, OUTPUT);  // Speed control
 
 //Enable the Motor Shield output;  
pinMode(6, OUTPUT); 
 digitalWrite(6, HIGH);  
}
void loop() {
    
   analogWrite(9,230);    // set the motor_1 speed ;
   digitalWrite(4, HIGH);   
   digitalWrite(5, LOW);  // Set the rotation of motor_1
   
   analogWrite(10,50);    // set the motor_2 speed ;
   digitalWrite(7, HIGH);  
   digitalWrite(8, LOW);  // Set the rotation of motor_1
 
  delay(5000);               // wait for a 5 seconds
  // And we change the motor speed and  rotation direction
    analogWrite(9,100);    // set the motor_1 speed to 100 ;
   digitalWrite(4, LOW);   
   digitalWrite(5, HIGH);  // Set the rotation of motor_1
   
   analogWrite(10,150);    // set the motor_2 speed to 150
   digitalWrite(7, LOW);  
   digitalWrite(8, HIGH);  // Set the rotation of motor_1
   delay(5000)               // wait for a 5 seconds
}


 