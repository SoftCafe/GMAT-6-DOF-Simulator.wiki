Welcome to the GMAT-6-Degree of Freedom Simulator wiki!

This is the repository for a project to add the capability to model and simulate the attitude control system for a 3-degree of freedom satellite using the NASA GMAT framework.  Note that the attitude control system senses angular acceleration, and integrates sensed acceleration to angular rate in body referenced Cartesian axes.  The angular rate is used as input to determine the required torques which will achieve and hold some commanded pointing angle.  Thus the satellite is said to be under 3-degrees of attitude control.  

The other three degrees of freedom in  are translation along the body referenced axes, which is already implemented by GMAT.  The objective of this project is to implement an Attitude extension to GMAT providing the 3-Degree of Freedom attitude determination and control functionality.  When integrated with GMAT, the resultant mission simulation will have 6-degrees of freedom (6-DOF).

GMAT provides a very simple implementation of a Spin Stabilization attitude control system, which may be used as a guide and example.

Please see the links at right to navigate this WIKI.
