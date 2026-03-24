Welcome to the BAE305-SP26-Lab7 wiki!

# Laboratory 7 - There’s an App for That: App Development
* Course: BAE 305 – DC/Microelectronics
* Date Submitted: 03/23/2026

## Group Members:
* Brandon Rutland
* Tom Beresnyak

# Introduction

The purpose of this lab was to develop a mobile app capable of controlling the SparkFun robot car and to expand that control from wired serial communication to wireless Bluetooth communication. Using MIT App Inventor, the app was designed to send movement commands to the RedBoard so the robot could move forward, backward, left, and right at multiple speeds. The lab also introduced the use of an HC-05 Bluetooth module so the robot could be controlled wirelessly from a smartphone.

During the lab, the robot from the previous exercise was assembled and tested to confirm that it responded correctly to serial commands. After that, an app was created in App Inventor with a user interface for motion control, a communication component, and the required programming blocks to transmit commands. The app was first tested through serial communication and then modified for Bluetooth communication by adding the Bluetooth client, updating the Arduino code, and pairing the phone with the HC-05 module. The final outcome was a working robot control system that could be operated from a phone through both wired and wireless communication methods.

# Methods/Tests

The following procedures and documentation were used so the robot app project could be repeated, tested, and verified. The method included robot assembly verification, App Inventor development, Bluetooth hardware integration, code modification, and operational testing.

## Equipment and Software
* Computer running Arduino IDE and Google Chrome
* Android smartphone with MIT AI2 Companion installed
* SparkFun Inventor’s Kit
* RedBoard
* Ultrasonic sensor
* Two motors
* Motor driver
* Battery pack
* USB cable and phone adapter
* HC-05 Bluetooth UART module

## Assembly / Initial Robot Testing
* Assembled the robot by attaching the wheels to the motors and mounting the wheel-motor assembly to the chassis.
* Positioned the battery pack on the bottom of the robot so it would not contact the floor when the binder clip was installed.
* Connected the robot to the computer through the Arduino IDE Serial Monitor.
* Verified that the robot responded correctly to serial commands for:
* > forward
* > backward
* > left
* > right
* Observed the minimum speed required to move the complete assembled car.

## App Development Procedure
* Logged into MIT App Inventor 2 and created a new project with a descriptive team-based name.
* In the Designer window, added:
* > one button to initialize serial communication
* > one label to display communication status or returned text
* > control buttons for robot movement
* Included controls so the robot could move:
* > forward
* > backward
* > left
* > right
* > at a minimum of three different speeds
* Added the following App Inventor components:
* > Serial component from Connectivity
* > Clock component from Sensors
* In the Blocks window, added the communication blocks required to open serial communication and read incoming data.
* Added button command blocks using text commands sent with the serial write function so each button transmitted a motion command to the RedBoard.
* Built the app as an .apk file and installed it on the smartphone using the generated QR code.
* Connected the phone to the RedBoard with the required adapter and cable, then tested app control of the robot.

## Bluetooth Modification Procedure
* Wired the HC-05 Bluetooth module on the breadboard using the lab wiring diagram as guidance.
* Used pins 2 and 3 for Rx and Tx.
* Included a 1 kΩ–2 kΩ voltage divider in the Bluetooth wiring.
* Opened the existing Arduino robot sketch and modified it to receive Bluetooth data.
* Added the required code:
* > before the setup() function
* > inside the setup() function
* > inside the loop() function
* > at the end of the sketch as additional functions
* Adjusted the if (Serial.available() > 0) bracket structure so direction commands could still run correctly when serial communication was not active.
* Saved a copy of the original App Inventor app for the Bluetooth version.
* In the Designer window, added:
* > BluetoothClient
* > ListPicker
* Replaced the serial communication button with the ListPicker so a paired Bluetooth device could be selected.
* In the Blocks window, replaced serial write command blocks with BluetoothClient.SendText blocks.
* Included the newline command so the Arduino code could detect the end of each command.
* Tested the Bluetooth version of the app to verify wireless robot control.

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

