# Overview

The Trenz Electronic TEI0010 AnalogMax is a low-cost small-sized FPGA module integrating an Intel® MAX® 10 FPGA SoC, 8 MByte serial memory for configuration and operation, and 8 MByte SDRAM. The board is equipped with several sensors for analog values like a 3-axis accelerometer, temperature sensor, smoke detector, and an 8-channel 12bit ADC/DAC.

Refer to http://trenz.org/analogmax-info for the current online version of this manual and other available documentation.

### Key Features

* Intel® MAX® 10 10M08 FPGA SoC
* 8 MByte SDRAM
* 8 MByte QSPI Flash memory
* Onboard oscillator with 3 selectable frequencies
* Analog Devices ADXL362 MEMS 3-axis accelerometer
* Analog Devices ADT7320 temperature sensor
* Analog Devices ADPD188BI smoke detector
* Analog Devices AD5592R ADC/DAC
* JTAG and UART over Micro USB2 connector
* 1x6 pin header for JTAG access to FPGA SoC
* 1x PMOD header providing 8 I/O
* 2x 14-pin headers (2,54 mm pitch) providing I/O with 7 analog inputs as an alternative function
* 1x 3-pin header providing 2 analog inputs or 1 digital I/O
* 8x user LEDs
* 1x user push button
* 5.0V single power supply with on-board voltage regulators
* Size: 61.5 x 25 mm

### Block Diagram

