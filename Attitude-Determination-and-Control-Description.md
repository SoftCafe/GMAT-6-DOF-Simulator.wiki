# **Scope**
The objective of this project is a non-real-time, software simulation of a 3-axis spacecraft attitude control system to be integrated with the NASA General Mission Analysis Tool (GMAT).  The target version of GMAT is R2018a. 
The objective product of the project is considered an extension of GMAT.
## **Identification**
The title of this project is the GMAT 6-Degree of Freedom Attitude Determination and Control (ADAC) Simulator.

Within this wiki, contributors shall be consistent with the identification of this product in order to avoid ambiguity with existing features of GMAT, actual attitude control systems, or any other simulation or type of simulation that may be in development or deployment.

Acceptable phrases for identification are as follows:
* "6-DOF Simulator"
* "6-DOF Sim"
* "3-Axis ADAC Sim"
* "ADAC Sim"
* "Simulator" or "Sim" (only where context is clear)

The scope of the product is a software extension that models a 3-axis ADAC subsystem.  Note that the result of integration with GMAT will be a 6-degree of freedom mission simulation capability.  

The contributor shall avoid the ambiguity in identifying this product and project.  The best practice is to use the formal title once at the beginning of a topic then subsequently refer to the product as the "Simulator".
## **System Overview**
The Simulator provides a facility for incorporation of 3-axis ADAC subsystem model into the GMAT spacecraft, environment, and mission modeling script language.

ADAC subsystem requirements are driven almost entirely by Mission Objectives and Spacecraft Characteristics. 

For the Simulator the range of Missions and Spacecraft that can be modeled are constrained by the semantics available in the GMAT mission modeling language.  For this reason, the developer must consider how each of the features to be implemented are reflected in the commands and resources defined by the GMAT modeling language.  

The execution of the particular simulation extension which is the object of this project (e.g. "6-DOF Simulator") must be created (or not) under the control of the modeling language.  The user may prefer other simulation extensions to be executed by his mission model, in lieu of the ADAC Sim which is the subject of this project.

The first step in design of a spacecraft attitude control system is to identify the spacecraft states and corresponding attitude control modes. For a spacecraft, its states are typically associated with a sequence of events, such as Launch or Payload Separation.  This is why a GMAT user creates a mission model and executes it in GMAT, to design or further characterize the attitude control requirements for a design instance of a spacecraft states and mission modes.

The particular complement of ADAC sensors and actuators, such as reaction wheels or sun sensors, must also be created in the modeling language, since the mission toolkit must model a variety of different spacecraft.

Forces applied to the spacecraft by the reaction control thrusters or main propulsion appear as torques to the attitude determination subsystem.  The torques result from the moment arm of each force relative to the centroid of the spacecraft. it is necessary for the Simulation to model the moment of inertia of the spacecraft in order to calculate the associated control and disturbance torques as input for attitude determination.

Related to each of the following mode descriptions, further requirements will be developed within the specification section of this Wiki.  The modes themselves have been extracted from Table 19-6 of the SMAD[1] pp. 574 - 579 and are representative.
* **Reset**: simulate a non-controlling state.  The simulation is listening for commands, may have access to limited sensor data, but is otherwise quiescent (no simulated ADAC outputs). This is the base start-up mode.
* **Spin Stabilization**: simulate an ADAC subsystem which is processing and is able to sense the direction of the sun.  The Simulation. The Simulation models spin stabilization about the vehicle principal axis such that body mounted solar arrays are maximally illuminated. Note that this mode may be used as a contingency state, or as part of post-launch separation.  
* **Zero Momentum**: The Simulation is connected to created hardware models, such as inertial reference unit, and thrusters. The Simulation nulls attitude errors derived from a commanded angle of pointing, or rotation rate.
* **Momentum Bias**: The Simulation is connected to created hardware models, and provides a control torque about any or all of the three axes.  This mode slews the modeled spacecraft about any one axis bringing it to a commanded pointing attitude. In order to perform an attitude hold of the commanded pointing, the Simulation shall transition back toZero Momentum mode based upon achieving modeled angle and rate errors.

Note that in the above two mode requirements, i.e. a single state of the ADAC subsystem, able to sense angular rates, control momentum in 3 axes, and provide a control torque about any or all of the three axes, is assigned two modes, e.g.
Zero Momentum, and Momentum Bias.
## **Document Description**
Note that the word "shall" within this Wiki, or any phrase containing it indicates a mandatory condition or requirement.
* Where a "shall" is tentative the contributor shall so indicate using the bracketed acronym [TBR] for "To Be Revised".
* Where a "shall" is missing information, the contributor shall so indicate using the bracketed acronym [TBS] for "To Be Supplied."
* Where a missing feature, requirement, or condition is entirely missing, the contributor shall so indicate using the bracketed acronym [TBD] for "To Be Determined".
* Where [TBD] expressions are used, the contributor shall originate a Feature request using the template provided by the project.

