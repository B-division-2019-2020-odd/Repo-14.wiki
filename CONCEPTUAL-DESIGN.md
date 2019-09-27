## BLACK BOX REPRESENTATION :-
![Black box](https://user-images.githubusercontent.com/54529703/65218547-5544b980-dad4-11e9-9120-b1d6cc216da8.png)

|SL.No|INPUTS|          |SL.No|OUTPUTS|
|--|--|--|--|--|
|1|ENERGY (Electricity)|        |1|ENERGY (Heat,beep sound)|
|2|MATERIAL (Token)|__SYSTEM__|2|MATERIAL (Product)|
|3|DATA (Product code)|         |3|DATA (Display action)|

 ## USER ACTION AND SYSTEM BEHAVIOUR :-
 |SL.no|User Action|System Behaviour|
 |-----|-----|-----|
 |1|Inserting Token|>Accepting Token|
 | |               |>Verifying Token|

 |SL.no|User Action|System Behaviour|
 |----|-----|------|
 |2|Read the product code|Display the product code|

 |SL.no|User Action|System Behaviour|
 |----|-----|-----|
 |3|Inserting Product Code|>Read the code|
 |  |              |>Verify code|

 |SL.no|User Action|System Behaviour|
 |---|----|-----|
 |4|Dispense the item|Collect the item|
  

## LIST OF FUNCTIONS OF SYSTEM :-
 |SL.no|Function|
 |----|----|
 |1|Inserting token|
 |2|Accepting and verifying token|
 |3|Inserting product code|
 |4|Accepting and verifying product code|
 |5|Dispense the item|
 |6|Display end task|
## FUNCTION TREE:-
![FLOW CHART](https://user-images.githubusercontent.com/54584413/65217512-da7a9f00-dad1-11e9-80b0-ba3f1517ec51.png)
## GLASS BOX REPRESENTATION:-
![glass box](https://user-images.githubusercontent.com/54529703/65747519-45a22200-e11f-11e9-9ed5-f33f3c616dcd.jpeg)
## MORPHOLOGICAL CHART :-
 |Function|Mean 1|Mean 2|Mean 3|Mean 4|
 |-------|------|-----|----|----|
 |1.Inserting the Token      |Swipe      |  Insert and remove   | Scan    |Insert|
 |2. Verifying Token    |  Sensors   |   Cam sensor  |   IR sensor   |Proximity Sensor|
 |3.Inserting product code|Pin|Password|QR code|Image|
 |4.Measurement|Weighing sensor|weighing machine|measured compartments||
 |5.  End Task  | Display   |Beep sound     |  Buzzer  |Voice stating"Process completed"|
 |6.Dispensing    |  Conveyor Belt |  Spring  | Gear drives   |Automatic/Manual| 