![](https://github.com/Prasad192806/My-Practice01/blob/main/Vital%20Signs%20Monitoring%20Patch.webp)

### Main Components

![](https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/Image1.jpg)

1. Intel® MAX® 10 10M08 FPGA SoC, U1
1. 8 Mbyte SDRAM 166MHz, U2
1. LT LTC1799 oscillator, U10
1. Analog Devices ADXL362BCCZ MEMS 3-axis accelerometer, U11
1. Analog Devices ADT7320UCPZ temperature sensor, U8
1. Analog Devices ADPD188BI smoke detector, U14
1. Winbond W74M64FV QSPI Flash memory, U5
1. Analog Devices AD5592RBCPZ ADC/DAC, U12
1. 12.0000 MHz MEMS oscillator, U7
1. FTDI USB2 to JTAG/UART adapter, U3
1. Push button (reset), S1
1. Micro USB2 B socket (receptacle), J9
1. Configuration EEPROM for FTDI chip, U9
1. Push button (user), S2
1. 8x red user LEDs, D2 ... D9
1. Red LED (Conf. DONE), D10
1. Green LED (indicating 3.3V supply voltage), D1
1. 3-pin header (2.54mm pitch), J3
1. 1x14 pin header (2.54mm pitch), J1
1. 1x6 pin header (2.54mm pitch), J4
1. 1x14 pin header (2.54mm pitch), J2
1. 2x6 Pmod connector, J6

### Initial Delivery State

Storage device name     |   Content     |   Notes
  --------------------  | ------------- | ----------------
Quad SPI Flash, U5      |   Empty       | -
FTDI chip configuration EEPROM, U9  | Programmed   | Arrow Blaster identification

**Table: Initial delivery state of programmable devices on the module**
	
### Control Signals

To get started with the TEI0010 board, some basic signals are essential and are described in the following table:

Control Signal   |  <p>Switch /<br> Button /<br> LED / Pin</p>   | <p>Signal<br> Schematic<br> Names</p>  | Connected to  | Functionality  | Notes
 --------------	 | ---------------------------    | ---------------------   | ------------- | -------------- | ---------
MAX10 FPGA U1 JTAGEN | header J4, pin 2           |  JTAGEN                 | <p> MAX10 FPGA<br> U1, bank 1B,<br> pin E5</p> | <p>high or floating:<br> MAX 10 JTAG enabled,<br> low: MAX 10 JTAG <br>disabled</p> | <p>switch the JTAG pins to user<br> I/O if pin is driven low</p>
MAX10 FPGA U1 Reset  | header J2, pin 10          |  RESET                  | <p>MAX10 FPGA<br> U1, bank 8, pin<br> E7</p>   | low active reset line  | <p>also connected to Reset<br> push button S1</p> 
Supply voltage indicator  | Green LED D1          | 3.3V                    | <p>DC-DC<br> converter U4</p>  | <p>indicating 3.3V<br> voltage level</p>  | <p>-</p>  
Configuration DONE indicator | Red LED D10	  | CONF_DONE	            | <p>MAX10 FPGA<br> U1, bank 8, pin<br> C5</p>  | <p>indicating FPGA <br>configuration<br> completed</p>  | <p>OFF: configuration<br> completed, ON: FPGA not <br>configured</p>
Reset Push button   | S1             |  RESET         | <p>MAX10 FPGA<br> U1, bank 8, pin<br> E7</p>  | <p>low active logic</p> | <p>-</p>
User Push button    | S2             |  USER_BTN      | <p>MAX10 FPGA<br> U1, bank 8, pin<br> E6</p>  | low active logic | available to user

**Table: Control Signals**

### Boot Process

The FPGA configuration for Intel® MAX® 10 FPGAs can be stored through JTAG interface (using a POF file) on the FPGA itself since the Intel® MAX® 10 FPGA offers non-volatile memory on-chip. The FPGA configuration is loaded from the MAX10 non-volatile CFM memory when the board is powered up.

To configure the FPGA directly, the JTAG interface can be used to configure the FPGA SRAM (using a SOF file), then the configuration is lost after power off.

# Signals, Interfaces, and Pins

### I/Os on Pin Headers and Connectors

I/O signals of the FPGA SoC's I/O banks connected to the board's pin headers and connectors:

<table>
    <thead>
        <tr>
            <th>Bank</th>
            <th><p>Connector<br> Designator</p></th>
            <th>I/O Signal Count</th>
            <th><p>Bank<br> Voltage</p></th>    
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=2>2</td>
            <td>J1</td>
            <td>4 I/O's</td>
            <td rowspan=2>3.3V</td>
            <td>-</td>
        </tr>
        <tr>
            <td>J6</td>
            <td>8 I/O's</td>
            <td>Pmod connector</td>
        </tr>
        <tr>
            <td rowspan=2>5</td>
            <td>J1</td>
            <td>2 I/O's</td>
            <td rowspan=2>3.3V</td>
            <td>-</td>
        </tr>
        <tr>
            <td>J2</td>
            <td>9 I/O's</td>
            <td>2 I/O's of bank 5 can be pulled-up to 3.3V (4K7 resistors)</td>
        </tr>
        <tr>
            <td rowspan=2>18</td>
            <td>J4</td>
            <td><p>JTAG interface and<br> 'JTAGEN' signal (5 I/O's)</p></td>
            <td rowspan=2>3.3V</td>
            <td><p>JTAG enable signal (JTAGEN) on pin J4-2, switch between<br> user I/O pins and JTAG pin functions</p></td>
        </tr>
        <tr>
            <td>J3</td>
            <td>1 I/O</td>
            <td>-</td>
        </tr>
    </tbody>
</table>

**Table: General overview of single-ended I/O's onboard headers**

### JTAG Interface

Primary JTAG access to the FPGA SoC device U1 is provided through Micro USB2 B connector J9. The JTAG interface is created by the FTDI FT2232H USB2 to JTAG/UART adapter IC U3.

Optionally 1x6 male pin header J4 can be fitted onboard for access to the JTAG interface between FTDI and FPGA. The pin assignment of header J4 is shown on the table below:

JTAG Signal   | Pin on Header J4   | Note  
 -----------  |  ----------------  | ----------
TMSTCK        |  3                 | -
TDI           |  5                 | -
TDO           |  4                 | -
TMS           |  6                 | -
JTAGEN        |  2                 | leave open for normal operation

**Table: Optional JTAG pin header**
   
### Micro-USB2 Connector

The Micro-USB2 connector J9 provides an interface to access the UART and JTAG functions via FTDI FT2232 chip. The use of this feature requires that a USB driver is installed on your host PC.

### FPGA I/O banks

The table below contains the signals and interfaces of the FPGA banks connected to pins and peripherals of the board:

<table>
    <thead>
        <tr>
            <th>Bank</th>
            <th>I/O <br>Count</th>
            <th>Connected to</th>    
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=5>2</td>
            <td>4</td>
            <td>1x14 Pin header, J1</td>
            <td>user GPIO's</td>
        </tr>
        <tr>
            <td>8</td>
            <td>Pmod connector, J6</td>
            <td>user GPIO's</td>
        </tr>
        <tr>
            <td>1</td>
            <td>clock oscillator, U7</td>
            <td>12.0000 MHz reference clock input</td>
        </tr>
        <tr>
            <td>1</td>
            <td>clock oscillator, U10</td>
            <td>reference clock input from optional oscillator U10</td>
        </tr>
        <tr>
            <td>1</td>
            <td>accelerometer IC, U11</td>
            <td>interrupt 1 line of Analog Devices MEMS accelerometer</td>
        </tr>
        <tr>
            <td rowspan=4>5</td>
            <td>9</td>
            <td>1x14 Pin header, J2</td>
            <td>2 I/O's (D11, D12) of bank 5 can be pulled-up to 3.3V (4K7 resistors) <br>with 1 I/O (D12_R) of same bank and 1 I/O (D11_R) of bank 
                6</td>
        </tr>
        <tr>
            <td>1</td>
            <td>accelerometer IC, U11</td>
            <td>interrupt 2 line of Analog Devices MEMS accelerometer</td>
        </tr>
        <tr>
            <td>1</td>
            <td>clock oscillator, U10</td>
            <td>control line to select adjustable oscillator output frequency</td>
        </tr>
        <tr>
            <td>1</td>
            <td>temperature sensor IC, U8</td>
            <td>interrupt line of temperature thresholds</td>
        </tr>
        <tr>
            <td>6</td>
            <td>18</td>
            <td>SDRAM, U2</td>
            <td>16bit SDRAM memory interface</td>
        </tr>
        <tr>
            <td rowspan=6>3</td>
            <td>22</td>
            <td>SDRAM, U2</td>
            <td>16bit SDRAM memory interface</td>
        </tr>
        <tr>
            <td>3</td>
            <td>SPI interface connected to IC<br> U8, U11, U12</td>
            <td>SPI interface (MISO, MOSI, MCLK) for temperature sensor U8, 3-axis <br> accelerometer U11 and ADC/DAC U12</td>
        </tr>
        <tr>
            <td>1</td>
            <td>temperature sensor IC, U8</td>
            <td>chip-select line for SPI interface</td>
        </tr>
        <tr>
            <td>1</td>
            <td>accelerometer IC, U11</td>
            <td>chip-select line for SPI interface</td>
        </tr>
        <tr>
            <td>1</td>
            <td>ADC/DAC IC , U12</td>
            <td>data input frame synchronization line of ACD/DAC IC (active low <br> control input)</td>
        </tr>
        <tr>
            <td>1</td>
            <td>temperature sensor IC, U8</td>
            <td>interrupt line of critical temperature</td>
        </tr>
         <tr>
            <td>1A</td>
            <td>8</td>
            <td>smoke detector IC, U14</td>
            <td>SPI, I²C interface and GPIO's of smoke detector IC U14</td>
        </tr>
        <tr>
            <td rowspan=2>1B</td>
            <td>1</td>
            <td>pin header J3</td>
            <td>1 x digital I/O</td>
        </tr>
        <tr>
            <td>5</td>
            <td>FTDI FT2232H IC U3 (4 JTAG <br> I/O's) and pin header J4 (5 <br> I/O's)</td>
            <td>4 I/O's JTAG interface and 1x 'JTAGEN' signal to switch the JTAG pins <br> to user I/O if drive this pin to GND</td>
        </tr>
        <tr>
            <td rowspan=6>8</td>
            <td>8</td>
            <td>LEDs D2 ... D9</td>
            <td>Red user LEDs</td>
        </tr>
        <tr>
            <td>6</td>
            <td>QSPI Flash memory, U5</td>
            <td>6 pins Quad SPI interface (2 pins have are shared function)</td>
        </tr>
        <tr>
            <td>6</td>
            <td>FTDI FT2232H JTAG/UART <br> adapter, U3</td>
            <td>6 pins configurable as GPIO or UART</td>
        </tr>
        <tr>
            <td>1</td>
            <td>Red LED, D10</td>
            <td>Configuration DONE Led (ON when configuration in progress, OFF <br> when configuration is done)</td>
        </tr>
        <tr>
            <td>1</td>
            <td>User button S2</td>
            <td>user configurable</td>
        </tr>
        <tr>
            <td>1</td>
            <td>Reset button S1 and pin J2-10</td>
            <td>low active reset line for FPGA reconfiguration</td>
        </tr>
    </tbody>
</table>

Table: General overview of single-ended FPGA bank I/O's

# Onboard Peripherals

### Serial Configuration Memory

On-board serial configuration memory (U5) is provided by Winbond W74M64FVSSIQ with 64 MBit (8 MByte) storage capacity. This non-volatile memory is used to store the initial FPGA configuration via the JTAG interface. The memory is connected to FPGA bank 1 via the SPI interface.

<table>
    <thead>
        <tr>
            <th>Serial Memory U5 <br> Pin</th>
            <th>Signal Schematic <br> Name</th>
            <th>Connected to</th>  
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Pin 1, CS</td>
            <td>F_CS</td>
            <td>FPGA bank 8, pin <br> B3</td>
            <td>chip select</td>
        </tr>
        <tr>
            <td>Pin 6, CLK</td>
            <td>F_CLK</td>
            <td>FPGA bank 8, pin <br> A3</td>
            <td>clock</td>
        </tr>
        <tr>
            <td>Pin 5, SI/IO0</td>
            <td>F_DI</td>
            <td>FPGA bank 8, pin <br> A2</td>
            <td>data in / out</td>
        </tr>
        <tr>
            <td>Pin 7, HOLD/IO3</td>
            <td>NSTATUS</td>
            <td>FPGA bank 8, pin <br> C4</td>
            <td>data in / out (configuration dual-purpose pin of <br> FPGA)</td>
        </tr>
        <tr>
            <td>Pin 3, WP/IO2</td>
            <td>DEVCLRN</td>
            <td>FPGA bank 8, pin <br> B9</td>
            <td>data in / out (configuration dual-purpose pin of <br> FPGA)</td>
        </tr>
        <tr>
            <td>Pin 2, SO/IO1</td>
            <td>F_DO</td>
            <td>FPGA bank 8, pin <br> B2</td>
            <td>data in / out</td>
        </tr>
    </tbody>
</table>

**Table: Quad SPI Flash memory interface**

## SDRAM

The FPGA module is equipped with a Winbond W9864G6JT 64 MBit (8 MByte) SDRAM chip U2 in standard configuration, variants with 256 Mbit (32 MByte) memory density are also available. The SDRAM chip is connected to the FPGA bank 3 and 6 via a 16-bit memory interface with 166MHz clock frequency and CL3 CAS latency.

<table>
    <thead>
        <tr>
            <th>SDRAM I/O Signals</th>
            <th>Signal Schematic Name</th>
            <th>Connected to</th>  
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Address inputs</td>
            <td>A0 ... A13</td>
            <td>bank 3</td>
            <td>-</td>
        </tr>
        <tr>
            <td>Bank address inputs</td>
            <td>BA0 / BA1</td>
            <td>bank 3</td>
            <td>-</td>
        </tr>
        <tr>
            <td>Data input/output</td>
            <td>DQ0 ... DQ15</td>
            <td>bank 6</td>
            <td>-</td>
        </tr>
        <tr>
            <td>Data mask</td>
            <td>DQM0 ... DQM1</td>
            <td>bank 6</td>
            <td>-</td>
        </tr>
        <tr>
            <td>Clock</td>
            <td>CLK</td>
            <td>bank 3</td>
            <td>-</td>
        </tr>
        <tr>
            <td rowspan=5>Control Signals</td>
            <td>CS</td>
            <td>bank 3</td>
            <td>Chip select</td>
        </tr>
        <tr>
            <td>CKE</td>
            <td>bank 3</td>
            <td>Clock enable</td>
        </tr>
        <tr>
            <td>RAS</td>
            <td>bank 3</td>
            <td>Row Address Strobe</td>
        </tr>
        <tr>
            <td>CAS</td>
            <td>bank 3</td>
            <td>Column Address Strobe</td>
        </tr>
        <tr>
            <td>WE</td>
            <td>bank 3</td>
            <td>Write Enable</td>
        </tr>
    </tbody>
</table> 

**Table: 16bit SDRAM memory interface**

### FTDI FT2232H Chip

The FTDI chip U3 converts signals from USB2 to a variety of standard serial and parallel interfaces. Refer to the FTDI datasheet to get information about the capacity of the FT2232H chip.

The configuration of the FTDI FT2232H chip is pre-programmed on the EEPROM U9.

Channel A of the FTDI chip is configured as JTAG interface (MPSSE) connected to bank 1B of MAX10 FPGA U1.

Channel B is routed via 6 I/O's to bank 8 of MAX10 FPGA U1 and are usable as UART, GPIO, SPI, or bit-banged I2C.

<table>
    <thead>
        <tr>
            <th>FTDI Chip U3 Pin</th>
            <th>Signal Schematic Name</th>
            <th>Connected to</th>  
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Pin 12, ADBUS0</td>
            <td>TCK</td>
            <td>FPGA bank 1B, pin G2</td>
            <td rowspan=4>JTAG interface</td>
        </tr>
        <tr>
            <td>Pin 13, ADBUS1</td>
            <td>TDI</td>
            <td>FPGA bank 1B, pin F5</td>
        </tr>
         <tr>
            <td>Pin 14, ADBUS2</td>
            <td>TDO</td>
            <td>FPGA bank 1B, pin F6</td>
        </tr>
        <tr>
            <td>Pin 15, ADBUS3</td>
            <td>TMS</td>
            <td>FPGA bank 1B, pin G1</td>
        </tr>
        <tr>
            <td>Pin 32, BDBUS0</td>
            <td>BDBUS0</td>
            <td>FPGA bank 8, pin A4</td>
            <td>User configurable</td>
        </tr>
        <tr>
            <td>Pin 33, BDBUS1</td>
            <td>BDBUS1</td>
            <td>FPGA bank 8, pin B4</td>
            <td>User configurable</td>
        </tr>
        <tr>
            <td>Pin 34, BDBUS2</td>
            <td>BDBUS2</td>
            <td>FPGA bank 8, pin B5</td>
            <td>User configurable</td>
        </tr>
        <tr>
            <td>Pin 35, BDBUS3</td>
            <td>BDBUS3</td>
            <td>FPGA bank 8, pin A6</td>
            <td>User configurable</td>
        </tr>
        <tr>
            <td>Pin 37, BDBUS4</td>
            <td>BDBUS4</td>
            <td>FPGA bank 8, pin B6</td>
            <td>User configurable</td>
        </tr>
        <tr>
            <td>Pin 38, BDBUS5</td>
            <td>BDBUS5</td>
            <td>FPGA bank 8, pin A7</td>
            <td>User configurable</td>
        </tr>
   </tbody>
<table>

**Table: FTDI chip interfaces and pins**

### ADC/DAC

The TEI0010 board is equipped with the Analog Devices AD5592R 8-channel, 12-bit ADC/DAC which provides eight I/O pins that can be independently configured as digital-to-analog converter (DAC) outputs, analog-to-digital converter (ADC) inputs, digital outputs, or digital inputs. The DAC has a sampling frequency up to 50MHz, while ADC and digital GPIO's can be operated at 20MHz.

The ADC/DAC chip has the following pin assignment with the FPGA and the board pin-headers, where its I/O pins are available:

<table>
    <thead>
        <tr>
            <th>ADC/DAC U12 pin</th>
            <th>Signal <br> Schematic <br> Name</th>
            <th>Connected <br> to</th>  
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Pin 2, I/O0</td>
            <td>AIN0</td>
            <td>header J1, <br> pin 2</td>
            <td rowspan=8>I/O pins configurable as DAC output, ADC input or digital GPIOs</td>
        </tr>
        <tr>
            <td>Pin 3, I/O1</td>
            <td>AIN1</td>
            <td>header J1, <br> pin 3</td>
        </tr>
        <tr>
            <td>Pin 4, I/O2</td>
            <td>AIN2</td>
            <td>header J1, <br> pin 4</td>
        </tr> 
        <tr>
            <td>Pin 5, I/O3</td>
            <td>AIN3</td>
            <td>header J1, <br> pin 5</td>
        </tr> 
        <tr>
            <td>Pin 8, I/O4</td>
            <td>AIN4</td>
            <td>header J1, <br> pin 6</td>
        </tr> 
        <tr>
            <td>Pin 9, I/O5</td>
            <td>AIN5</td>
            <td>header J1, <br> pin 7</td>
        </tr> 
        <tr>
            <td>Pin 10, I/O6</td>
            <td>AIN6</td>
            <td>header J1, <br> pin 8</td>
        </tr> 
        <tr>
            <td>Pin 11, I/O7</td>
            <td>AIN7</td>
            <td>header J3, <br> pin 1</td>
        </tr> 
        <tr>
            <td>Pin 6, VREF</td>
            <td>AREF</td>
            <td>header J1, <br> pin 1</td>
            <td>Analog I/O's reference voltage. <br> **Note:** Internal reference voltage of 2.5V is available on this pin when <br> enabled, else extern 
                analog reference voltage (range: 1V ... VDD) has to be <br> applied on this pin.</td>
        </tr>
        <tr>
            <td>Pin 15, <br> nRESET</td>
            <td>ADDA_RSTN</td>
            <td>FPGA bank <br> 8, pin D6</td>
            <td>IC active low reset pin</td>
        </tr>
        <tr>
            <td>Pin 16, nSYNC</td>
            <td>ADDA_SYNC</td>
            <td>FPGA bank <br> 3, pin J5</td>
            <td>Frame synchronization signal, data is transferred in on the falling edge of <br> the next 16 clock cycles.</td>
        </tr>
        <tr>
            <td>Pin 14, SCLK</td>
            <td>MCLK</td>
            <td>FPGA bank <br> 3, pin J7</td>
            <td>serial clock input</td>
        </tr>
        <tr>
            <td>Pin 13, SDI</td>
            <td>MOSI</td>
            <td>FPGA bank 3, <br> pin K5</td>
            <td>data input</td>
        </tr>
        <tr>
            <td>Pin 7, SDO</td>
            <td>MISO</td>
            <td>FPGA bank 3, pin J6</td>
            <td>data output</td>
        </tr>
   </tbody>
<table>

**Table: ADC/DAC interfaces and pins**

### 3-Axis MEMS Accelerometer

On the TEI0010 board, there is a 3-axis MEMS accelerometer present provided by Analog Devices ADXL362. This accelerometer with 12-bit internal ADC resolution offers many functions to detect motion and has also a temperature sensor integrated. It also has a FIFO buffer for storing output data. The sensor is connected to the FPGA through the SPI interface and two interrupt lines.

<table>
    <thead>
        <tr>
            <th>Accelerometer U11 Pin</th>
            <th>Signal Schematic Name</th>
            <th>Connected to</th>  
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Pin 11, INT1</td>
            <td>MEMS_INT1</td>
            <td>FPGA bank 2, pin L2</td>
            <td rowspan=2>Interrupt lines</td>
        </tr>
        <tr>
            <td>Pin 9, INT2</td>
            <td>MEMS_INT2</td>
            <td>FPGA bank 5, pin J9</td>
        </tr>
        <tr>
            <td>Pin 6, MOSI</td>
            <td>MOSI</td>
            <td>FPGA bank 3, pin K5</td>
            <td rowspan=4>SPI interface</td>
        </tr>
        <tr>
            <td>Pin 7, MISO</td>
            <td>MISO</td>
            <td>FPGA bank 3, pin J6</td>
        </tr>
        <tr>
            <td>Pin 8, nCS</td>
            <td>MEMS_CS</td>
            <td>FPGA bank 3, pin L5</td>
        </tr>
        <tr>
            <td>Pin 4, SCLK</td>
            <td>MCLK</td>
            <td>FPGA bank 3, pin J7</td>
        </tr>
   </tbody>
<table>

**Table: 3-axis accelerometer interfaces and pins**

### Smoke Detector

The TEI0010 board is equipped with the Analog Devices ADPD188BI optical module for smoke detection. The smoke detector IC has two digital GPIO's, I²C and SPI serial bus as the interface for the data output and as control and configuration interface. The smoke detector IC has an integrated 128-byte FIFO buffer for conversed analog values. The values of the internal 14-bit ADC are enhanced for more precision to 20 bits, on the 32-bit output register averaged ADC values with a precision of 27 bits are available. For configurable interrupts and timing signals etc., the smoke detector IC offers two GPIO's, which are routed to the FPGA.

<table>
    <thead>
        <tr>
            <th>Smoke Detector U14 pin</th>
            <th>Signal Schematic Name</th>
            <th>Connected to</th>  
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Pin 12, SCL</td>
            <td>IOM_SCL</td>
            <td>FPGA bank 1A, pin F1</td>
            <td rowspan=2>I²C interface</td>
        </tr>
        <tr>
            <td>Pin 13, SDA</td>
            <td>IOM_SDA</td>
            <td>FPGA bank 1A, pin E1</td>
        </tr>
        <tr>
            <td>Pin 18, SCLK</td>
            <td>ADP_SCK</td>
            <td>FPGA bank 1A, pin C2</td>
            <td rowspan=4>SPI interface</td>
        </tr>
        <tr>
            <td>Pin 17, MOSI</td>
            <td>ADP_MOSI</td>
            <td>FPGA bank 1A, pin C1</td>
        </tr>
        <tr>
            <td>Pin 16, MISO</td>
            <td>ADP_MISO</td>
            <td>FPGA bank 1A, pin E4</td>
        </tr>
         <tr>
            <td>Pin 19, CSB</td>
            <td>ADP_CS</td>
            <td>FPGA bank 1A, pin B1</td>
        </tr>
        <tr>
            <td>Pin 14, GPIO0</td>
            <td>IOM_GPIO0</td>
            <td>FPGA bank 1A, pin E3</td>
            <td rowspan=2>GPIO's</td>
        </tr>
        <tr>
            <td>Pin 15, GPIO1</td>
            <td>IOM_GPIO1</td>
            <td>FPGA bank 1A, pin D1</td>
        </tr>
   </tbody>
<table>

**Table: Smoke detector interfaces and pins**

### Temperature Sensor

The TEI0010 is equipped with the Analog Devices ADT7320 temperature sensor with an SPI interface. The temperature sensor offers a temperature value resolution of 16-bit and high accuracy in temperature measuring. The temperature sensor has two interrupt lines that are configurable to be triggered at a programmable under temperature/overtemperature or critical temperature value.

<table>
    <thead>
        <tr>
            <th>Temperature Sensor U8 pin</th>
            <th>Signal Schematic Name</th>
            <th>Connected to</th>  
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Pin 1, SCLK</td>
            <td>MCLK</td>
            <td>FPGA bank 3, pin J7</td>
            <td rowspan=4>SPI interface</td>
        </tr>
        <tr>
            <td>Pin 3, DIN</td>
            <td>MOSI</td>
            <td>FPGA bank 3, pin K5</td>
        </tr>
        <tr>
            <td>Pin 2, DOUT</td>
            <td>MISO</td>
            <td>FPGA bank 3, pin J6</td>
        </tr>
         <tr>
            <td>Pin 4, nCS</td>
            <td>TEMP_CS</td>
            <td>FPGA bank 3, pin L4</td>
        </tr>
        <tr>
            <td>Pin 9, INT</td>
            <td>TEMP_INT</td>
            <td>FPGA bank 5, pin L13</td>
            <td rowspan=2>Interrupt lines</td>
        </tr>
        <tr>
            <td>Pin 10, CT</td>
            <td>TEMP_CT</td>
            <td>FPGA bank 3, pin N12</td>
        </tr>
   </tbody>
<table>

**Table: Temperature sensor interfaces and pins**

### System Clock Oscillator

The FPGA SoC module has the following reference clocking signals provided by onboard oscillators:

<table>
    <thead>
        <tr>
            <th>Clock Source</th>
            <th>Schematic <br> Name</th>
            <th>Frequency</th>  
            <th>Clock Input <br> Destination</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Microchip MEMS <br> Oscillator <br> DSC6011ME2A, U7</td>
            <td>CLK12M</td>
            <td>12.0000MHz</td>
            <td>FTDI FT2232 U3, pin 3; <br> FPGA SoC bank 2, pin <br> H6</td>
            <td>-</td>
        </tr>
        <tr>
            <td>Adjustable Oscillator <br> LTC1799CS5, U10</td>
            <td>OSC_CLK</td>
            <td>8.33MHz / <br> 833.33KHz / <br> 83.33KHz</td>
            <td>FPGA SoC bank 2, pin <br> G5</td>
            <td>Frequency is set with signal <br> 'OSC_DIV', which is tied to FPGA <br> bank 5, pin H9. <br> Following settings are available: <br> FPGA 
                pin H9 ('OSC_DIV') open drain: <br> 8.33MHz <br> FPGA pin H9 ('OSC_DIV') floating: <br> 833.33KHz <br> FPGA pin H9 ('OSC_DIV') pulled to 
                3.3V: <br>83.33KHz</td>
        </tr>
   </tbody>
<table>

**Table: Clock sources overview**

### On-board LEDs

There are 10 LEDs fitted on the FPGA module board. The LEDs are user-configurable to indicate for example any system status.

LED   | Color   | Signal Schematic Name	| FPGA  | Notes
 ---- | ------- | --------------------- | ----- | -------
D1    | Green   | 3.3V   | -  | Indicating 3.3V board supply voltage
D2    | Red     | 'LED1' | bank 8, pin D8 | user
D3    | Red     | 'LED2' | bank 8, pin A8 | user
D4    | Red     | 'LED3' | bank 8, pin A9 | user
D5    | Red     | 'LED4' | bank 8, pin C9 | user
D6    | Red     | 'LED5' | bank 8, pin A10 | user
D7    | Red     | 'LED6' | bank 8, pin B10 | user
D8    | Red     | 'LED7' | bank 8, pin A11 | user
D9    | Red     | 'LED8' | bank 8, pin C10 | user
D10    | Red     | 'CONF_DONE'	 | bank 8, pin C5 | indication configuration is DONE when LED is off

**Table: LEDs of the module**

### Push Buttons

The FPGA module is equipped with two pushbuttons S1 and S2:

Button   | Signal Schematic Name	| FPGA	 | Notes
 ------- |  --------------------- |        ----- | --------
S1       | 'USER_BTN'	| bank 8, pin E6 | user configurable
S2       | 'RESET'	| bank 8, pin E7 | FPGA reset

**Table: Pushbuttons of the module**

### Connectors

All connectors are for 100mil headers, all connector locations are in a 100mil (2.54mm) grid. The module's PCB provides footprints to mount and solder optional pin headers if those are not factory-fitted on the module.

# Power and Power-On Sequence

### Power Consumption

To power up, a module, a power supply with a minimum current capability of 1A is recommended.

### Power Supply

The FPGA module can be power-supplied through Micro USB2 connector J9 with supply voltage 'USB-VBUS' or alternative through pin header J2 with supply voltage 'VIN'.

The TEI0010 module needs one single power supply of 5.0V nominal.

There are the following dependencies on how the initial voltage of the extern power supply is distributed to the on-board DCDC converters:

<table>
      <body>
             <tr>
                   <td><p align="center"><img src="https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/download.jpg" width="500" height="300"></p></td>
             </tr>
      </tody>
</table>

**Figure: Power Distribution**

### Power Consumption

FPGA   | Design  | Typical Power, 25C ambient
 ----- |  ------ |   -----------------------
Intel® MAX® 10 10M08 FPGA SoC	| Not configured   | TBD*

**Table: Module power consumption**
Actual power consumption depends on the FPGA design and ambient temperature.

### Power-On Sequence

There is no specific or special power-on sequence, just one single power source is needed.

### Power Rails

<table>
    <thead>
        <tr>
            <th>Connector Designator</th>
            <th>VCC / VCCIO Schematic Name</th>
            <th>Voltage</th>  
            <th>Direction</th>  
            <th>Pins</th>  
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=3>J2</td>
            <td>5V</td>
            <td>5.0V</td>
            <td>Out</td>
            <td>Pin 14</td>
            <td>-</td>
        </tr>
        <tr>
            <td>VIN</td>
            <td>5.0V</td>
            <td>In</td>
            <td>Pin 13</td>
            <td>-</td>
        </tr>
        <tr>
            <td>3.3V</td>
            <td>3.3V</td>
            <td>Out</td>
            <td>Pin 12</td>
            <td>-</td>
        </tr>
        <tr>
            <td>J6</td>
            <td>5V</td>
            <td>5.0V</td>
            <td>Out</td>
            <td>Pin 6.12</td>
            <td>-</td>
        </tr>
        <tr>
            <td>J9</td>
            <td>USB_VBUS</td>
            <td>5.0V</td>
            <td>In</td>
            <td>Pin 1</td>
            <td>-</td>
        </tr>
   </tbody>
<table>

****Table: Connector power pin description**

### Bank Voltages

<table>
    <thead>
        <tr>
            <th>Bank</th>
            <th>Voltage</th>
            <th>Voltage Range</th>  
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>2</td>
            <td>3.3V</td>
            <td rowspan=7>all bank voltages fixed</td>
        </tr>
        <tr>
            <td>3</td>
            <td>3.3V</td>
        </tr>
        <tr>
            <td>5</td>
            <td>3.3V</td>
        </tr>
        <tr>
            <td>6</td>
            <td>3.3V</td>
        </tr>
        <tr>
            <td>1A</td>
            <td>1.8V</td>
        </tr>
        <tr>
            <td>1B</td>
            <td>3.3V</td>
        </tr>
        <tr>
            <td>8</td>
            <td>3.3V</td>
        </tr>
   </tbody>
<table>

**Table: FPGA SoC VCCO bank voltages**

# Technical Specifications

### Absolute Maximum Ratings

Parameter | Min | Max | Units  | Reference document
-----| -----| -----| ---------- | ---------
VIN supply voltage (5.0V nominal) | 4.75 |  5.25 | V |
I/O Input voltage for FPGA I/O bank | –0.5 | 4.12 | V | Intel® MAX® 10 datasheet
Voltage on ADC/DAC IC U12 pins | -0.3 | 3.6 | V | AD5592R datasheet
Analog reference voltage on IC U12 | -0.3 | 3.6 | V | AD5592R datasheet
Storage Temperature | -40 | +90 | °C | LED R6C-AL1M2VY/3T datasheet

**Table: Module absolute maximum ratings**

### Recommended Operating Conditions

Parameter | Min | Max | Units  | Reference document
-----| -----| -----| ---------- | ---------
VIN supply voltage (5.0V nominal) | 4.75 |  5.25 | V |
I/O Input voltage for FPGA I/O bank | –0.5 | 3.6 | V | Intel® MAX® 10 datasheet
Voltage on ADC/DAC IC U12 pins | 0 | 3.3 | V | AD5592R datasheet
Analog reference voltage on IC U12 | 1 | 3.3 | V | AD5592R datasheet
Operating temperature range | 0 | +70 | °C | Winbond datasheet W9864G6GT

**Table: Recommended Operating Conditions**

### Physical Dimensions

![](https://github.com/Prasad192806/My-Practice01/blob/main/New%20folder/Image1.jpg)