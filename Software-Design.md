# Software Dependencies

## Server

### Python3

### Flask

### Pybind11

## Firmware

### wiringPi

### Pca9685 

### HX711

### QT

# System 

# Logic

## State Machine

The behaviour of the automated bar can be represented as a state machine shown in the figure below. Once a cup has been placed  is ready for an order, once received it will begin to dispense. When completed it will go back to a ready state for another drink and if the cup is ever removed it will go back to waiting it to be placed.

The cup detection is done by the proximity sensor which returns a boolean value depending on whether or not it reads high or low.

Dispensing is monitored by the weight sensor; once the python web server receives an order it calculates the required weight to dispense from the required volume and a density lookup table. The servos mapped to that drink are then found and subsequently actuated until the weight is matched. Once completed the the server returns a response to ```dialogflow``` indicating to the user that their drink is ready.

### State Transition Diagram

<p align="center">
<img src="https://github.com/uog-mai/automated-bar/blob/develop/Software/assets/MooreStateModel.png">
</p>

# Real-time Response and Feedback

## Pins

## Filter

## I2C

## Multi-Threading vs Sequence

The following diagram displays the sequence of events; it is a completely sequential logic since it could be formulated as such. The response time is more than satsisfactory and making it parallel would only provide further complication. If it can be done in sequence then there is no reason to overcomplicate it.

### Sequence Diagram
<p align="center">
<img src="https://github.com/uog-mai/automated-bar/blob/develop/Software/assets/UMLDiagram.png">
</p>


# Compilation and Verification Tools

## CMake

## Travi-CI

## Unit Tests

