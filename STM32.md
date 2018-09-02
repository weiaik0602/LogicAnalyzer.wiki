For this project, I've created some kind of protocol to ease the communication between the python and the STM32 board.
# AP
|Type|APTime|Data(s)|

This is the message type of STM32 will send to python for the AP
## Type
The type is a code that defined by me for the verification purpose
The type for sending AP to python is 0xB
## APTime
APTime is the number of counter passed every n interval time.
n is the user input AP sampling time. Example: user inputs 25 to the python, python will send the 25 to STM32, after multiply it with 10, it knows that the interval is 250ms. This means that for every 250ms, the STM32 will increment the APTime counter.
## Data(s)
Data(s) are all the AP data that the STM32 updated.
Example: AP 0,3,6 are chosen, the data will contain all the data inside AP 0,3,6
|Type|APTime|Data AP6|Data AP3|Data AP0|