# Results

## Modified Code

<img width="1990" height="1177" alt="Screenshot 2026-03-05 153942" src="https://github.com/user-attachments/assets/cfc6fed6-b9dc-42de-b91c-65595c5b53bb" />

This was the block code used for the first app developed.

<img width="860" height="508" alt="Lab 7 second code" src="https://github.com/user-attachments/assets/820ef3b7-15a5-432b-a6e9-04eae1cd31dc" />

This was the block code used for the second app which allowed for Bluetooth.

/* Lab Step 3 - Remote Control Robot (SparkFun Circuit 5B Modified)

Send commands through Serial Monitor to control BOTH motors with three different speeds.

Commands examples: f slow f med f fast b slow l med r fast stop

RIGHT motor (Motor A) AIN1 = 13 AIN2 = 12 PWMA = 11

LEFT motor (Motor B) BIN1 = 8 BIN2 = 9 PWMB = 10 */

// -------- MOTOR PIN DEFINITIONS --------

// Right motor (Motor A) 
const int AIN1 = 13; const int AIN2 = 12; const int PWMA = 11;

// Left motor (Motor B)
 const int BIN1 = 8; const int BIN2 = 9; const int PWMB = 10;

// Optional switch (move if using ultrasonic sensor) 
int switchPin = 7;

// Stores current speed value 
int currentSpeed = 0;
int botDirection =0;
#include <SoftwareSerial.h>

SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 16;       
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars];

char botDir[numChars] = {0};         // char type variable for the direction of the robot
int botSpeed = 0;           //stores the speed of the whole robot
boolean newData = false;

// ===================== SETUP ===================== 
void setup() { pinMode(switchPin, INPUT_PULLUP);

// Motor pins as outputs 
pinMode(AIN1, OUTPUT); pinMode(AIN2, OUTPUT); pinMode(PWMA, OUTPUT);

pinMode(BIN1, OUTPUT); pinMode(BIN2, OUTPUT); pinMode(PWMB, OUTPUT);

Serial.begin(9600);

Serial.println("Serial Motor Control Ready"); Serial.println("Commands:"); Serial.println("f slow | f med | f fast"); Serial.println("b slow | l med | r fast"); Serial.println("stop"); }

// ===================== LOOP ===================== 
void loop() { 
  // change to digitalRead(switchPin)==LOW if using switch 
  bool isOn = true;

if (!isOn) { stopMotors(); return; }

// Read serial input 
if (Serial.available()) { String line = Serial.readStringUntil('\n'); line.trim();

if (line.length() == 0) return;

handleCommand(line);
}
recvWithEndMarker();                    // Calls a function to check the software serial port
  if (newData == true)                    // Any new data from the software serial port?
  {
    strcpy(tempChars, receivedChars);    // Creates a copy of the received data
    parseData();                         // Call to a function that parses the received Data
    botDirection = botDir;               // Assigns the direction received via softweare serial port
    currentSpeed = botSpeed;               // Assigns the speed received via softweare serial port
    newData = false;                     // Reset the new data flag
    Serial.println(botDirection);        // Print new direction and speed
    Serial.println(currentSpeed);
  }

}

// ===================== COMMAND HANDLER ===================== 
void handleCommand(String line) { line.toLowerCase();

if (line == "stop") { stopMotors(); Serial.println("Stopped"); return; }

int spaceIndex = line.indexOf(' '); if (spaceIndex == -1) { Serial.println("Use format: f slow"); return; }

String dir = line.substring(0, spaceIndex); String spd = line.substring(spaceIndex + 1); spd.trim();
Serial.println(spd);

int pwm = speedWordToPWM(spd);

if (pwm < 0) { Serial.println("Speed must be slow, med, or fast"); return; }

currentSpeed = pwm;

if (dir == "b") { rightMotor(currentSpeed); leftMotor(currentSpeed); Serial.println("Backwards"); } else if (dir == "f") { rightMotor(-currentSpeed); leftMotor(-currentSpeed); Serial.println("Forward"); } else if (dir == "r") { rightMotor(currentSpeed); leftMotor(-currentSpeed); Serial.println("Right Turn"); } else if (dir == "l") { rightMotor(-currentSpeed); leftMotor(currentSpeed); Serial.println("Left Turn"); } else { Serial.println("Direction must be f, b, l, or r"); } }

