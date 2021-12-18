# **Abstract**
Machine learning is gaining importance in areas where systems need to accuratly learn and adapt to new patterns with minimal human intervention. One such area is the rise of autonomous cars, with many big car manufacturers trying to improve their self-driving automobiles such as Tesla, Ford and Audi. The speed of development in this area is turning the idea of self-driving automobiles into reality, with the hope of eradicating non autonomous cars in cities which would drastically reduce car accidents and traffic, this also helps cars run more efficent lessening their effect on enviroment.
Our project aims to see how a self-driving bus may be implemented using machine learning, the bus must be able to drive on a predetermined route within the boundries of the road. We will simulate the bus and the road to test how our algorithm adapts to the route, after an acceptable result we will add obstacles for the bus to addapt once more.

# **ÖZ**
Makine öğrenimi sistemlerin yeni durumlara asgari insan yardımı ile kesin bir şekilde adapte olması gereken alanlarda önem kazanıyor. Bu alanlardan biri ise kendi kendine süren arabalar Tesla, Ford ve Audi gibi büyük otomobil üreten firmalar kendi kendini süren arabalarını geliştirmeye çalışıyor. Bu alandaki gelişmenin hızı kendi kendini süren araçları fikirden gerçeğe çeviriyor, hedefleri ise şehirlerde kendi kendine süremeyen arabalardan kurtulmak, buda şehirlerde kazaları ve trafiği yok denecek kadar azaltır, ayrıca arabaların daha verimli çalışmasını ve çevreye verdikleri zararı da azaltır.
Bizim projemiz makine öğrenmesi kullanarak kendi kendini süren bir otobüs yapmak, otobüs yol sınırlarına uyarak önceden belirlenmiş rotasında gitmeyi öğrenecek. Otobüsü ve yolu simüle edeceğiz ve algoritmamızın nasıl yola adapte olduğunu test edeceğiz, kabul edilebilir bir sonuç aldıktan sonra ise otobüsün rotasına engeller koyup yeniden adapte olmasını bekleyeceğiz.

# **Introduction**
Fully automated buses are expected to improve the competitiveness of public transportation services by eliminating the cost and performance constraints of human drivers and significantly reducing traffic accidents, thereby potentially revolutionizing the existing public transportation system. In an environment where centralized information is not available, multi-agent control systems are important and require agents to collaborate with other agents because they may not contain all the data or resources needed to achieve the goal.
Self-driving buses must learn to travel effectively in cities in order to integrate into the public transportation system. This can be achieved through reinforcement learning with intelligent agents. In this study, we will simulate the problem of automatic bus fleet control, which is a hard task for the agents due to random arrivals and incomplete observations of the environment. In response to this problem, we will be using a multi-agent reinforcement learning method . An agent-based simulation platform will be developed in the UNITY game engine to model the dynamic system of fixed stops/station loops, automated bus fleets, and passenger. We will be using The Unity Machine Learning Agents Toolkit (ML-Agents) which is an open-source project that enables games and simulations to serve as environments for training intelligent agents. 
      Our goal is to make a public bus driven by artificial intelligence that can reach all the bus stops in a 3D city on time and pick up and drop off passengers.

## Objectives
* The bus will be able to adapt to any particular city and bus stop patterns.
* The bus will follow the lanes on the road and drive in accordance with the traffic rules.
* In city simulation there will be cars moving in traffic, pedestrians walking on the pavement, and crossing in a three-dimensional observable way.
* When we change the city in the simulation environment (the locations of the bus stops, the road map of the city, the flow of traffic, etc.) The bus will be able to quickly adapt to all these changes.

**# 2. Previous Work Done**
## 2.1. Self-Parking Car Simulation using Reinforcement Learning Approach for Moderate Complexity Parking Scenario
Autonomous parking system is essential in reducing time for waiting to park in the parking spaces or looking for space, particularly in the smart city. We propose the auto-parking car simulation framework using proximal policy optimization for deep reinforcement learning in a moderately complex parking scenario which comprises basic and challenging zones for parking. Different configurations are explored including sparse and dense rewards combining with checkpoints, orientation reward and stay-in-collision punishment. It shows high success parking rate in a basic parking zone up to at more than 95%. For the more difficult parking zone, the model works better when each zone is trained separately.

## 2.2. Deep Learning Algorithm using Virtual Environment Data for Self-driving Car
Recent outstanding progresses in artificial intelligence researches enable many tries to implement self-driving cars. However, in real world, there are a lot of risks and cost problems to acquire training data for self-driving artificial intelligence algorithms. This paper proposes an algorithm to collect training data from a driving game, which has quite similar environment to the real world. In the data collection scheme, the proposed algorithm gathers both driving game screen image and control key value. We employ the collected data from virtual game environment to learn a deep neural network. Experimental result for applying the virtual driving game data to drive real world children's car show the effectiveness of the proposed algorithm.








# 3 .Sample Scenario on Risks
As great as it sounds, vehicles like self-driving cars, buses, or even airplanes aren't completely foolproof. There are potential risks and challenges in Automated Self-Learning Bus Simulation that may arise from the environment, people, or the system. To make these problems more understandable, we can go through certain headings.
 
## Systemic Challenges
First of all, we must develop the system we have built as much as possible before introducing environmental factors. In order to develop the system, we need a large amount of processing power. As the CPU and GPU components of the systems we use as a team are more suitable for daily use, we will be able to use machine learning models more limitedly. If we had professional equipment, we would have more modeling and testing opportunities. A 2020 AAA study[1] shows that despite the vast opportunities large corporations have, they found that, on average, during 4,000 miles of real-world driving equipped with active driver assistance systems, they experience some type of problem every 8 miles.
 
## Real Life Driving Conditions
While the Automated Self-Learning Bus is technologically equipped to help prevent human error and reduce traffic accident rates, the cities we live in may not be ready for the Automated Self-Learning Bus. Erased lanes, narrow streets, illegal actions of people we may encounter in traffic, cars parked in front of stops or obstacles placed in front of the stops, etc. everyday problems can cause the Automated Self-Learning Bus to give unexpected errors.

## Ethical Concerns
One of the phenomena that come to mind when talking about a self-driving vehicle is what the bus, which moves within the speed limits without any traffic violations, will do in case of a person or animal suddenly jumping onto the road. Should he crush any animal or human that he encounters? Or should he go off the road and risk the lives of those on the bus? In a survey conducted in the USA[2], the majority of the participants preferred the vehicle to have an accident rather than crushing the pedestrian.

## Cyber Attacks
No matter how advanced the systems (firewall) of the Automatic Self-Learning Bus are against possible cyber attacks, it is not 100% inaccessible from the outside like any device connected to the internet. In a possible scenario, if the attacker is targeted by individuals or groups, the lives of the people on the bus and the people in the vehicles sharing the same road with the bus may be endangered.

# Conclusion
As a result, in many parts of the world, we have seen that large car or technology companies or small venture groups are working on self-driving vehicles, and even a few large car companies are quite successful. However, when it comes to self-driving vehicles, the first thing that comes to mind is cars or long-distance trucks, and we have seen that not that much work has been done on buses. We got an idea about the previous self-driving vehicle studies and the problems that may be encountered. Our Automated Self-Learning Bus is aimed at cities with less traffic, fewer accident rates, and are more environmentally friendly.


