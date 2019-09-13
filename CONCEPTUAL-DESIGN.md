## BLACK BOX
|SL.No|INPUTS|          |SL.No|OUTPUTS|
|--|--|--|--|--|
|1|Energy (Electricity)|        |1|Energy (Heat,beep sound)|
|2|Material (Material)|__SYSTEM___|2|MATERIAL (Product)|
|3|DATA (Product code)|         |3|DATA (Display action)|

 ## USER ACTION AND SYSTEM BEHAVIOUR
 |SL.no|User Action|System Behaviour|
 |-----|-----|-----|
 |1|Inserting Token|> Accepting Token|
 | |               |> Verifying Token|

 |SL.no|User Action|System Behaviour|
 |----|-----|------|
 |2|Read the product code|Display the product code|

 |SL.no|User Action|System Behaviour|
 |----|-----|-----|
 |3|Inserting Product Code|> Read the code|
 |  |              |Verify code|

 |SL.no|User Action|System Behaviour|
 |---|----|-----|
 |4|Dispense the item|> Collect the item|
  

## LIST OF FUNCTIONS OF SYSTEM
 |SL.no|Function|
 |----|----|
 |1|Inserting token|
 |2|Accepting and verifying token|
 |3|Inserting product code|
 |4|Accepting and verifying product code|
 |5|Dispense the item|
 |6|Display end task|