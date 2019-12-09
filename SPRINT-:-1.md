# Sprint 1
## Sub System - DISPLAY
User Input :TOKEN

Fabrication Plan -
Foam sheet cutting

Interaction aspect Details-
Data Interaction - data interaction between IR sensor and display.

Energy Interaction - Power is supplied to IR sensor and display.

Program-
#include <LiquidCrystal.h>


LiquidCrystal lcd(13, 12, 7, 6, 5, 4);
void setup() {
 lcd.begin(16, 2);  

  
}

void loop() {
  
  lcd.print("INSERT TOKEN");

  delay(500);

  lcd.clear();

  delay(5000);

   lcd.print("DISPENSING");

  delay(500);

  lcd.clear();

  delay(500);

   lcd.print("ITEM DELIVERED ");

  delay(500);

  lcd.clear();

  delay(2000);

   lcd.print("THANK YOU HAVE A NICE DAY");

  delay(500);

  lcd.clear();

  delay(20000);
  
}

Sub system Photo -
![WhatsApp Image 2019-12-09 at 11 51 14 AM (1)](https://user-images.githubusercontent.com/54584413/70413655-e6954d80-1a7d-11ea-84ed-1cdd71ca5ff4.jpeg)


Functionality Test Plan
Functions	Planned Inputs	Test Procedure	Expected Output	Pass/Fail
 Pages 10
Find a Page…
Home
Abstract
Concept Selection and Product Architecture
Conceptual Design
Gathering Pertinent Information
Problem Definition
Sprint 1
Sprint 2
Sprint 3
Virtual Implementation
Clone this wiki locally