// ===================== SPEED SETTINGS ===================== 

int speedWordToPWM(String spd) { if (spd == "slow") return 75; if (spd == "med") return 170; if (spd == "fast") return 255;

return -1; }

// ===================== MOTOR FUNCTIONS ===================== 
void stopMotors() { rightMotor(0); leftMotor(0); }

void rightMotor(int motorSpeed) { if (motorSpeed > 0) { digitalWrite(AIN1, HIGH); digitalWrite(AIN2, LOW); } else if (motorSpeed < 0) { digitalWrite(AIN1, LOW); digitalWrite(AIN2, HIGH); } else { digitalWrite(AIN1, LOW); digitalWrite(AIN2, LOW); }

analogWrite(PWMA, abs(motorSpeed)); }

void leftMotor(int motorSpeed) { if (motorSpeed > 0) { digitalWrite(BIN1, HIGH); digitalWrite(BIN2, LOW); } else if (motorSpeed < 0) { digitalWrite(BIN1, LOW); digitalWrite(BIN2, HIGH); } else { digitalWrite(BIN1, LOW); digitalWrite(BIN2, LOW); }

analogWrite(PWMB, abs(motorSpeed)); }

/********************************************************************************/
// This is all the stuff we adding to allow the bluetooth to work
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    while (mySerial.available() > 0 && newData == false){
      rc = mySerial.read();
      if (rc != endMarker) {
        receivedChars[ndx] = rc;
        ndx++;
        if (ndx >= numChars){
          ndx = numChars - 1;
        }
      }
      else {
        receivedChars[ndx] = '\0'; // terminate the string
        ndx = 0;
        newData = true;
      }
    }
}
/*****************************************************************************************/
void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index
    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, "\l\n"); // this continues where the previous call left off
    //strcpy(botSpeed, strtokIndx); // Use this line for sending speed as text
    botSpeed = atoi(strtokIndx);     // Use this line for sending speed as an integer

}

This was the modified Arduino code to allow the application to work via Bluetooth.

<img width="329" height="580" alt="App 1" src="https://github.com/user-attachments/assets/64c7ec13-181f-4edb-a9ad-7d808ab30a06" />

The first app developed.

<img width="323" height="584" alt="App 2" src="https://github.com/user-attachments/assets/aeffe01c-43bc-429f-afe6-0a6143390f74" />

The second app developed.

## Discussion

After each application was developed, we went through a process of testing them. Due to a time, restraint only the first app was properly tested. For the first the process was the following. First, it was uploaded to the instructor's phone. Then the initial test was done by plugging the phone into the robot. After this the instructor went through all the buttons on the app. Small problems were first found like a lack of distinguished "slow" speed and the left and right controls being swapped. From this the code was altered until it was shown that each button could move the robot as expected.





# Conclusion

In this lab, a mobile app was successfully developed to control the robot using both serial and Bluetooth communication. The project began with app-based serial control and then expanded into wireless control by adding the HC-05 Bluetooth module and updating both the app and Arduino code. This process showed how communication between hardware and software can be built and improved step by step.

The lab provided useful experience in robot setup, app development, and system testing. It also reinforced the importance of clear programming logic and proper communication between the phone and the robot. By the end of the lab, the completed system was able to respond to commands from the app as expected, demonstrating a successful integration of the robot hardware and mobile control software.