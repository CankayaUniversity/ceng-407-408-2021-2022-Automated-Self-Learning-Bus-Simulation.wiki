Table of Contents 
1.Introduction  
1.1 Purpose 
1.2 Scope 
1.3 Glossary 
1.4 Overview 
2.Overall Description 
2.1 Product Perspective
3. Requirement Specification
3.1. External Interface Requirements
3.1.1. User Interfaces
3.1.2. Hardware Interfaces
3.1.3. Software Interfaces
3.1.4. Communication Interfaces
3.2. Functional Requirements
3.2.1. Use Cases	
3.3. Non-functional Requirements
3.3.1. Performance Requirements
3.3.2. Safety Requirements
3.3.3. Security Requirements
4. References











		1.Introduction

 1.1 Purpose 
The purpose of this document is to outline the requirements for the Autonomous Bus Simulation project. It will describe features, parameters and goals. Also it will lay out how we plan to develop the project. 
1.2 Scope 
This project aims to create a self-driving bus that learns and adapts to the road conditions. The vehicle will examine its environment and act accordingly. The algorithm will be given various data through the sensors on the bus to reach the correct action. Our environments will be generated using the Unity Engine. We will be using Machine Learning concepts to create the algorithm.
1.3 Glossary 
Terminology
Definition
Passenger
Person or persons using the Automated Self-Learning Bus to travel between specific bus stops.
Bus Stop
Predetermined places where passengers can perform their get-off and get-on functions.
Autonomous Driving
An autonomous car is a vehicle capable of sensing its environment and operating without human involvement.[1]
SRS
Software Requirements Specification
ML
Machine Learning
CPU
Central Process Unit  


1.4 Overview 
The remaining sections of this document provides a general description. Overall description of this project is discussed in section 2. Section 3 includes the functional requirements and details of the requirements for developers. Section 4 includes the various References. 

2.Overall Description 

2.1 Product Perspective 
First of all we will create the environment for the bus to learn, we will create a path with several obstacles and stops. The bus will be implemented with several sensors to calculate its distance between obstacles, stops and edges of the road. After we have the data necessary we will implement a Machine Learning algorithm to choose which action the bus should take.


3. Requirement Specification
3.1. External Interface Requirements
3.1.1. User Interfaces
The user starts the system and determines the locations of the bus stops on the map and the order in which they will be followed.
3.1.2. Hardware Interfaces
Currently uses the environmental sensors and cameras in the Simulation. If it will be used in real life in the future, it needs advanced sensors such as LIDAR[2] and a control unit to process the data from these sensors.
3.1.3. Software Interfaces
The simulation environment requires Unity Engine. Python compiler is required to use machine learning algorithms.
3.1.4. Communication Interfaces
There are no external communications interface requirements.





3.2. Functional Requirements
3.2.1. Use Cases																																				
Use Case
Description
Start Program	
User starts the simulation.	
End Program
User ends simulation.
Environment Controller
Checks sensors to estimate distance with the environment.	
Brake
Slows down the bus.	
Accelerate	
Increases the speed of the bus.
Stop
Bus breaks until speed is 0.
Red Light
Traffic light with red light on.	
Green Light	
Traffic light with green light on.
Bus Stop 
Bus stop in sensor range.
Road Outline
Guides bus to stay within the road limits.		



3.2.1.1 Case: Start Program
Overview
User starts the simulation.
Response
The road is generated, bus starts its path, the sensors start and continues until simulation is ended.
3.2.1.2 Case: End Program
Overview
User ends the simulation.
Response
Simulation is ended, total distance travelled and number of bus stops achieved is given to user.
3.2.1.3 Case: Enviroment Controller
Overview
Sensors on the bus returns distance of objects that are in sensor range.
Response
Sensor data is given to the machine learning algorithm to decide the next response.
3.2.1.4 Case: Brake
Overview
Slows the bus down when an obstacle or a red light appears.
Response
When sensors detect an obstacle or a red light the bus starts slowing down to increase its time to reach the object.
3.2.1.5 Case: Accelerate
Overview
Increases the buses speed when sensors do not detect an obstacle.
Response
The bus starts to accelerate when the traffic light turns green or when an obstacle disapears from sensor range.
3.2.1.6 Case: Stop
Overview
Slows the bus down to stop.
Response
If the bus gets close to obstacle or a red light despite slowing down it is stopped until the reason is cleared.
3.2.1.7 Case: Red Light
Overview
Sensors detect a red light in front of the bus ands slows down.
Response
Slows the bus down when a red trafic light is seen in front of the bus and stops if the bus gets too close.
3.2.1.8 Case: Green Light
Overview
Sensors detect a greenlight in front of te bus.
Response
Increases the buses speed when an obstacle is cleared or the red light turns green.
3.2.1.9 Case: Bus Stop
Overview
Sensor detects a bus stop and changes route to it.
Response
Sensor detects a bus stop and changes route to stop on it.
3.2.1.10 Case: Road Outline
Overview
Sensors measure the distance to road boundries.
Response
Sensors measure the distance to road boundries andsteers away if too close.




3.3. Non-functional Requirements
3.3.1. Performance Requirements
The Automated Self-Learning Bus must quickly analyze and react to environmental changes while in motion. Response time should be minimal.
It should determine the route to be taken in the shortest time between bus stops in the most effective way. In the face of unexpected situations in traffic, he should review new routes and reach the bus stop within the expected time interval.
3.3.2. Safety Requirements
The Automated Self-Learning Bus must act within the traffic rules and avoid accidents that could endanger the life of the passengers in extraordinary situations.
The Automated Self-Learning Bus should analyze the environmental elements well and avoid the mistakes of careless people or other creatures. For example, a distracted person suddenly jumping onto the road, children running on the streets open to traffic, or street animals crossing the street.
3.3.3. Security Requirements
The Automated Self-Learning Bus must have a defense system against cyber attacks. Potential cyber attacks of individuals or groups with bad intentions may endanger the lives of passengers or pedestrians or cause accidents with material damage.
In another possibility, malicious attackers can take the bus off its route for fun, preventing it from working properly. For example, the city bus travels between cities after the attack.


4. References
[1] - What is an autonomous car? Synopsys. (n.d.). Retrieved December 8, 2021, from https://www.synopsys.com/automotive/what-is-autonomous-car.html.
[2] -  US Department of Commerce, N. O. and A. A. (2012, October 1). Lidar. NOAA's National Ocean Service. Retrieved December 8, 2021, from https://oceanservice.noaa.gov/facts/lidar.html.
