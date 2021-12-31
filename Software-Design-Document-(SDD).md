# 1. Introduction

This document provides detailed information about Automated Self Learning Bus Simulation
system software. It will explain how the proposed method works and The user interface of this method.
The purpose of this document is to provide guidance for users.

## 1.1 Purpose
The purpose of this document is to provide detailed information on the proposed project "Automatic self-learning bus simulation".
This document contains the architecture design description of the Automated Self Learning Bus Simulation. It includes the features, specifications, functionalities of the system. It shows how the use cases shown in the SRS are implemented in the system.


## 1.2 Scope of Project
This project aims to create a self-driving bus that learns and adapts to the road conditions. The vehicle will examine its environment and act accordingly. The algorithm will be given various data through the sensors on the bus to reach the correct action. Our environments will be generated using the Unity Engine. We will be using Machine Learning concepts to create the algorithm.

## 1.3 Definitions, Acronyms, Abbreviations (Glossary)
| Terminology  | Definition |
| ------------- | ------------- |
| Passenger  | Person or persons using the Automated Self-Learning Bus to travel between specific bus stops  |
| Bus Stop  | Predetermined places where passengers can perform their get-off and get-on functions  |
|​Autonomous Driving | An autonomous car is a vehicle capable of sensing its environment and operating without human involvement |
| SDD  ​| Software Design Document   |
| ML  ​| Machine Learning |
| CPU ​| Central Process Unit |

## 1.4 Overview of Document
This section provides information about the contents of the rest of the document as follows:
Section "TBD" describes the problem and details the design of this project along with the class
architecture. Section "TBD" displays and explains the block diagram of the system, which is
designed according to use cases in SRS document.

# 2. System Architecture
## 2.1 Description of Problem
The average person spends 70 hours a year in traffic. We aim to prevent this, to save time for people and to cause less harm to the environment with minimum fuel consumption. In addition, we aim to prevent human errors and increase the safety of our passengers. If what we do in simulation is successful enough, it is very likely that we will see the results of this experience in the real world.

## 2.2 Technologies/Tools Used
This simulation will be built on Unity Engine using Unity Engine ML Libraries[1]. C# language will be used as the programming language.

## 2.3 Architecture Design
### 2.3.1 Activity Diagram
[![Activity Diagram](https://iili.io/YMRu8G.png)](https://freeimage.host/i/YMRu8G)
### 2.3.2 Dataflow Diagram
[![Y1s0qQ.md.png](https://iili.io/Y1s0qQ.md.png)](https://freeimage.host/i/Y1s0qQ)
### 2.3.3 Architecture Design of Automated Self Learning Bus Simulation
* Case: Start Program
Overview User starts the simulation. Response The road is generated, bus starts its path, the sensors start and continues until simulation is ended.

* Case: End Program
Overview User ends the simulation. Response Simulation is ended, total distance travelled and number of bus stops achieved is given to user.

* Case: Enviroment Controller
Overview Sensors on the bus returns distance of objects that are in sensor range. Response Sensor data is given to the machine learning algorithm to decide the next response.

* Case: Brake
Overview Slows the bus down when an obstacle or a red light appears. Response When sensors detect an obstacle or a red light the bus starts slowing down to increase its time to reach the object.

* Case: Accelerate
Overview Increases the buses speed when sensors do not detect an obstacle. Response The bus starts to accelerate when the traffic light turns green or when an obstacle disapears from sensor range.

* Case: Stop
Overview Slows the bus down to stop. Response If the bus gets close to obstacle or a red light despite slowing down it is stopped until the reason is cleared.

* Case: Red Light
Overview Sensors detect a red light in front of the bus ands slows down. Response Slows the bus down when a red trafic light is seen in front of the bus and stops if the bus gets too close.

* Case: Green Light
Overview Sensors detect a greenlight in front of te bus. Response Increases the buses speed when an obstacle is cleared or the red light turns green.

* Case: Bus Stop
Overview Sensor detects a bus stop and changes route to it. Response Sensor detects a bus stop and changes route to stop on it.

* Case: Road Outline
Overview Sensors measure the distance to road boundries. Response Sensors measure the distance to road boundries andsteers away if too close.

# 3. Simulation Environment

In our project, we will use Unity Engine to test our code so we will need an environment to observe the results.

## 3.1 Modelling Environment
The development environment of this project is Unity3D and some tools such as Blender and Maya. We will also use some assets in the Unity Asset Store to increase the speed of game development, such as cars, houses, obstacles, maps, level design and other things. For lighting, particle effects, sound effects and animation, we will use the Unity game engine.
We will use low-poly design as they all use as few polygons as possible to define the shape of the object. In low-polygon design, you can get performance at the same time due to details and polygons. We need excellent performance to better train our bus agents.



# References

[1]- Unity-Technologies. (n.d.). Unity-Technologies/ML-Agents: Unity Machine Learning Agents Toolkit. GitHub. Retrieved December 29, 2021, from https://github.com/Unity-Technologies/ml-agents 




