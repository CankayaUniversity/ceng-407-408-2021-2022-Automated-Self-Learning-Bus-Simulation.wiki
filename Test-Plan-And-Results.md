# 1. Introduction
## 1.1 Version Control
| Version No | Description of Changes | Date |
| ------------- | ------------- | ------------- |
| V1.0 | First Workable Version  | 26 May 2022 |

## 1.2 Overview
This project aims to create a self-driving bus that learns and adapts to the road conditions. The usage status of the system was described in the SRS and SDD document. The system will be tested in different environments according to these characteristics.

## 1.3 Scope
This document covers the test plan of use cases, test design features and test scenarios corresponding to the test plan.

## 1.4 Terminology
| Terminology  | Definition |
| ------------- | ------------- |
| Bus Stop  | Predetermined places where passengers can perform their get-off and get-on functions  |
|​Autonomous Driving | An autonomous car is a vehicle capable of sensing its environment and operating without human involvement |
| SRS ​ | Software Requirements Specification |
| SDD  ​| Software Design Document   |
| ML  ​| Machine Learning |
| CPU ​| Central Process Unit |

# 2. Features To Be Tested
This section will provide information about the features that are planned to be tested. After, the test results will be evaluated according to the expected results.

## 2.1 Autonomous Driving
In the simulation, the vehicle must be able to drive on its own, following the rules, without leaving the road, and without endangering the opposite lane.

## 2.2 Bus Stop Statuses
The vehicle must give the appropriate response to the bus stops.

## 2.3 City and Wayfinding
The vehicle must find its way through the mixed city layout and go to the bus stops in the designated order.

# 3. Features Not To Be Tested
## 3.1 Traffic Conditions
The vehicle will not be tested in traffic conditions along with different vehicles, in congested traffic, and in situations such as road work.

## 3.2 Multiple City Conditions
The vehicle will not be tested in more than one city, in a different traffic pattern from the main one, and in the traffic rules of different countries.

# 4. Item Pass / Fail Criteria 
The vehicle must proceed on the road following the traffic rules, stop at the bus stops and wait, find the bus stops in the city layout.

## 4.1 Exit Criteria
All of the planned test plans were executed.
Must pass all high-priority and required medium-priority tests.

# 5. References
[1] GitHub. Retrieved May 26, 2022, from https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Automated-Self-Learning-Bus-Simulation/wiki/Software-Requirements-Specification-(SRS) <br>
[2] GitHub. Retrieved May 26, 2022, from https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Automated-Self-Learning-Bus-Simulation/wiki/Software-Design-Document-(SDD) 

# 6. Test Design Specifications
## 6.1 Autonomous Driving (AD)
### 6.1.1 Sub Features To Be Tested
#### Not staying still at the beginning (AD.NSS)
The vehicle must not remain stationary under the initial condition. The vehicle should start its way with the first movement.

#### Ability To Progress On The Road (AD.APR)
The vehicle should proceed without leaving the road by processing the data it receives from the vehicle sensors and learning on its own with the ability to learn reinforcement.

#### Ability To Progress In Own Lane (AD.APL)
As the next step to the successful progress of the car on the road, it should be able to safely move on its own lane, observing traffic rules, without crossing to the opposite lane. You must turn in the lane at turns and on 4 roads.

## 6.2 Bus Stop Statuses (BSS)
### 6.2.1 Sub Features To Be Tested
#### Stopping When You Arrive At The Bus Stop (BSS.SBS)
When the vehicle arrives at the bus stop, it must stop safely in order to pick up or drop off passengers.

#### Waiting At The Bus Stop (BSS.WBS)
The vehicle must stand stationary at the bus stop for a certain period of time. It should not move forward, or backward.

#### Moving From The Bus Stop (BSS.MBS)
When the vehicle makes the necessary wait at the bus stop, it should move forward, not backward, following the rules.

## 6.3 City and Wayfinding (CW)
### 6.3.1 Sub Features To Be Tested
#### Path Finding (CW.PF)
The vehicle must figure out where it should go in difficult city conditions and move along the right path.

#### Going To Bus Stops (CW.GBS)
The vehicle must find the bus stops in the order determined by the user using the correct path and reach the correct stop.

# 7. Detailed Test Cases
###
|  |  |
| ------------- | ------------- |
| TC_ID | AD.NSS.01 |
| Purpose | The vehicle must not remain stationary under the initial condition. The vehicle should start its way with the first movement. |
| Requirements | 2.1.1 |
| Priority | High |
| Estimated Time Needed | 5 sec |
| Dependency | First Workable Version |
| Setup | Set up and run the test simulation |
| Procedure | Run unity and open the project <br> Train the vehicle to move on the road with a balance of gain and loss <br> Put the vehicle on any road and observe the first movement. |
| Cleanup | Stop the simulation |

|  |  |
| ------------- | ------------- |
| TC_ID | AD.APR.01 |
| Purpose | The vehicle should proceed without leaving the road by processing the data it receives from the vehicle sensors and learning on its own with the ability to learn reinforcement. |
| Requirements | 2.1.2  |
| Priority | High |
| Estimated Time Needed | 1 min  |
| Dependency | 2.1.1  |
| Setup | Set up and run the test simulation  |
| Procedure | Run unity and open the project <br> Add road structure and other environmental factors <br> Train the agent on this system <br> Observe your vehicle on the road in a small city environment |
| Cleanup | Stop the simulation  |

