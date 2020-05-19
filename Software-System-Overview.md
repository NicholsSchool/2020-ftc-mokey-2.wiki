## New to FTC?
**This wiki assumes you have at least a basic understanding on the FTC control system.**
If you are new, please check out the official FTC Github wiki before continuing here.
The wiki for the Skystone season can be found [here.](https://github.com/FIRST-Tech-Challenge/SkyStone/wiki)

## 12737's Software System
Mokey's code base is organized similar to that of our FRC robots. This has multiple benefits in terms of readability of code and adaptability to new robot components and functions. See below for a brief overview of each of Mokey's software components and links to each their files and wiki pages.
    
### The Robot and Constants Classes [(file)](https://github.com/NicholsSchool/2020-ftc-mokey-2/blob/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/Robot.java) [[wiki page]](https://github.com/NicholsSchool/2020-ftc-mokey-2/wiki/Robot-and-Constants)
- At the center of Mokey's code is the Robot class. The Robot class is the "glue" that holds together the individual parts of Mokey's code. It contains references to each of Mokey's subsystems, allowing the communication between them and the current OpMode running on the robot. Along with the Robot class is the Constants class. The Constants class provides a place to store constant values that are referenced elsewhere in code. Since all constant values are stored in this central location, they are easily accessible should they need to be changed quickly later on.
    
### Subsystems [(folder)](https://github.com/NicholsSchool/2020-ftc-mokey-2/tree/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems) [[wiki page]](https://github.com/NicholsSchool/2020-ftc-mokey-2/wiki/Subsystems)
- A subsystem is an individual, complete component on the robot that serves a specific purpose, akin to the organs in a person's body. The subsystems that Mokey has are the Drive Train, Winch, Intake, and Dispenser. For organization, all of Mokey's subsystem classes are placed in the "subsystems" package.