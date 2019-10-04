## WEIGHTS ASSIGNED TO PRIORITIZED OBJECTIVES :-
|SL.no|OBJECTIVES|WEIGHTAGE|
|-----|-------|--------|
|1|Safety|10   |
|2|Portability|  9  |
|3|Cost|7  |
|4|Easy to use|  8   |
|5|Mode of operation|5   |
|6|Use of standard parts| 6  | 

## PUGH CHART :-
|OBJECTIVES|DESIGN IDEA 1|DESIGN IDEA 2|DESIGN IDEA 3|DESIGN IDEA 4|
|--------|-------|--------|-------|--------|
|1.Safety|  ++    |   DATUM   |  -   |      |
|2.Portability| + |   DATUM   |  +  |   |
|3.Cost|   +  |  DATUM     |  -   |     |
|4.Easy to use|  +    |  DATUM     |  +   |       |
|5.Mode of operation| -  |  DATUM     | +    |      |
|6.Use of standard parts|  ++    |    DATUM   |  +   |      |
|+Score| 56    |  -    |   28   |       |
|-Score|  5    |   -    |   17   |       |
|Total|   51 |    -  |  11     |       | 
     
# The best concept selected is: DESIGN-1

### JUSTIFICATION
|Design idea no|Objective|Score given|Justification|
|------|-------|------|------|
||Safety| +2  |    Due to small size and use of standard parts it is more safer   |
||Portability| +1  |  As compared to other design it is more light weight   |
|1|Cost|  +1 |  The materials used are cheaper than other designs   |
||Easy to use| +1   |   Due to small size and light in weight it is easy to use  |
||Mode of operation| -1   |    |
||**Use of standard parts**| +2   | standard parts are used   |  
||Safety|   |  - |
||Portability|   |  -  |
|2|Cost|   | -    |
||Easy to use|     |  -  |
||Mode of operation|    |     |
||**Use of standard parts**|   | standard parts are not used   |   
||Safety| As   |      |
||Portability|    |  It is more heavier compared to other designs    |
|3|Cost|    | the materials used are more costlier    |
||Easy to use|   | as it is heavy and large size it is not easy to use   |
||Mode of operation|    |     |
||**Use of standard parts**|  |standard parts are not used|
||Safety|    |In this design standard parts are not used so it is not safer    |
||Portability|    |  As compared to other design it is not light in weight    |
|4|Cost|    |  As compared to other design it  is costly    |
||Easy to use|    |  as it is heavy and large size it is not easy to use  |
||Mode of operation|   |    |
||**use of standard parts**|   |Standard parts are not used|
# The selected concept design type is:-
### Design 1
![Design1](https://user-images.githubusercontent.com/54584413/66188339-b65bb800-e6a4-11e9-9b65-2b3d6c1183c3.jpeg)

| LIST OF SUB-SYSTEMS|
|------|
|1.INPUT|
|*INSERTING THE PRODUCT CODE|
|2.TRANSACTION| 
|*Accept the token|
|*Verify the token|
|3.DISPLAY|
|*Display the product code|
|*Display the end of task|
|4.DISPENSE|
|*Dispense the item|
## CLUSTERING THE FUNCTIONS AND SUB-FUNCTIONS
![Screenshot (41)](https://user-images.githubusercontent.com/54584413/66216703-8e3f7980-e6e3-11e9-8e78-912a4ff1967d.png)

## COMPONENTS HIERARCHY 
![Screenshot (44)](https://user-images.githubusercontent.com/54584413/66225995-6eb24c00-e6f7-11e9-86b2-e73d68571045.png)
## SYSTEM INTERACTION 
INPUT

|Interaction|Storage|Dispense|Display|
|--------|-----|-------|----|
|Energy interaction|Yes|Yes|Yes|
|Data interaction|Yes|No|Yes|
|Material Interaction|Yes|No|No|

JUSTIFICATION

*In the vending machine the interaction between the storage and the input given is it check the availability of corn in the storage.

*Power is necessary to dispense the item and display in the LCD screen.

*Data input is given in the ardiuno the check the amount of corn left in the storage through IR sensors.

*Data input is given to display the end task and product code.

*The token inserted is collected in the collection box.  

STORAGE

|Interaction|Input|Dispense|Display|
|------|--------|-------|----|
|Energy interaction|Yes|No|Yes|
|Data interaction|Yes|No|No|
|Material interaction|No|Yes|Yes|

JUSTIFICATION

*In the vending machine the interaction between the storage and the input given is it check the availability of corn in the storage

*IR sensors sense the availability of the corn in the storage and it is displayed in the LCD screen

*The interaction between the storage and the dispense is trough the token,as the IR sensor sense the token and let it to go in if the corn is available in the storage

*Trough the token the availability of the corn is displayed in LCD screen     

DISPENSE

|Interaction|Input|Storage|Display|
|-----|-----|------|----|
|Energy interaction|Yes|No|Yes|
|Data interaction|No|No|Yes|
|Material interaction|No|Yes|No|

JUSTIFICATION

*Data input is given in the ardiuno the check the amount of corn left in the storage through IR sensors

*Power is required to to display the end task in the LCD screen

*Data is given in the arduino to display the end task and product code

*The interaction between the storage and the dispense is trough the token,as the IR sensor sense the token and let it to go in if the corn is available in the storage

DISPLAY

|Interaction|Input|Storage|Dispense|
|------|-------|-------|---|
|Energy interaction|Yes|no|Yes|
|Data interaction|Yes|no|Yes|
|Material interaction|No|Yes|No|

JUSTIFICATION

*Data input is given in the ardiuno the check the amount of corn left in the storage through IR sensors

*Power is required to to display the end task in the LCD screen and data input is given to display the end task and product code

*The interaction between the storage and the dispense is trough the token,as the IR sensor sense the token and let it to go in if the corn is available in the storage

