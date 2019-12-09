Sprint 2 
Subsystem Name: STORAGE
USER INPUT:

Fabrication Plan:
Aluminium C-Channel for the path of token.

IR Sensor

Interaction Aspect Details:
When the token inserted passes through the channel provided the IR Sensor senses the presence of the token and hence gives the output as token Validated.

Program:
void setup()

{

pinMode(36,INPUT);

Serial.begin(9600);

}

void loop() {

int S1=digitalRead(36);

if(S1==0)

{

Serial.println("Token");
}

else if (S1==1)

{

Serial.println("No Token");
}

}

Image


Functionality Test Report:
Functions	Planned Inputs	Test Procedure	Expected Output	Pass/Fail
IR Sensor	Token	Using digitalRead() and if else cases in program	if(S1==0) print Token else print No Token	Pass
 Pages 11
Find a Page…
Home
Black box
Concept Selection and Product Architecture
Flow Chart
Morphological Chart
Problem definition
Sprint 1
Sprint 2
Sprint 3
Vending machine Grp 13
Vitual Implementation
Clone this wiki locally
