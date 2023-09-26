# LEDIS (LED Instruction Set)
LEDIS is an Set of Defined Instructions to Modify the Color of a LED, a row of LEDs or a matrix of LEDs. This Instructions can be saved in a Textfile and can be read out to modify the LEDs or can just be used as an command like input.

## File Structure
The file is an Textfile(.txt).
### Setup 
At the Start of the File there can be [Setup Instructions](https://github.com/4Source/LedDriver/wiki/LED-Instruction-Set-(LEDIS)#setup-1). They specify how the interpret should act for the file. Also they can be overwritten after the Setup was read in.  
### Instructions
Then there are the list of Instructions.

## Instructions
### Setup
All the Setup Instructions are **optional** if they are not set the default behavior would be used.

***

#### Time per Tick (TPT)
**TPT** _time (uint32_t)_

Is the time how long a tick should lasts in ms. If the processor isn't fast enough the speed of the processor clamps the speed. If _time_ is 0 the changes get applied as fast the processor can.

_Default_ 0 

***

#### Display mode (DPM)
**DPM** _mode (uint8_t)_ 

Is the mode how the LEDs should be changed.

mode | name | Description
-----|------|------------
0 | static | Displays only one frame. (_Default_)
1 | loop | **Loops** throw all the frames with [TPT](https://github.com/4Source/LedDriver/wiki/LED-Instruction-Set-(LEDIS)#time-per-tick-tpt) or as fast as possible if not set and restart if at the end.
2 | once | Goes **once** throw all the frames with [TPT](https://github.com/4Source/LedDriver/wiki/LED-Instruction-Set-(LEDIS)#time-per-tick-tpt) or as fast as possible if not set.

***

#### LED Color Type (LCT)
**LCT** _type (uint8_t)_

Is the type of the color values in this file.
type | name | Desciption
-----|------|-----------
0 | RGB | Red Green Blue (_Default_)
1 | RGBW | Red Green Blue White
2 | CCT | Correlated Color Temperature

***

#### Number of LEDs (NOL) 
**NOL** _number (uint16_t)_ 

Is the number of LEDs this files was created for or is recommended for use.

_Default_ NULL

***

#### Highest number of LEDs (HNL) 
**HNL** _number (uint16_t)_ 

Is the maximum number of LEDs this file is recommended for.

_Default_ NULL

***

#### Lowest number of LEDs (LNL) 
**LNL** _number (uint16_t)_ 

Is the minimum number of LEDs this file is recommended for.

_Default_ NULL

### Modification
Here are the Instructions how the LEDs should be changed.

***

#### Set Color Value (SCV)
**SCV** _red (uint8_t)_ _green (uint8_t)_ _blue (uint8_t)_

Set the color value of the LED whats next in the Line. Depends on the [LCT](https://github.com/4Source/LedDriver/wiki/LED-Instruction-Set-(LEDIS)#led-color-type-lct) how the values get interpreted and how many are expected to find. If less values received then expected the values get read in and the last missing ones will be published with _Default_ 0. 

***

#### Set Color Line (SCL)
**SCL** _red (uint8_t)_ _green (uint8_t)_ _blue (uint8_t)_ _from (uint16_t)_ _to (uint16_t)_

Set the color value of the LEDs _from_ _to_. Depends on the [LCT](https://github.com/4Source/LedDriver/wiki/LED-Instruction-Set-(LEDIS)#led-color-type-lct) how the values get interpreted and how many are expected to find. If less values received then expected the values get read in and the last missing ones will be published with _Default_ 0. At _from_ 0 means that the line starts at LED[0] (first LED). At _to_ 0 means that all LEDs left get this value.