# System Documentation
LenOS is an object-oriented system, intended for emotional regulation, personal improvement, and recreation. The primary component, the LenOS Cybernetic System (LCS) consists of multiple DT xNT biocompatible NFC chips, communicable via 13.56MHz ISO14443A and NFC Type 2, physically separate from the endocrine and nervous systems but interfacing with the psyche through a sympathetic link induced via hypnotic conditioning

***

**Chips are split into three banks:**   
- INTERFACE- one chip located at LP0, intended for short-term augmentation and the running of Terminal commands.  
- SYSTEM- one chip located at RP0, used for long-term modification and eventual integration of behavioral modifications into the overall psyche.  
- MEMORY- multiple chips located in the left forearm, utilized for storage of links, important information, and text registers. Not currently implemented.  

***

**LenOS utilizes two filetypes to affect the mind:**  
- .trm files are temporary commands from the terminal, cleared upon each next write. Largely implemented as embedded triggers. .trm files follow the following format: `USER@LenOS:~$ [COMMAND] [ARGUMENTS]`
- .len files are the primary vector for emotional, behavioral, and headspace changes. Implemented in a more generalized form, with individual conditioning used as necessary. All .len files follow the following format: all necessary mixins, a type import, and the wrapper, which begins with a name identifier.  
Example file:
```
mixin LenOS-DEVICE
import.LenOS:Example
{
nameIdentifier:example
BODY
}
```


***

## **There are three types of .len files**

**Program** files are utilized by the SYSTEM implant for long-term modification and improvement, and over a period of approximately three months are integrated into the overall psyche. Program files can utilize two specialized mixins: `LenOS-CONSCIOUS` and `LenOS-UNCONSCIOUS` to affect the conscious and unconscious mind's decision making respectively.  
Example:
```
mixin LenOS-SYSTEM
mixin LenOS-[mind]
import.LenOS:Program
{
ProgramName:[NAME]
BODY
}
```

**Package** files are used by the INTERFACE implant for more extreme short-term modifications, such as forcing completion of a specified task, playing a character, or implementing temporary restrictions.  
Example:
```
mixin LenOS-INTERFACE
import.LenOS:Package
{
PackageName:[NAME]
BODY
}
```


**Headspace** files modify the current headspace/emotional state and follow a strict format. They are exclusively used on the INTERFACE device, and are always the first file in the registry. Files can be inputted either manually or via the Headspace Manager.\
Example:
```
mixin LenOS-INTERFACE
import.LenOS:Headspace
{
Headspace:[EXAMPLE]
Traits:[trait1],[trait2],[trait3]
Modifier:(modifier)
}
```

***

