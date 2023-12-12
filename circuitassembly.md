
# Assembling the Circuitry

Connecting to WIFI and making calls to the internet for time, date, temperature, humidity, runs from code in the Raspberry Pi Pico W on the main controlling PCB module.

The 5v power and commands sent across UART 0 are wired from the main controller module to each digit module.

Each digit has a separate PCB module with a Raspberry Pi Pico.  It is the reponsibility of the digit module to display commands from the main controller module for time, date, temperature and humidity.  For example, for the time 7:27, digit 2 is responsible for displaying the "2".

This section describes how to assemble the main controller and digit modules.

## Prepare the Four Digit PCB's

Below are the digrams of the front and back of the digit module. The Gerber file to the digit pcb is located under the pcb directory at https://github.com/gobbyo/clock/blob/main/pcb/digit/Gerber_PCB_Clock%20Digit.zip.

![digitpcbfront]
*Figure. Front or top side of the digit PCB.*

![digitpcbback]
*Figure. Back or bottom side of the digit PCB.*

There are a lot of through holes on the PCB.  Many of the through holes are Dupont connector pins. All Dupont connector pins are soldered on the BACK with the pins facing up in the FRONT. The table below lists the through holes that need Dupont connector pins.

| Item  |2 wire Female Dupont Connector |3 wire Female Dupont Connector  |Dupont  Connector Pins on PCB |
|---------|---------|---------|---------|
|Servo S1A-S7G |     0    |    7     |    21     |
|LED (LED1-7)  |    7     |     0    |    14     |
|UART 0        |     2    |     0    |    4     |
|Input Voltage |     1    |    0     |     2    |
|*total*      |    10    |   7      |     41    |

Segments for each digit have a corresponding SG90 servo, S1A through S7G, that mechanically extends and retracts the segment. The servos are mounted onto the back of the display following the segment assembly instructions. A 3-wire Dupont connector from the servo is connected to the correponding set of pins on the top (or front) of the PCB for S1A through S7G.

Inside each segment are two LEDs. DO NOT solder the LEDs directly to the PCB as the LEDs are mounted behind each segment with a Dupont 2 wire connector to the module.

2N2222 bipolar transistors Q1-Q7 are soldered directly onto the PCB and needed to switch on the power to each servo just prior to extending or retracting the segment. The power to the servo is turned off after it extends or retracts its segment. This is needed to prevent the servo from prematurely wearing out by moving slightly back and forth while in a resting state.

Digit circuit
![digitcircuit]

## Prepare the Controller Circuit

Below are the digrams of the front and back of the main controller module. The Gerber file to the main controller pcb is located under the pcb directory at https://github.com/gobbyo/clock/blob/main/pcb/digit/Gerber_PCB_Clock Digit.zip

![controllerpcbfront]


| Item  |2 wire Female Dupont Connector |3 wire Female Dupont Connector  |Dupont  Connector Pins on PCB |
|---------|---------|---------|---------|
|Top & LWR servo, DHT11 sensor |     0    |    3     |    9     |
|LED (LED_A & B)  |    2     |     0    |    4     |
|UART 0        |     2    |     0    |    4     |
|5v input rail |    0    |    0     |     12    |
|*total*      |    4    |   3      |     29    |

![controllerpcbback]

![controllercircuit]

<!--images-->

[digitcircuit]: media/digitcircuit.png
[digitpcbfront]: media/digitpcbfront.png
[digitpcbback]: media/digitpcbback.png
[controllercircuit]: media/controllercircuit.png
[controllerpcbfront]: media/controllerpcbfront.png
[controllerpcbback]: media/controllerpcbback.png