# Vizio Open Source
Here you can find source code for Vizio devices, organized by chipset and firmware version.
You'll need to find the chipset and firmware version for the device you want the software
for.

## Repository Naming
The repositories have names like "5695s\_FUR7.2\_OpenSourceSoftware." The first part, in 
this case "5695s," is the chipset. The second part, "FUR7.2," is the firmware version.

## Finding the Chipset and Firmware For Your Device
To find the your device's firmware version, enter its menu and select "All Settings", then
"System", then "TV Information". You'll see a "Firmware" field, with a value like, for example, 
"86.900.61.1-1". The first number is a chipset identifier, the second is the firmware version,
rendered as an integer. For example, a FUR7.2 release would be displayed as "720," or a 9.0 
release would be displayed as "900." To map the chipset number to an alphanumeric model number
like the repositories have, consult the table below.

## Map of Chipset Identifiers to Names
| Chipset ID  | Chipset Name |
| ----------- | ------------ |
| 1           | 5691         |
| 2           | 5597         |
| 3           | 5583         |
| 4           | 5581         |
| 5           | 5695         |
| 8           | 5695s        |
| 86          | 5586         |
| 862         | 5586F        |
| 90          | NT72690      |
| 93          | 5693         |

Note: The 5586 chipset is sometimes also referred to as 5586L.

## Examples
- The repository for firmware version "86.900.61.1-1" would be named "5586\_FUR9.0\_OpenSourceSoftware"
- The repository for firmware version "862.900.61.1-6" would be named "5586F\_FUR9.0\_OpenSourceSoftware"
- The repository for firmware version "90.711.16.1-2" would be named "NT72690\_FUR7.1.1\_OpenSourceSoftware"

For the individual components and notices, you can find those in the TV menu by selecting "All Settings,"
"Admin & Privacy," then "License List."
You can find build instructions in the links for each of the respective source code downloads, below.
