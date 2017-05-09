The following is notes from two mentors' attempt at organizing the ballooning piece of code that makes up Casseroles' common year-to-year utilities. It has not yet been implemented.

# Introduction

Like anything, good software requires forethought and thorough design to robust and extensible. Well-architected software is easy to understand and maintain. Poorly architected software leaves the developer questioning every change, and whether it broke something else. Object oriented programming helps enforce many good architectural paradigms, but the needs of a real-time system enforce more constraints.

The driving constraints for software in FRC robotics:
  - Accessing hardware devices is costly. It takes lots of time, robbing the processor of crucial cycles to get other things done. Care must be taken to access hardware no more often than necessary.
    - Solution: Memory is abundant. Access the hardware device once, store results in memory. 
  - Subsystems which are tied together must clearly define their interfaces
    - Getters and setters are a partial solution for internal variables, but some values are truly shared between modules. Since the robot is one physical device, keeping as many common state variables as possible in a common spot helps facilitate interactions between modules. 
   - Solution: common class for all task-global states. Subsystems can have some of their own state, but things which are truly global go into the global state class. Limiting interdependence between subsystem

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

The software running immediately on the RoboRIO is WPI Lib - these are the libraries (maintained by Worcester Polytechnic Institute), plus the operating system & firmware, which abstract the inner workings of the roboRIO to useful functions. These functions still reference hardware IO devices (SPI Ports, I2C Ports, PWM output Ports, Digital Inputs, etc). Using these functions, we can control individual hardware devices or learn things about the inputs to the robot (sensors, driver inputs, or otherwise)

## RobotIO()

This is the first robot software layer that Robot Casserole fully defines. RobotIO{} is the class which translates information about the robot hardware into meaningful state variables.

For example, if someone tells you, "Pin 3 is high!" you will likely be left saying "That's nice. What is hooked into pin 3? What does a high value on pin 3 mean? Why should I care? Where is the edible casserole?" All of which are very valid questions. 

WPI Lib knows what pin 3 is. It can tell you if it is high or low. It does not know what the physical robot looks like, though. It cannot tell you what is plugged into pin 3. It cannot tell you high on pin 3 means.

RobotIO's job is to translate "Pin 3 is high!" into something more meaningful to the robot software designer. A more meaningful variable is something like:

    public bool arm_upper_limit_switch_depressed = true;

This variable is a proper "State" variable. It describes the state of some part of the robot. The translation between pin value and state is likely trivial, but even the simple rename will help greatly in the next layer of the software stack.

### Required methods

    public void init();

Init must initalize all hardware devices which will be read or written to. Limit switches, motor controllers, whatever it is. Init is where all the at-boot setup must occur.

    public void get_inputs();

The get_inputs method will query all hardware devices _as quickly as possible_ and assign proper values to global state variables based on those hardware device values. This might mean inverting some inputs, scaling some analog values into engineering units (ex: psi), or whatever. 

    public void set_outputs();

The set_outputs method will take present values in the task-global state class, and assign values to hardware devices (motor controllers, solenoids, etc) depending on the global state values. Again, some conversion might be entailed too, but the idea is you take physically meaningful state values and do the "dirty work" of converting them to outputs which are meaningful to the actual hardware devices.

## Casserole Drivers

These are helper converters, most likely libraries part of CasseroleLib. They simplify the transactions of meaningful values from some devices, such as LED strings, digital gyroscopes, etc. They often use special embedded hardware data buses, such as I2C or SPI. 

## TaskState()

The task state class is the task-global holding class for values which represent some physical condition of the robot. Although physical states may be thought of as belonging to some component of the robot, from a software perspective, they may be shared between many subsystems. This is not just because different subsystems on the robot interact physically, it is also because logging, data reporting, calibration, and other software mechanisms presume these values will be available. Keeping them in a central spot is a clear way of indicating what is available for interfacing between subsystems, and what is clearly internal to a subsystem.

TaskState will have an init() method to allocate memory, a reset() method to return states to a known initial value, and lots of public constants.

## Subsystems

A software subsystem will roughly correlate to a physical subsystem on the robot (think drivetrain, or shooter, or intake, or whatever).

### Required Methods

    public void init();

The init method will be called at boot time. It will mostly be for allocating memory. Anything which should be done exactly once (when the robot boots) should be done here.

    public void reset();

The reset method restores internal state to a known set of values. For a gyro, this might reset the angle back to 0. In any case, this method will be called during teleop_init() or autonomous_init(), right before periodic code starts running. This is the opportunity to bring the subsystem back to a known state before actually running the controls associated with it.

    public void update();

This method is designed to transform the internal state of the subsystem (and the global state of the robot) appropriately for the present control loop. It must not block (loop and prevent other subsystems from running). No hardware IO access should be done at this time - only states should be updated.

There may be multiple update functions available for a given subsystem, depending on what it needs to do. Subsystems should minimize nested update() calls to other subsystems - the goal here is to make the subsystems as independent as possible.

### Parts

Aside from the main logic, each subsystem maintains its own set of configurations and state. 

The tunable config values associated with each subsystem should be specific to that subsystem only. Subsystems cannot utilize tune values from other subsystems. Any tune value which is shared should be placed in the global config class.

Similarly with the state section, each subsystem may define some common state for things associated with that subsystem. Care should be taken to limit the inter-dependence of subsystems. This enables portability. However, in many situations, having subsystems directly depend on each other is preferable.

## CasseroleWebserver()

The webserver class is a special subsystem which directly communicates with the host PC to generate a webpage. On this webpage is displayed information about the internal state of the software. Additionally, configuration values can be altered.

## CasseroleConfig()


# Architectural Stackup

![CSC](http://i.imgur.com/I5W7kwc.png)

# Managing multiple rates

## 2 Tasks depend on the same hardware input device

## Task depends on input from other task