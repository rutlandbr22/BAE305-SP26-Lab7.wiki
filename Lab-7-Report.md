Welcome to the BAE305-SP26-Lab7 wiki!

# Laboratory 7 - There’s an App for That: App Development
* Course: BAE 305 – DC/Microelectronics
* Date Submitted: 03/23/2026

## Group Members:
* Brandon Rutland
* Tom Beresnyak

# Introduction
The goal of this lab was to design and implement a system that uses a low-power input signal to control a higher-power output device. Specifically, the project focused on using a pushbutton and Arduino microcontroller to control a relay, which then acts as an electromagnetic switch to turn an LED on and off. This demonstrates how low-power control systems can safely operate higher-power circuits.

During the lab, a pushbutton input was programmed using Arduino to detect user interaction. This input signal was then used to control a relay module, which switched the LED circuit on and off. The relay allowed the Arduino to act as an intermediary between a control signal and a load, simulating real-world switching applications.

The final system successfully demonstrated that a pushbutton input could control a relay, and in turn control the LED state. This confirmed that relay-based switching is an effective method for controlling higher-power devices using low-power microcontroller signals.

# Methods/Tests

## System Overview

The system consisted of 3 main components:

* Pushbutton (input)
* Arduino microcontroller (control logic)
* Relay module (switching device)
* LED (output/load)

## Circuit Description:

* Pushbutton connected to digital pin 2
* Relay module connected to digital pin 4
* LED connected through relay output
* 10kΩ pull-down resistor used for button stability

### Circuit Diagram:

### Operation Procedure
1. The Arduino reads the state of the pushbutton.
2. When the button is pressed (HIGH signal), the Arduino sends a signal to the relay.
3. The relay activates and closes the circuit.
4. The LED turns ON.
5. When the button is released, the relay opens and the LED turns OFF.

### Provided Code 

### Modified Code

const int buttonPin = 2;

const int relayPin = 4;

int buttonState = 0;

void setup() {

  pinMode(relayPin, OUTPUT);

  pinMode(buttonPin, INPUT);

  digitalWrite(relayPin, LOW);

}

void loop() {

  buttonState = digitalRead(buttonPin);

  if (buttonState == HIGH) {

    digitalWrite(relayPin, HIGH);

  } else {

    digitalWrite(relayPin, LOW);

  }

}

### Testing Procedure
* Pressed pushbutton multiple times to verify relay response
* Observed LED switching behavior
* Verified consistent ON/OFF operation
* Checked for delay or inconsistent switching

## Procedures

### Part 1 – Assemble and test your robot

In this section, you will connect your computer to your assembled robot and control it via serial communications using the serial Monitor from the Arduino IDE.

1. Assemble your robot by attaching the wheels to the motors used in Lab 6. Attach the wheel/motor assembly to the chassis, being careful with the alignment.

2. Verify that the robot moves forward, backward, right, and left according to the commands sent via serial communications.

3. Locate the battery pack on the bottom of the robot such that it will not touch the floor when the binder clip is installed.

4. Discussion Questions: In a previous lab, we found out the minimum speed that will move the motors. What is the minimum speed that will move the complete car?

### Part 2 – Develop the App

In this section, you will develop an app to connect your Android cell phone to your assembled robot and control it via serial communications using the app you developed.

1. If you haven’t done it yet, create an account and log in to the App Inventor 2 Web-based tool.

2. Create a new project and give it a descriptive name, using the team members’ names such that the name is different from any other app in the lab. The instructor might want to install your app on their phone.

3. In the Designer environment, insert one button to initialize the serial communications, one label to display any communication string received from the Arduino, and as many user interface objects as you need to move the car. Remember that you need to move the car forward, backward, right, and left at a minimum of 3 different speeds.

4. From the Connectivity section, add a Serial component, and from the Sensors section, add a Clock component. 

5. Switch to the Blocks environment and add the blocks shown in Figure 1 to establish the communications after pressing the serial communications button. Figure 1 shows an example of this code where Open_Serial is the name of the button used to establish communications, Serial1 is the name of the serial connectivity component, ReadFromArduino is the name of the Clock, and CommsStatus is the name of the label. You can rename your components in the Designer section to match these names if desired.

* > Figure 1:

<img width="803" height="732" alt="Screenshot 2026-03-23 194729" src="https://github.com/user-attachments/assets/a6964909-4741-4518-96ff-cdf69a19feda" />

