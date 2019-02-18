# WEIGHTS ASSIGNED TO PRIORITISED OBJECTIVES


|Objectives|Weightage|
|----------|---------|
|Different designs|7|
|Attractive|4|
|Portable|6|
|Automatic|5|

# PUGH CHART

|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|Different designs|7|Datum|+|+|+|
|Attractive|4|Datum|++|+|-|
|Portable|6|Datum|+|-|0|
|Automatic|5|Datum|0|0|0|
|+ Score| | |21|11|7|
|- Score| | |0|-6|-4|
|Total| | |21|5|3|

The Best Concept selected is Design 2.



# JUSTIFICATION OF PUGH CHART

|Design Idea No.|Objective|Score given|Justification|
|---------------|---------|-----------|-------------|
|1|Different designs|-|Datum|
||Attractive|-|Datum|
||Portable|-|Datum|
||Automatic|-|Datum|
|2|Different designs|7|As the machine must be able to process all the patterns given by the user it is able to produce different design. |
||Attractive|14|The machine is supported by the frame and sliding mechanisms it will look attractive compared to the design.|
||Portable|6|The machine is more portable than Design 1 because it does not have any pulleys.|
||Automatic|0|As all the machines are controlled by machine they are fully automatic.|
|3|Different designs|7|As the machine must be able to produce all patterns given by the user it is able to produce  different design.|
||Attractive|4|This machine looks attractive than design because it has sliding mechanism but it does not have any frame so the Design 2 looks more attractive than this design.|
||Portable|-6|This machine is less portable compared to other designs as the rods on which the motor slides are delicate and difficult to carry.| 
||Automatic|0|As all the machines are controlled by machine they are fully automatic.|
|4|Different designs|7|As the machine must be able to produce all the patterns given by the user it is able to produce different design.|
||Attractive|-4|This machine has a lot of pulley mechanisms so it will not look attractive than the other machine.|
||Portable|0|As it has pulley mechanism it is less portable but design 1 also has the pulley mechanisms so it's score is equal to that of design 1.|
||Automatic|0|As all the machines are controlled by machine they are fully automatic but in this machine it has pulley mechanisms so there are chances of belt slippage as that of design.|
 

# SELECTED  DESIGN

![](https://user-images.githubusercontent.com/46931979/52916840-51687300-330a-11e9-924f-51292c963548.png)


# GLASS  BOX WITH IDENTIFIED  SUBSYSTEMS

![](https://user-images.githubusercontent.com/46932559/52942930-fc703f80-3391-11e9-8329-e1b071317e66.png)


# IDENTIFIED SUB SYSTEMS LIST:

|Sl.No|Sub System name|
|-----|--------------|
|1| Storage unit  |
|2| Input unit |
|3| Data processing unit|
|4| Drawing unit |


# SYSTEM INTERACTION DETAILS TABLE

## Sub System 1


| |Sub System 2|Sub System 3|Sub system 4|
|-|------------|------------|------------|
|Energy Interaction| 0 | 0 | 0 |
|Data Interaction| 1 | 0| 1 |
|Material Interaction| 0 | 0 | 1 |
|Spatial Interaction| 0 | 1 | 1 |

## Explanation:
The Storage unit stores the materials the user has given and indicates the user if it is empty.It also helps in the supplying of right amount of material to the drawing unit as per the instruction of data processing unit.As it is the main unit it has the spatial interaction with processing unit and the drawing unit.

## Sub System 2

| |Sub System 1|Sub System 3|Sub System 4|
|-|------------|------------|------------|
|Energy Interaction| 0 | 0 | 0 |
|Data Interaction| 1| 1 | 1 |
|Material Interaction| 0 | 0 | 0 |
|Spatial Interaction| 0 | 0 | 0 |

## Explanation:
The Input unit reads the data from the user and sends the recieved data to processing unit and it also sends the data to the drawing unit.

## Sub System 3
| |Sub System 1|Sub System 2|Sub System 4|
|-|------------|------------|------------|
|Energy Interaction| 0 | 0 | 0 |
|Data Interaction| 0 | 1 | 1 |
|Material Interaction| 1 | 0 | 0 |
|Spatial Interaction| 0 | 0 | 0 |

## Explanation:

Data processing unit has the material interaction with storage unit as the processed data will instruct the drawing unit how to move to produce the input patterns.

## Sub System 4
| |Sub System 1|Sub System 2|Sub System 3|
|-|------------|------------|------------|
|Energy Interaction| 0 | 0 | 0 |
|Data Interaction| 1 | 1 | 1 |
|Material Interaction| 1 | 0 | 0 |
|Spatial Interaction| 0 | 0 | 0 |

## Explanation:

Drawing unit has the data interaction with all the units as the drawing unit has to take input from all the systems.

## **Functional tree v/s component hierarchy**

![](https://user-images.githubusercontent.com/46932559/52944685-05631000-3396-11e9-992a-d10841c39c3b.png)
