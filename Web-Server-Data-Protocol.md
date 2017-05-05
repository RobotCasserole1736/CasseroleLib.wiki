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
A boolean is a display which can be either ON or OFF. This is like an LED indicator. It is bright to indicate active, or dim to indicate inactive. The color is fixed at red, green, or yellow. Lights should stay off for normal operation. The color indicates the severity of the condition indicated:

 - Green - Good/Acceptable but non-default state
 - Yellow - Problem condition which will probably resolve itself soon.
 - Red - Problem condition which will not resolve itself soon.

Problem conditions are generally any condition which limits robot performance. This includes a drivetrain speed limiter, low system pressure, a shooter wheel speed which is transitioning from off to on, etc.

The boolean display provides configurations for color, and a text string to label the indicator.

### String

The string display is a general purpose display to show any information which can be represented with a short string of text. This could include robot operational state, autonomous mode name, battery voltage (as a decimal), etc.

The string display has configuration only for the name of the display.

### Webcam

A webcam display is an indication to the user that a useful mjpg stream is being produced from the robot. It should be displayed to the user.

Our webcam display object provides configurations for the following

 - Address - what web address the user should expect an mjpg stream at
 - Rotation - how many degrees of rotation the user should apply to the image before displaying it to the user.
 - Crosshair location - a x/y position to draw a crosshair overlay on the image at. This is useful for alignment of the robot with a static target.

Additionally, the robot may send updates to the crosshair location on the image. This allows the robot to indicate how it is tracking a moving target (presumably via vision processing, or similar).

## Connecting

The driver view message stream is available at
    
    ws://roboRIO-1736-FRC.local:5805/driverviewstream


## Types of Messages


# State View

## Overview

## Connecting

The driver view message stream is available at
    
    ws://roboRIO-1736-FRC.local:5805/statestream

## Types of Messages


# Calibration View

## Overview

## Connecting

The driver view message stream is available at
    
    ws://roboRIO-1736-FRC.local:5805/calstream

## Types of Messages