6. Use the block “call serialObject.WriteSerial.data” and a regular “text” block to send the commands to the RedBoard every time you press a remote control button. Each of the objects used to control the car will be used to send text commands via serial communications, just as you used the Arduino IDE Serial Monitor. 

7. Build your app (Build>Android App (.apk)) and use the QR code to install it on your phone to test it. Use a USB-C to USB-A adapter and the regular Arduino cable to connect your phone to the RedBoard. Connect the battery pack and test your remote control.

### Part 3 – Wireless Remote

In this section, you will modify your app so that you can connect your Android cell phone to your robot using Bluetooth serial communications.

1. On an unused area of your breadboard wire the HC-05 module having Figure 2 as guidance. Use pins 2 and 3 for Rx and Tx, and make sure to include a 1kΩ-2kΩ voltage divider.

* > Figure 2:
<img width="747" height="480" alt="Screenshot 2026-03-23 193641" src="https://github.com/user-attachments/assets/a0479562-a256-4054-a472-d23c1d285db4" />

2. Open the Arduino IDE for your robot sketch and include the lines of code shown below. This code will receive the data and save it in the variables botDirection and botSpeed. You may use the variable names of your preference. You can copy these lines from the instructor’s GitHub account (Lab-Template repository). 

* a. Include the code lines shown in Figure 3 at the beginning of your sketch, before the setup function.

* b. Include the code lines shown in Figure 4 inside the setup function

* > Figure 3:

<img width="808" height="280" alt="Screenshot 2026-03-23 195514" src="https://github.com/user-attachments/assets/3a34ae93-9a52-49f6-8c44-7bdc1f751b60" />

* > Figure 4:

<img width="617" height="105" alt="Screenshot 2026-03-23 195614" src="https://github.com/user-attachments/assets/16868a46-8011-4a60-a231-0bd6d0a0545c" />

* c. Modify the brackets for the if (Serial.available() > 0) conditional so your direction conditionals run even if there is no serial communications (be careful about removing the right brackets). Include the code lines shown in Figure 5 below the Serial. available conditional, inside the loop function.

* > Figure 5:

<img width="408" height="341" alt="Screenshot 2026-03-23 195804" src="https://github.com/user-attachments/assets/f8099f84-b594-4914-b456-7c58ac9a8d53" />

* d.Add the functions shown in Figure 6 at the very end of the sketch.


3. Open App Inventor 2 and save a copy of your previous app, give it a descriptive name. In the Designer environment:
* a. From the section Connectivity, add the object BluetoothClient. This will allow you to send data via Bluetooth.
* b. From the section User Interface, add a ListPicker object. This is a button that will let us select the Bluetooth-paired device we need to send data to. Replace your Open_Serial button with the ListPicker.
* c. In the Blocks environment, add the blocks shown in Figure 7. ListPicker1 is the ListPicker, BluetoothClient1 is the BluetoothClient.
* d. For each of the buttons, replace the “call serialobject.WriteSerial” block with a “call BluetoothClient.SendText” block as shown in Figure 8. Make sure to include the new line command “/n”, which is used by the Arduino code to identify the end of the sent command. The global variable Speed is used to store the bot speed value. You can use your variable name or not use a variable.

4. **Test your system and show it to your instructor.**

* > Figure 6:

<img width="628" height="601" alt="Screenshot 2026-03-23 202552" src="https://github.com/user-attachments/assets/35145471-c9ca-4c14-b33c-55978282a405" />


# Results & Discussion

## Results 

Results
Observed Behavior
LED turned ON when button was pressed
LED turned OFF when button was released
Relay produced audible “click” confirming activation
System responded immediately to input

System Performance
Reliable switching with no delay
No unintended activation
Stable input signal due to pull-down resistor

Visuals to Include
Circuit schematic
Breadboard setup image
Wiring diagram
Code screenshots

## Discussion




# Conclusion

This lab successfully demonstrated how a pushbutton-controlled relay system can be used to operate an LED, representing a higher-power load. The system showed that a low-power Arduino signal can safely control external devices through the use of a relay.

The most important takeaway from this lab is understanding how relays function as electromagnetic switches in engineering systems. This concept is widely used in automotive, industrial, and embedded systems. Overall, the project reinforced the importance of integrating hardware and software to create functional control systems.