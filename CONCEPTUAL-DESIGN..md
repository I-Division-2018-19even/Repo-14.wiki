# **NEED STATEMENT** 
***


A boy in an upcoming Rangoli competition wants to show his talent of creating a rangoli with a robot, he wants the bot to cost around 4000 rupees, he wants the bot to be portable,and the size of rangoli drawing machine should not exceed 40x50 cms. He wants the bot to prepare the rangoli without any spillage or wastage and also wants the bot to weigh less than 2.5kg. The machine must be able to print different designs using different colors. The machine must be able to take images from computer and draw a 20x20 cm image.he wants the machine to complete the drawing in 10-15 mins. the machine must indicate the process completion.it should also be able to store enough rangoli to draw two rangolis. He wants the machine to work for three hours. The container for storing must be big enough to store rangoli, Required for drawing two rangolis.


# **BLACK BOX**
***

![](https://user-images.githubusercontent.com/46931979/52658527-4506a380-2f21-11e9-81b0-6afb34dcc6f8.png)



# **MAIN FUNCTIONS**
***

1.Storage.

2.Portable.

3.Different colours. 

4.Different designs.

5.Ability to indicate the process completion or initialisation.

6.Efficiency(no spillage of rangoli).

#  USER INTERACTION SYSTEM BEHAVIOR.
***


## 1.Storing unit
|User Interaction|System Behavior|
|----------------|----------------|
| |Indicate if rangoli is empty|  
|Load the Rangoli|| |
| |Store the Rangoli|


## 2. Input unit
|User Interaction|System Behaviour|
|----------------|----------------|
|Input design through Inkscape|  |
|Generate G-code| |
|Send G-code to Arduino through GRBL controller software|Accept the input from the user|

## 3.Operating unit
|User Interaction|System Behaviour|
|----------------|----------------|
| |Send the received input to  Arduino|
| |Send the input tho CNC shield|
| |Send the stepper signals to Motor|
| |Move according to the input to generate the required pattern|
| |Indicate the process of completion of the user|


## 4.Drawing Unit

|User Interaction|system behavior|
|----------------|---------------|
| |Take input from CNC shield|
| |Take rangoli from the storage unit|
| |Move according to the G-code co-ordinates|


### **FUNCTOINAL  TREE**
***
![](https://user-images.githubusercontent.com/46931979/52656713-edfecf80-2f1c-11e9-80e0-904c63543fe2.png)

# **GLASS BOX**
***

![](https://user-images.githubusercontent.com/46931979/52658363-d6294a80-2f20-11e9-9065-42f68e10f5cc.png)



# **MORPHOLOGICAL CHART**
***

|Sl.no|Function|mean 1|mean 2|mean 3|mean 4|
|-----|--------|------|------|------|------|
|1.|Framework|X-Y plotter(using linear bearings)|X-Y plotter (using pulleys)|Movable X-Y plane|Movable X_Y plotter (using motors)|
|2.|Power supply|Ac supply|Dc supply|Conventional source(sunlight)|Power supply through adapter|
|3.|Pen tip design|Round tip|Broad tip|Cross tip|Oval topped tip|
|4.|Storage unit|Cylindrical|Cuboidal|Büchner funnel|Tray-shaped|
|5.|Pen movement|X-Y plane|Step wise|Uniform| |
|6.|Image input|Inkscape|Autodesk fusion 360| | |
|7.|Image processing|Arduino|CNC shield| | |
|8.|Indication|Loud buzz|Series of buzz|Single buzz|Alternate buzz|
|9.|Micro controller|Arduino|Raspberry|ARM processor|NXP|
|10.|Pen shape|Cylidrical|Conical|Broad tipped cylidrical|Short tipped cylindrical| 

# Designs
***

## Design 1

![](https://user-images.githubusercontent.com/46929181/52684233-9045a400-2f6b-11e9-9b69-b33bc519f315.jpeg)

## Design 2

![](https://user-images.githubusercontent.com/46929181/52684731-3645de00-2f6d-11e9-99ad-2ea933e62b23.jpeg)

## Design 3

![](https://user-images.githubusercontent.com/46929181/52684835-9c326580-2f6d-11e9-99fb-b6fba0440620.jpeg)

## Design 4

![](https://user-images.githubusercontent.com/46929181/52684909-d56ad580-2f6d-11e9-9df3-21fae1a0c85b.jpeg)





