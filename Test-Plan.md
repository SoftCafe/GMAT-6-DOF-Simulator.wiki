# Software Test Environment
## Names of Test Locations
### Facilities
### Remote Facilities
### Cloud
## Test Infrastructure
### Test Hardware
### Test Software
### Network
### Security
### Configuration Control
## Automation
## Personnel
## Other Participating Organizations
## Summary of Tests by Location
# Analysis, Trials, Simulation
# Tests
## General Test Conditions
## Test Progression
## Data Retention Requirements
## Truth Data
## Unit Tests
## Functional Tests
## Integration Tests
### Internal Interface Tests
### External Interface Tests
## User Interface Tests
## Qualification
## Regression Tests
## System Tests

To estimate the precision and accuracy of system under test, we use "hypothesis" (https://hypothesis.readthedocs.io/en/latest/stateful.html) for state based probabilistic tests.

The file simulation.test.py contains some sample code that illustrates how we could test the system as a whole.

This test runner will run a series of markov model based tests.

The test runner will test two things at each step in the markov process: (a) rules, and (b) invariants

Rules have (a) preconditions, (b) actions, and (c) postconditions. See https://en.wikipedia.org/wiki/Hoare_logic

A rule will not be executed if the preconditions are not true.

Invariants are properties that must always be true.

This snippet shows an example of how you could test the system when it is in the "RUNNING_CONTROL_LAWS" state

```python
    @rule()
    @precondition(lambda self: self.simulation_state == "RUNNING_CONTROL_LAWS" )
    def control_law_action1(self):
        # Fake action
        new_state = self.matlab_engine.action1(
            self.J_1,
            self.J_2,
            self.J_3,
            self.J_T,

            self.omega_1,
            self.omega_2,
            self.omega_3,
            self.omega_T,
            
            self.T1_ext,
            self.T2_ext,
            self.T3_ext,
            self.T_ext,

            self.u_1,
            self.u_2,
            self.u_3
        )

        # Fake Postconditions
        assert new_state.J_1 > 0
        assert new_state.J_2 > 0
        assert new_state.J_3 > 0
        assert new_state.J_T > 0

        # Update the system state
        self.J_1 = new_state.J_1
        self.J_2 = new_state.J_2
        self.J_3 = new_state.J_3
        self.J_T = new_state.J_T
```

This snippet give an example of how you can test invariants

```python
    @invariant()
    def simulation_will_not_be_in_an_error_state(self):
        assert self.simulation_state != "ERROR"

    @invariant()
    def quaternion_invariant_extended_kalman_filtering_for_spacecraft_attitude_estimation(self):
        # Fake invariant check
        assert True
```

You would obviously use more sophisticated tests.

To truly test the system, we would need domain experts to write the tests.

The code base has several academic articles with we could use to determine invariants to test:
 - continuous-discrete-extended-kalman-filter-on-matrix-lie-groups-using-concentrated-gaussian-distributions.pdf
 - design_and_stability_of_an_on-orbit_attitude_control_system_using_reaction_control_thrusters.pdf
 - discrete-extended-kalman-filter-on-lie-groups.pdf
 - kalman_filtering_for_relative_spacecraft_attitude_and_position_estimation.pdf
 - quaternion_invariant_extended_kalman_filtering_for_spacecraft_attitude_estimation.pdf
 - symmetry-preserving-observers .pdf
 - the_invariant_unscented_kalman_filter.pdf


## Demonstration and Validation
