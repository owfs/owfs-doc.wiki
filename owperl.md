 **owperl** - perl interface for the 1-wire filesystem

## SYNOPSIS
 **OW.pm**  
 **use OW ;**  
 **OW::init(** _interface_ **);**  
 **OW::init(** _initialization string_ **);**

 The full set of initialization options is extensive. They correspond roughly to the command line options of **owfs (1)** **owhttpd (1)** and **owftpd (1)**  
 **OW::get(** _path_ **);**  
 **OW::put(** _path_ **,** _value_ **);**  
 **OW::finish();**

## "DESCRIPTION"


### 1-Wire
 _1-wire _ is a wiring protocol and series of devices designed and manufactured by Dallas Semiconductor, Inc. The bus is a low-power low-speed low-connector scheme where the data line can also provide power.

 Each device is uniquely and unalterably numbered during manufacture. There are a wide variety of devices, including memory, sensors (humidity, temperature, voltage, contact, current), switches, timers and data loggers. More complex devices (like thermocouple sensors) can be built with these basic devices. There are also 1-wire devices that have encryption included.

 The 1-wire scheme uses a single  _bus master_ and multiple _slaves_ on the same wire. The bus master initiates all communication. The slaves can be  individually discovered and addressed using their unique ID.

 Bus masters come in a variety of configurations including serial, parallel, i2c, network or USB adapters.

### OWFS design
 _OWFS_ is a suite of programs that designed to make the 1-wire bus and its devices easily accessible. The underlying principle is to create a virtual filesystem, with the unique ID being the directory, and the individual properties of the device are represented as simple files that can be read and written. .PP  Details of the individual slave or master design are hidden behind a consistent interface. The goal is to  provide an easy set of tools for a software designer to create monitoring or control applications. There  are some performance enhancements in the implementation, including data caching, parallel access to bus  masters, and aggregation of device communication. Still the fundamental goal has been ease of use, flexibility and correctness rather than speed.

### owperl
 **owperl (3)** is a perl module that provides an interface to OWFS. The path to each 1-wire device is the same as **owfs (1)** \&. Only the top layer has been modified to return native perl strings.

 **owperl (3)** is created by **swig (1)** (http://www.swig.org) which can be easily modified to support other programming languages.

## FUNCTIONS


### OW::init( interface )
 _interface_  
 Location of the 1-wire bus:

 "u" Direct connection to the 1-wire interface on the USB port -- _DS9490_

 /dev/ttySx Direct connection to a 1-wire interface on the serial port -- _DS9097U_ or _DS9097_

 port | :port | IPaddress:port Location of an _owserver_ daemon that connects to the 1-wire bus. Multiple _owperl_ as well as _owfs_ and _owhttpd_ programs can access the _owserver_ process simultaneously. In fact, this will probably be the preferred mode of access to OWFS for _owperl_ except in trivial applications.

## EXAMPLE
 perl \-MOW \-e "OW::init('/dev/ttyS1'); printf OW::get('\');"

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