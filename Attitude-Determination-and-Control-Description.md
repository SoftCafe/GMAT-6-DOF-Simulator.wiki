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

The scope of the product is a software extension that models a 3-axis ADAC subsystem.  The result of integration with GMAT will be a 6-degree of freedom spacecraft dynamics and kinematic capability which extends and cooperates with GMAT's existing mission simulation facility.  

The contributor shall avoid the ambiguity in identifying this product and project.  The best practice is to use the formal title once at the beginning of a topic then subsequently refer to the product as the "Simulator".
## **System Overview**
The Simulator provides a facility for incorporating a user modeled 3-axis ADAC subsystem into the GMAT resource and mission modeling script language for non-real-time simulation. Note that the GMAT system modeling language must be extended to include models of attitude determination sensors, attitude control actuators, spacecraft dynamics, and control laws.  Requirements appear in the specification section of the Wiki.

The developer must consider how each of the features to be implemented are reflected in the commands and resources defined by the GMAT modeling language.  

The first step in design of a spacecraft attitude control system is to identify the spacecraft states and corresponding attitude control modes. For a spacecraft, its states are typically associated with a sequence of events, such as Launch or Payload Separation.  This is why a GMAT user creates a mission model and executes it in GMAT, to design or further characterize the attitude control requirements for a design instance of spacecraft states and mission modes. 

The ADACS system state can be defined by the set of powered and active sensors provided by the spacecraft, the active actuators provided by the spacecraft, any substate of these sensors and actuators which are active, and the current mass properties of the spacecraft. The particular complement of sensors and actuators which define the 6-DOF Simulator state are created and activated using the GMAT modeling language.  This enables GMAT to model a variety of different spacecraft configurations.

GMAT has a very complete astrodynamics force model built into it.  Forces applied to the spacecraft by drag, Solar Radiation Pressure, higher-order gravitational terms, reaction control thrusters, or main propulsion appear as torques to the ADAC subsystem.  The torques result from the moment arm of each force relative to the centroid of the spacecraft. Therefore, it is necessary for the Simulation to model the geometry and moments of inertia of the spacecraft in order to calculate the associated control and disturbance torques as input for attitude determination.

Related to each of the following mode descriptions, further requirements will be developed within the specification section of this Wiki.  With the exception of "Reset" mode, the modes that follow below have been extracted from Table 19-6 of the SMAD[1] pp. 574 - 579 and are representative of the features straightforward 3-axis ADAC models will need to implement.
* **Reset**: simulate a non-controlling state.  The simulation is listening for commands, may have access to limited sensor data, but is otherwise quiescent (no simulated ADAC outputs). This is the base start-up mode.
* **Spin Stabilization**: simulate an ADAC subsystem which is processing and is able to sense the direction of the sun.  The Simulation models spin stabilization about the vehicle principal axis such that body mounted solar arrays are maximally illuminated. Note that this mode may be used as a contingency state, or as part of post-launch separation.  
* **Zero Momentum**: The Simulation is connected to created hardware models, such as inertial reference unit, and thrusters. The Simulation nulls attitude errors derived from a commanded angle of pointing, or rotation rate.
* **Momentum Bias**: The Simulation is connected to created hardware models, and provides a control torque about any or all of the three axes.  This mode slews the modeled spacecraft about any one axis bringing it to a commanded pointing attitude. In order to perform an attitude hold of the commanded pointing, the Simulation shall transition back to Zero Momentum mode based upon achieving modeled angle and rate errors.

Note that a single state exists in the ADAC subsystem, described "able to sense angular rates, control momentum in 3 axes, and provide a control torque about any or all of the three axes," to which is assigned both the Zero Momentum, and Momentum Bias mode. The GMAT spacecraft model must be extended to Create spacecraft states and assign ADAC modes to them.  This can best be done by creating the complement of sensor and actuator resources, parameterizing the sensor and actuator substates (active and inactive as a minimum) and assigning the sensor and actuator models to spacecraft states. 
## **Document Description**
Note that the word "shall" within this Wiki, or any phrase containing it indicates a mandatory condition or requirement.
* Where a "shall" is tentative the contributor shall so indicate using the bracketed acronym [TBR] for "To Be Revised".
* Where a "shall" is missing information, the contributor shall so indicate using the bracketed acronym [TBS] for "To Be Supplied."
* Where a missing feature, requirement, or condition is entirely missing, the contributor shall so indicate using the bracketed acronym [TBD] for "To Be Determined".
* Where [TBD] expressions are used, the contributor shall originate a Feature request using the template provided by the project.

