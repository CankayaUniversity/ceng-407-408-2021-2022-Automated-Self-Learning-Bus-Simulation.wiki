# 1. Introduction
## 1.1 Version Control
| Version No | Description of Changes | Date |
| ------------- | ------------- | ------------- |
| V1.0 | First Workable Version  | 26 May 2022 |

## 1.2 Overview
This project aims to create a self-driving bus that learns and adapts to the road conditions. The usage status of the system was described in the SRS document. The system will be tested in different environments according to these characteristics.

## 1.3 Scope
This document covers the test plan of use cases, test design features and test scenarios corresponding to the test plan.

## 1.4 Terminology
| Terminology  | Definition |
| ------------- | ------------- |
| Bus Stop  | Predetermined places where passengers can perform their get-off and get-on functions  |
|​Autonomous Driving | An autonomous car is a vehicle capable of sensing its environment and operating without human involvement |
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
