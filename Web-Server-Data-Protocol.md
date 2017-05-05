# Background

FRC 1736 has implemented a custom communication protocol using websockets & JSON to communicate data between a robot and a client. In addition to serving a webpage which can utilize this communication protocol and display information (needing only a web browser), the protocol can be used by other applications (such as an andriod app) to communicate with and manipulate the robot.

There are multiple websockets available, depending on what sort of interaction the user wishes to have with the robot.

# Driver View

## Overview

The driver view is intended to send a handful of key information pieces to the drivers at a high-frequency update rate. The types of data exchanged are targeted at different physical displays desired. These types include...

### Dial
A dial is a numeric display. It is designed to provide a graphical representation of a numeric quantity, with visual indication if the value is low, high, acceptable, or unacceptable. A name and unit will be provided to label the graphical display. In addition to the actual value of the data at present, the dial will have properties for:

 - Minimum value (lower end of the scale)
 - Maximum value (upper end of the scale)
 - Minimum acceptable (lower end of the green portion of the scale)
 - Maximum acceptable (upper end of the red portion of the scale)

The purpose for the acceptable (green/red) range is to indicate to a reader at a glance whether the value is in a good range or not. Reading the actual number is useful, but takes time. Ideally, the user should be able to simply evaluate "is the dial pointed at green or not" much faster than reading and interpreting a number.

### Boolean
A boolean is a display which can be either ON or OFF. This is like an LED indicator. It is bright to indicate active, or dim to indicate inactive. The color is fixed at red, green, or yellow. Lights should stay off for normal operation. 

### String

### Webcam

## Connecting

## Types of Messages

# State View

## Overview

## Connecting

## Types of Messages

# Calibration View

## Overview

## Connecting

## Types of Messages