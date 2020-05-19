## New to FTC?
**This wiki assumes you have at least a basic understanding on the FTC control system.**
If you are new, please check out the official FTC Github wiki before continuing here.
The wiki for the Skystone season can be found [here.](https://github.com/FIRST-Tech-Challenge/SkyStone/wiki)

## 12737's Software System
Mokey's code base is organized similar to that of our FRC robots. This has multiple benefits in terms of readability of code and adaptability to new robot components and functions. See below for a brief overview of each of Mokey's software components and links to each their files and wiki pages.
    
### The Robot and Constants Classes [(file)](https://github.com/NicholsSchool/2020-ftc-mokey-2/blob/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/Robot.java) [[wiki page]](https://github.com/NicholsSchool/2020-ftc-mokey-2/wiki/Robot-and-Constants)
- At the center of Mokey's code is the Robot class. The Robot class is the "glue" that holds together the individual parts of Mokey's code. It contains references to each of Mokey's subsystems, allowing the communication between them and the current OpMode running on the robot. Along with the Robot class is the Constants class. The Constants class provides a place to store constant values that are referenced elsewhere in code. Since all constant values are stored in this central location, they are easily accessible should they need to be changed quickly later on.
    
### Subsystems [(folder)](https://github.com/NicholsSchool/2020-ftc-mokey-2/tree/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems) [[wiki page]](https://github.com/NicholsSchool/2020-ftc-mokey-2/wiki/Subsystems)
- A subsystem is an individual, complete component on the robot that serves a specific purpose, akin to the organs in a person's body. The subsystems that Mokey has are the Drive Train, Winch, Intake, and Dispenser. Each subsystem is implemented in code as its own class. For organization, all of Mokey's subsystem classes are placed in the "subsystems" package.

### Sensors and Util [(folder)](https://github.com/NicholsSchool/2020-ftc-mokey-2/tree/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/sensors) [[wiki page]](https://github.com/NicholsSchool/2020-ftc-mokey-2/wiki/Sensors-and-Util)
- Sensors and sensor functionality that are not provided by FTC SDK are implemented as their own classes in the "sensors" package. Mokey has an abstraction of both its inertial measurement unit and vision processing system as sensor classes to allow for easy use elsewhere in code. Custom miscellaneous functionality are implemented as utility classes in the "util" folder. Mokey has a custom motion profiling utility class and an enum for defining the position of Skystones during the autonomous period. *Note that most of the sensor and util classes are fairly complex and should only be tackled by seasoned programmers.
    
### TeleOp [(file)](https://github.com/NicholsSchool/2020-ftc-mokey-2/blob/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/opmodes/DriveTeleOp.java) [[wiki page]](https://github.com/NicholsSchool/2020-ftc-mokey-2/wiki/TeleOp)
- Mokey's TeleOp functionality is controlled solely by the DriveTeleOp class. The class is located in the "opmodes" package. OpModes are classes that have predefined methods that execute during specific periods of the match and control the physical movement of the robot by calling the methods of other subsystems. Each OpMode begins with an initialization of an instance of the Robot class. In DriveTeleOp's main loop, it continuously takes driver input from both controllers and executes method calls from other subsystems based on which buttons are pressed.

### Autonomous [(folder)](https://github.com/NicholsSchool/2020-ftc-mokey-2/tree/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/opmodes) [[wiki page]](https://github.com/NicholsSchool/2020-ftc-mokey-2/wiki/Autonomous)
- 