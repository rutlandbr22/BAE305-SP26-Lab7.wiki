Welcome to the BAE305-SP26-Lab7 wiki!
# Laboratory 7 - There's an App for That
* Course: BAE 305 – DC/Microelectronics
* Date Submitted: 03/23/2026

## Group Members:
* Brandon Rutland
* Tom Beresnyak

# Introduction
This lab is intended to convey the means to create a simple program or "app" for a phone. The application was for a remote control for the robot developed over the last previous labs. This was done by: attaching the wheels and a battery pack to the robot, using App Inventor 2 to block code, and finally a Bluetooth module was added to the robot along with the code being adjusted to work with it. In the end a working app was made to control the robot and a Bluetooth module was added but the code was not verified to have worked with it.

# Methods/Tests

## Equipment Used
* Computer running Arduino IDE
* A smartphone running an Android OS with the MIT AI@ Companion app installed
* SparkFun Inventor’s Kit
* SparkFun RedBoard
* Ultrasonic sensor
* Motor Driver
* Two motors
* Battery pack
* A cable/adaptor to connect the smartphone to the RedBoard.
* An HC-05 Bluetooth UART Module

## Original Code
<img width="925" height="844" alt="Screenshot 2026-03-23 211047" src="https://github.com/user-attachments/assets/1c22bfdc-9f45-419d-aabe-1d7e81216d16" />

<img width="912" height="336" alt="Screenshot 2026-03-23 211112" src="https://github.com/user-attachments/assets/21c4fe0f-ff34-4316-8f52-6b50dca0f761" />

<img width="702" height="130" alt="Screenshot 2026-03-23 211130" src="https://github.com/user-attachments/assets/501fd0d5-82f1-48e7-8024-5808ff6b1a5d" />

<img width="254" height="188" alt="Screenshot 2026-03-23 211151" src="https://github.com/user-attachments/assets/ee2962dc-703d-4e25-b909-8d2efe0a6565" />

<img width="711" height="668" alt="Screenshot 2026-03-23 211208" src="https://github.com/user-attachments/assets/d37e35bb-82c9-473b-b458-463bc6636787" />

<img width="933" height="942" alt="Screenshot 2026-03-23 211228" src="https://github.com/user-attachments/assets/098b6e45-9dfd-49c8-a2ce-9bc031d929ca" />

## Schematics

<img width="814" height="511" alt="Screenshot 2026-03-23 211421" src="https://github.com/user-attachments/assets/89628e82-8bc7-405d-94c5-5b17671afe35" />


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
