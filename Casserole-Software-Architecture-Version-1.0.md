# Introduction

Like anything, good software requires forethought and thorough design to robust and extensible. Well-architected software is easy to understand and maintain. Poorly architected software leaves the developer questioning every change, and whether it broke something else. Object oriented programming helps enforce many good architectural paradigms, but the needs of a real-time system enforce more constraints.

The driving constraints for software in FRC robotics:
  - Accessing hardware devices is costly. It takes lots of time, robbing the processor of crucial cycles to get other things done. Care must be taken to access hardware no more often than necessary.
    - Solution: Memory is abundant. Access the hardware device once, store results in memory. 
  - Subsystems which are tied together must clearly define their interfaces
    - Getters and setters are a partial solution for internal variables, but some values are truly shared between modules. Since the robot is one physical device, keeping all common state variables in a common spot helps facilitate interactions between modules. 
   - Solution: common class for all task-global states. Subsystems communicate through these global states alone, rather than directly with each other.

With these constraints in mind, we present the Casserole Software Architecture, version 1.0. 

# Components

Just like a delicious baked casserole, There are many parts to the software architecture. These parts (again, much like a casserole) are layered and inter-related.

## Physical Robot

This is all the mechanical systems, electrical systems, nuts, bolts, hopes, and dreams of those folks who have to wear safety glasses all the time. The actual robot. The thing people see. The thing the software must control. 

## Driver Station PC

The user interface must all be done through the driver station PC. The required FRC driver station performs all safety-crucial communications with the robot via this device. Additionally, the PC's web browser can be used to access the web server interface to the robot. Ultimately, this is where all human commands enter the software stack, and where all knowledge of the robot's behavior can be routed back so the humans may observe it.

## RoboRIO and friends

Immediately controlling the robot hardware is the RoboRIO. This programmable electrical equipment is the mechanism which allows the software to actually run, and control physical devices. 

The FRC libraries, in conjunction with Casserole customization, allow software to be loaded from the development environment onto the RoboRIO.

Additionally, devices such as webcams or coprocessors also fall into this category. They can have configurations applied to them, and communicate back with either the rest of the software, or the robot.

## WPI Lib

## RobotIO()

## Casserole Drivers

## TaskState()

## Subsystems

## CasseroleWebserver()

## CasseroleConfig()


# Architectural Stackup

![CSC](http://i.imgur.com/9x3lDm6.png)