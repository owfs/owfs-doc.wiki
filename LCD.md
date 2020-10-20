 **LCD** - LCD controller

## SYNOPSIS
 1-wire LCD controller by Louis Swart

 **FF** [.]XXXXXXXXXXXX[XX][/[ **backlight** | **counters.[0-3|ALL]** | **cumulative.[0-3|ALL]** | **branch.[0-1|ALL]** | **data** | **gpio.[0-3|ALL]** | **LCDon** | **line16.[0-3|ALL]** | **line20.[0-3|ALL]** | **line40.[0|1|ALL]** | **memory** | **register** | **screen16** | **screen20** | **screen40** | **version** | **address** | **crc8** | **id** | **locator** | **r_address** | **r_id** | **r_locator** | **type** ]]

## FAMILY CODE


 _FF_

## SPECIAL PROPERTIES


### backlight
 _write-only,yes-no_  
 Write a non-zero value to turn on the LCD backlight. Write zero to turn off.

### counters[0-3,ALL]
 _read-only,unsigned integer_  
 Read the number of times the gpio has been externally changed. If wired to a push switch, will count twice per button press. The LCD firmware resets all the counter when any one is read. Use the _ALL_ extension to read them all, simultaneously, or use the _cumulative_ property instead.  
 _ALL_ is an aggregate of the properties, comma separated. Read atomically.

### cumulative[0-3,ALL]
 _read-write,unsigned integer_  
 Cumulative sum of the _counters_ property. To reset, write a zero. The cumulative counter can have any value written, which allows preservation of counts across program restarts if the value at program termination is stored.  
 Reading _cumulative_ will reset the _counters_ property. All the cumulative counters will be updated so that no counts will be lost. Reads of _counters_ can be interspersed without losing _cumulative_ accuracy.  
 Note: _cumulative_ requires the _caching_ system be compiled into libow.  
 _ALL_ is an aggregate of the properties, comma separated.

### data
 _read-write,unsigned int_  
 Contents of the LCD data byte (see datasheet). Not usually needed.

### LCDon
 _write-only,yes-no_  
 Write a non-zero value to turn on the LCD screen (also clears). Write a zero to turn off.

### line16[0-3,ALL] line20[0-3,ALL] line40[0-1,ALL]
 _write-only,ascii_  
 Write text to the LCD screen. Assumes 16/20/40 char width. (Cannot be determined from controller).  
 _ALL_ is an aggregate of the properties, comma separated. Each is set in turn.

### memory
 _read-write,binary_  
 112 bytes of on-board memory.

### register
 _read-write,unsigned int_  
 Contents of the LCD register (see datasheet). Not usually needed.

### screen16 screen20 screen40
 _write-only,ascii_  
 Write text to the LCD screen. Assumes 16/20/40 char width. (Cannot be determined from controller).  


### version
 _read-only,ascii_  
 Self-reported LCD controller version. 16 bytes.

## STANDARD PROPERTIES


### address


### r_address
 _read-only, ascii_  
 The entire 64-bit unique ID. Given as upper case hexadecimal digits (0-9A-F).  
 _address_ starts with the _family_ code  
 _r address_ is the _address_ in reverse order, which is often used in other applications and labeling.

### crc8
 _read-only, ascii_  
 The 8-bit error correction portion. Uses cyclic redundancy check. Computed from the preceding 56 bits of the unique ID number. Given as upper case hexadecimal digits (0-9A-F).

### family
 _read-only, ascii_  
 The 8-bit family code. Unique to each _type_ of device. Given as upper case hexadecimal digits (0-9A-F).

### id


### r_id
 _read-only, ascii_  
 The 48-bit middle portion of the unique ID number. Does not include the family code or CRC. Given as upper case hexadecimal digits (0-9A-F).  
 _r id_ is the _id_ in reverse order, which is often used in other applications and labeling.

### locator


### r_locator
 _read-only, ascii_  
 Uses an extension of the 1-wire design from iButtonLink company that associated 1-wire physical connections with a unique 1-wire code. If the connection is behind a **Link Locator** the _locator will show a unique 8-byte number (16 character hexadecimal) starting with family code FE._  
 If no **Link Locator** is between the device and the master, the _locator_ field will be all FF.  
 _r locator_ is the _locator_ in reverse order.

### present (DEPRECATED)
 _read-only, yes-no_  
 Is the device currently _present_ on the 1-wire bus?

### type
 _read-only, ascii_  
 Part name assigned by Dallas Semi. E.g. _DS2401_ Alternative packaging (iButton vs chip) will not be distiguished.

## ALARMS
 None implemented.

## DESCRIPTION


### 1-Wire
 _1-wire _ is a wiring protocol and series of devices designed and manufactured by Dallas Semiconductor, Inc. The bus is a low-power low-speed low-connector scheme where the data line can also provide power.

 Each device is uniquely and unalterably numbered during manufacture. There are a wide variety of devices, including memory, sensors (humidity, temperature, voltage, contact, current), switches, timers and data loggers. More complex devices (like thermocouple sensors) can be built with these basic devices. There are also 1-wire devices that have encryption included.

 The 1-wire scheme uses a single  _bus master_ and multiple _slaves_ on the same wire. The bus master initiates all communication. The slaves can be  individually discovered and addressed using their unique ID.

 Bus masters come in a variety of configurations including serial, parallel, i2c, network or USB adapters.

### OWFS design
 _OWFS_ is a suite of programs that designed to make the 1-wire bus and its devices easily accessible. The underlying principle is to create a virtual filesystem, with the unique ID being the directory, and the individual properties of the device are represented as simple files that can be read and written. .PP  Details of the individual slave or master design are hidden behind a consistent interface. The goal is to  provide an easy set of tools for a software designer to create monitoring or control applications. There  are some performance enhancements in the implementation, including data caching, parallel access to bus  masters, and aggregation of device communication. Still the fundamental goal has been ease of use, flexibility and correctness rather than speed.