|  |  |
| ------------- | ------------- |
| TC_ID | AD.APL.01 |
| Purpose | As the next step to the successful progress of the car on the road, it should be able to safely move on its own lane, observing traffic rules, without crossing to the opposite lane. You must turn in the lane at turns and on 4 roads. |
| Requirements | 2.1.3  |
| Priority | High |
| Estimated Time Needed | 1.5 min  |
| Dependency | 2.1.1 and 2.1.2  |
| Setup | Set up and run the test simulation  |
| Procedure | Run unity and open the project <br> Add lines to the test environment performed with AD.APR.01 and train the vehicle. <br> Add lines to the test environment on AD.APL.01 and observe the behavior of the vehicle. |
| Cleanup | Stop the simulationn  |

|  |  |
| ------------- | ------------- |
| TC_ID | BSS.MBS.01 |
| Purpose | When the vehicle arrives at the bus stop, it must stop safely in order to pick up or drop off passengers. |
| Requirements | 2.2.1  |
| Priority | High |
| Estimated Time Needed | 20 sec |
| Dependency | 2.1.3  |
| Setup | Set up and run the test simulation  |
| Procedure | Run unity and open the project <br> Add a bus stop to the route, edit and retrain the agent's gain-loss balance. <br> Add a bus stop to the route and observe the movements of the vehicle. |
| Cleanup | Stop the simulation  |

|  |  |
| ------------- | ------------- |
| TC_ID | BSS.WBS.01 |
| Purpose | The vehicle must stand stationary at the bus stop for a certain period of time. It should not move forward, or backward. |
| Requirements | 2.2.2  |
| Priority | High |
| Estimated Time Needed | 20 sec |
| Dependency | 2.2.1  |
| Setup | Set up and run the test simulation  |
| Procedure | Run unity and open the project <br> Train the vehicle by making a loss if it does not stop at the bus stop for a certain period of time. <br> Perform the same test as in case BSS.MBS.01 |
| Cleanup | Stop the simulation |

|  |  |
| ------------- | ------------- |
| TC_ID | BSS.MBS.01 |
| Purpose | When the vehicle makes the necessary wait at the bus stop, it should move forward, not backward, following the rules. |
| Requirements | 2.2.3  |
| Priority | High |
| Estimated Time Needed | 10 sec |
| Dependency | 2.2.2 |
| Setup | Set up and run the test simulation |
| Procedure | Run unity and open the project <br> Train the car by making a loss if it remains stationary at the bus stop. <br> Perform the same test as in case BSS.MBS.01 |
| Cleanup | Stop the simulation |

|  |  |
| ------------- | ------------- |
| TC_ID | CW.PF.01 |
| Purpose | The vehicle must find the most optimal path between it and the destination using the pathfinding algorithm. |
| Requirements | 2.3.1 |
| Priority | Medium |
| Estimated Time Needed | 1.5 min |
| Dependency | 2.1.3 |
| Setup | Set up and run the test simulation |
| Procedure | Run unity and open the project <br> Determine the mixed city layout and roads, and integrate the wayfinding algorithm with the agent. <br>  Observe the experiences of finding the optimal path between two routes in mixed city conditions. |
| Cleanup | Stop the simulation |

|  |  |
| ------------- | ------------- |
| TC_ID | CW.GBS.01 |
| Purpose | The vehicle must find the optimal route between bus stops using the pathfinding algorithm. |
| Requirements | 2.3.2  |
| Priority | Medium |
| Estimated Time Needed | 1.5 min |
| Dependency | 2.1.3 and 2.3.2 |
| Setup | Set up and run the test simulation |
| Procedure | Run unity and open the project <br> Adapt the algorithm in the CW.GBS.01 conditions to the stops. <br> Observe the optimal finding situation between two stops using the pathfinding algorithm in condition CW.GBS.01. |
| Cleanup | Stop the simulation |


# 8. Test Results
## 8.1 Individual Test Results
| TC_ID | Priority  | Result | Explanation |
| ------| --------- | ------ | ----------- |
| 2.1.1 | High  | Pass | The vehicle must not remain stationary under the initial condition. The vehicle should start its way with the first movement |
| 2.1.2 | High  | Pass | The vehicle should proceed without leaving the road by processing the data it receives from the vehicle sensors and learning on its own with the ability to learn reinforcement |
| 2.1.3 | High  | Pass | As the next step to the successful progress of the car on the road, it should be able to safely move on its own lane, observing traffic rules, without crossing to the opposite lane. You must turn in the lane at turns and on 4 roads |
| 2.2.1 | High  | Pass | When the vehicle arrives at the bus stop, it must stop safely in order to pick up or drop off passengers |
| 2.2.2 | High  | Pass | The vehicle must stand stationary at the bus stop for a certain period of time. It should not move forward, or backward |
| 2.2.3 | High  | Pass | When the vehicle makes the necessary wait at the bus stop, it should move forward, not backward, following the rules |
| 2.3.1 | Medium | Pass | The vehicle must find the most optimal path between it and the destination using the pathfinding algorithm. |
| 2.3.2 | Medium | Pass | The vehicle must find the optimal route between bus stops using the pathfinding algorithm. |

## 8.2 Summary of Test Results
| Priority  | Number of TCs | Executed | Passed |
| ------| --------- | ------ | ----------- |
| High | 6 | 6 | 6 |
| Medium | 2 | 2 | 2 |
| Low | 0 | 0 | 0 |
| Total | 8 | 8 | 8 |

## 8.3 Exit Criteria

| Criteria | Met or Not |
| ------| --------- |
| All test cases are executed | Met |
| All High and Medium Priority test cases passed | Met |

We have implemented the test cases given in the table above. All test cases have passed. The software development process is successfully completed on the estimated time schedule. Therefore, the exit criteria are met.

