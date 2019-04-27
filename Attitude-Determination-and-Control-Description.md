# **Scope**
The objective of this project is a non-real-time, software simulation of a spacecraft attitude control system to be integrated with the NASA General Mission Analysis Tool (GMAT).  The target version of GMAT is R2018a. 
The objective product of the project is considered an extension of GMAT.
## **Identification**
The title of this project is the GMAT 6-Degree of Freedom Simulator.
Within this wiki, contributors shall be consistent with the identification of this product in order to avoid ambiguity with existing features of GMAT, actual attitude control systems, or any other simulation or type of simulation that may be in development or deployment.
Acceptable phrases for identification are as follows:
* "6-DOF Simulator" [TBR]
* "6-DOF Sim" [TBR]
* "Simulator" (only where context is clear)

Though the scope of the product is actually a software extension that models a 3-degree of freedom attitude control system, the formal name of the project is GMAT 6-Degree of Freedom Simulator, because the result of integration with GMAT will be a 6-degree of freedom mission simulation capability.  Therefore the contributor shall avoid the ambiguity of identifying this product as a "3-DOF" artifact.  It is best to simply refer to the product as the "Simulator".
## **System Overview**
The Simulator provides a facility for incorporation of 3-degree of freedom attitude determination and control into the GMAT spacecraft, environment, and mission modeling script language.
Attitude Determination and Control (ADAC) subsystem requirements are driven almost entirely by Mission Objectives and Spacecraft Characteristics. For the Simulator a range of Missions and Spacecraft which can only be constrained by the mission modeling language must be accommodated.  For this reason, the developer must consider how each of the features described in this section are reflected in the allowable semantics of the GMAT modeling language.
The first step in design of an attitude control system is to identify the attitude control modes by spacecraft state. The states and modes identified in Table 1 shall be simulated.
![Table1 System States and Modes](File://C:/Users/chelm/Documents/Images-Working/6-DOFSimulatorTable1.png)

## **Document Description**
This Wiki is intended to be a living journal of the intent, bounds, architecture, requirements, design, and project for development of the simulator.
Note that the word "shall" or any phrase containing it indicates a mandatory condition or requirement.  
Where a "shall" is tentative the contributor shall so indicate using the bracketed acronym [TBR] for "To Be Revised".
Where a "shall" is missing information, the contributor shall so indicate using the bracketed acronym [TBS] for "To Be Supplied."
Where a missing feature, requirement, or condition is entirely missing, the contributor shall so indicate using the bracketed acronym [TBD] for "To Be Determined".
Where [TBD] expressions are used, the contributor shall originate a Feature request using the template provided by the project.

