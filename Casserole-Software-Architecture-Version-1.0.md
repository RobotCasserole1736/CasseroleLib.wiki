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

## Driver Station PC

## RoboRIO and friends

## WPI Lib

## RobotIO()

## Casserole Drivers

## TaskState()

## Subsystems

## CasseroleWebserver()

## CasseroleConfig()


# Architectural Stackup

![CSC](http://i.imgur.com/9x3lDm6.png)