### LCD
 The **[LCD (3)](LCD)** controller is a microprocessor driven device that simulates the operation of 1-wire devices. It's creator has arbitrarily chosen the _family code_ FF. The controller requires external power. Full details are available from the designer.  
 The main draw of the **LCD** controller is as any easy way to provide output to users.

## ADDRESSING
 All 1-wire devices are factory assigned a unique 64-bit address. This address is of the form:

 **Family Code** 8 bits

 **Address** 48 bits

 **CRC** 8 bits



 Addressing under OWFS is in hexadecimal, of form:

 **01.123456789ABC**

 where **01** is an example 8-bit family code, and **12345678ABC** is an example 48 bit address.

 The dot is optional, and the CRC code can included. If included, it must be correct.

## DATASHEET
  
 Available from http://www.louisswart.co.za/1-Wire_index.html

## SEE ALSO


### Programs
 **[owfs (1)](owfs)** **[owhttpd (1)](owhttpd)** **[owftpd (1)](owftpd)** **[owserver (1)](owserver)** **[owdir (1)](owdir)** **[owread (1)](owread)** **[owwrite (1)](owwrite)** **[owpresent (1)](owpresent)** **[owtap (1)](owtap)**

### Configuration and testing
 **[owfs (5)](owfs)** **[owfs.aliasfile (5)](owfs.aliasfile)** **[owtap (1)](owtap)** **[owmon (1)](owmon)**

### Language bindings
 **[owtcl (3)](owtcl)** **[owperl (3)](owperl)** **[owcapi (3)](owcapi)**

### Clocks
 **[DS1427 (3)](DS1427)** **[DS1904 (3)](DS1904)** **[DS1994 (3)](DS1994)** **[DS2404 (3)](DS2404)** **[DS2404S (3)](DS2404S)** **[DS2415 (3)](DS2415)** **[DS2417 (3)](DS2417)**

### ID
 **[DS2401 (3)](DS2401)** **[DS2411 (3)](DS2411)** **[DS1990A (3)](DS1990A)**

### Memory
 **[DS1982 (3)](DS1982)** **[DS1985 (3)](DS1985)** **[DS1986 (3)](DS1986)** **[DS1991 (3)](DS1991)** **[DS1992 (3)](DS1992)** **[DS1993 (3)](DS1993)** **[DS1995 (3)](DS1995)** **[DS1996 (3)](DS1996)** **[DS2430A (3)](DS2430A)** **[DS2431 (3)](DS2431)** **[DS2433 (3)](DS2433)** **[DS2502 (3)](DS2502)** **[DS2506 (3)](DS2506)** **[DS28E04 (3)](DS28E04)** **[DS28EC20 (3)](DS28EC20)**

### Switches
 **[DS2405 (3)](DS2405)** **[DS2406 (3)](DS2406)** **[DS2408 (3)](DS2408)** **[DS2409 (3)](DS2409)** **[DS2413 (3)](DS2413)** **[DS28EA00 (3)](DS28EA00)** **[InfernoEmbedded (3)](InfernoEmbedded)**

### Temperature
 **[DS1822 (3)](DS1822)** **[DS1825 (3)](DS1825)** **[DS1820 (3)](DS1820)** **[DS18B20 (3)](DS18B20)** **[DS18S20 (3)](DS18S20)** **[DS1920 (3)](DS1920)** **[DS1921 (3)](DS1921)** **[DS1821 (3)](DS1821)** **[DS28EA00 (3)](DS28EA00)** **[DS28E04 (3)](DS28E04)** **[EDS0064 (3)](EDS0064)** **[EDS0065 (3)](EDS0065)** **[EDS0066 (3)](EDS0066)** **[EDS0067 (3)](EDS0067)** **[EDS0068 (3)](EDS0068)** **[EDS0071 (3)](EDS0071)** **[EDS0072 (3)](EDS0072)** **[MAX31826 (3)](MAX31826)**

### Humidity
 **[DS1922 (3)](DS1922)** **[DS2438 (3)](DS2438)** **[EDS0065 (3)](EDS0065)** **[EDS0068 (3)](EDS0068)**

### Voltage
 **[DS2450 (3)](DS2450)**

### Resistance
 **[DS2890 (3)](DS2890)**

### Multifunction (current, voltage, temperature)
 **[DS2436 (3)](DS2436)** **[DS2437 (3)](DS2437)** **[DS2438 (3)](DS2438)** **[DS2751 (3)](DS2751)** **[DS2755 (3)](DS2755)** **[DS2756 (3)](DS2756)** **[DS2760 (3)](DS2760)** **[DS2770 (3)](DS2770)** **[DS2780 (3)](DS2780)** **[DS2781 (3)](DS2781)** **[DS2788 (3)](DS2788)** **[DS2784 (3)](DS2784)**

### Counter
 **[DS2423 (3)](DS2423)**

### LCD Screen
 **[LCD (3)](LCD)** **[DS2408 (3)](DS2408)**

### Crypto
 **[DS1977 (3)](DS1977)**

### Pressure
 **[DS2406 (3)](DS2406)** **[TAI8570 (3)](TAI8570)** **[EDS0066 (3)](EDS0066)** **[EDS0068 (3)](EDS0068)**

### Moisture
 **[EEEF (3)](EEEF)** **[DS2438 (3)](DS2438)**

## AVAILABILITY
 http://www.owfs.org

## AUTHOR
 Paul Alfille (paul.alfille@gmail.com) 