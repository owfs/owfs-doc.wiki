 **owfs Alias File** - owfs programs alias file

## SYNOPSIS
 An OWFS alias file is specified on the command line:

 **owfs -a alias_file [other options]** The file name is arbitrary, there is no default alias file used.

## USAGE
 An alias file can be invoked for any of the OWFS programs ( **owfs (1) owhttpd (1) owserver (1) owftpd (1)** ) or any of the language bindings ( **owperl (1) owcapi (1) owtcl (1) owphp owpython** ) to set aliases for 1-wire device serial numbers.

## SYNTAX


 Similar to Unix shell script or perl syntax

 Comments # Any  _#_ marks the start of a comment  
 # blank lines are ignored 

 Options **option ** **option = value ** # options need a value 

## "DESCRIPTION"


### 1-Wire
 _1-wire _ is a wiring protocol and series of devices designed and manufactured by Dallas Semiconductor, Inc. The bus is a low-power low-speed low-connector scheme where the data line can also provide power.

 Each device is uniquely and unalterably numbered during manufacture. There are a wide variety of devices, including memory, sensors (humidity, temperature, voltage, contact, current), switches, timers and data loggers. More complex devices (like thermocouple sensors) can be built with these basic devices. There are also 1-wire devices that have encryption included.

 The 1-wire scheme uses a single  _bus master_ and multiple _slaves_ on the same wire. The bus master initiates all communication. The slaves can be  individually discovered and addressed using their unique ID.

 Bus masters come in a variety of configurations including serial, parallel, i2c, network or USB adapters.

### OWFS design
 _OWFS_ is a suite of programs that designed to make the 1-wire bus and its devices easily accessible. The underlying principle is to create a virtual filesystem, with the unique ID being the directory, and the individual properties of the device are represented as simple files that can be read and written. .PP  Details of the individual slave or master design are hidden behind a consistent interface. The goal is to  provide an easy set of tools for a software designer to create monitoring or control applications. There  are some performance enhancements in the implementation, including data caching, parallel access to bus  masters, and aggregation of device communication. Still the fundamental goal has been ease of use, flexibility and correctness rather than speed.

### Configuration
 **owfs.aliasfile (5)** allows aliases to be set for 1-wire serial numbers.  
 "alias=path-to/alias-file" In the owfs configuration file sets the path to the alias file.  


## OPTIONS


  
 The alias file should contain a list of aliases one per line in the format, serial-number = alias  
 ie. 12.0AB668000000 = office  
 \(bu The serial number is in hexidecimal in any format that owfs accepts   \(bu dots are optional  
   \(bu CRC8 is optional but must be accurate if specified  
   \(bu Initial / in the path is allowed  
   \(bu hexidecimal upper or lower case  
 \(bu The separator between ID and name can be any combination of spaces, tabs and the = sign  
 \(bu Empty lines are ignored  
 \(bu Bad lines are ignored  
 There are some caveats:  
 \(bu Only devices can get human readable names, not individual properties.   So in the example above  
     12.0AB668000000 = office  
   NOT  
     12.0AB668000000/PIO.B = office  
 \(bu Alias names can't interfere with "reserved words" like uncached, statistics, alarm...  
 \(bu Alias names can't be a directory. E.g no "bedroom/light"  
 \(bu Spaces in names might be confusing to some of the programs.  
 \(bu Alias files must be specified locally  
 The current design:  
 \(bu Aliases can be initially assigned in the alias file and specified on the command line  
   \(bu Same format: serial_number = alias_name  
   \(bu multiple lines allowed  
   \(bu repeats of name or serial numbers allowed, but duplicates will be overwritten  
 \(bu The list of currently known alias pairings can be generated dynamically by reading  
   /settings/alias/list  
 \(bu Alias names can be changed by writing to a device's alias property  


## SAMPLE


 Here is a sample alias file.

 2C.66FE04000000 = Window  
 2C.1B7900000000 = Door  
 22.367A03000000 = Vacant_room  
 12.C4DF1F000000 = Hall closet  
 81.6B1B24000000 = BusMasterID  
 89.BD29C300705E = Light  
 

## SEE ALSO


### Programs
 **[owfs (1)](owfs)** **[owhttpd (1)](owhttpd)** **[owftpd (1)](owftpd)** **[owserver (1)](owserver)** **[owdir (1)](owdir)** **[owread (1)](owread)** **[owwrite (1)](owwrite)** **[owpresent (1)](owpresent)** **[owtap (1)](owtap)**

### Configuration and testing
 **[owfs (5)](owfs)** **[owfs.aliasfile (5)](owfs.aliasfile)** **[owtap (1)](owtap)** **[owmon (1)](owmon)**

### Language bindings
 **[owtcl (3)](owtcl)** **[owperl (3)](owperl)** **[owcapi (3)](owcapi)**

### Clocks
 **[DS1427 (3)](DS1427)** **[DS1904(3) DS1994](DS1904(3))** **[(3) DS2404]((3))** **[(3) DS2404S]((3))** **[(3) DS2415]((3))** **[(3) DS2417]((3))** **(3)**

### ID
 **[DS2401 (3)](DS2401)** **[DS2411 (3)](DS2411)** **[DS1990A (3)](DS1990A)**

### Memory
 **[DS1982 (3)](DS1982)** **[DS1985 (3)](DS1985)** **[DS1986 (3)](DS1986)** **[DS1991 (3)](DS1991)** **[DS1992 (3)](DS1992)** **[DS1993 (3)](DS1993)** **[DS1995 (3)](DS1995)** **[DS1996 (3)](DS1996)** **[DS2430A (3)](DS2430A)** **[DS2431 (3)](DS2431)** **[DS2433 (3)](DS2433)** **[DS2502 (3)](DS2502)** **[DS2506 (3)](DS2506)** **[DS28E04 (3)](DS28E04)** **[DS28EC20 (3)](DS28EC20)**

### Switches
 **[DS2405 (3)](DS2405)** **[DS2406 (3)](DS2406)** **[DS2408 (3)](DS2408)** **[DS2409 (3)](DS2409)** **[DS2413 (3)](DS2413)** **[DS28EA00 (3)](DS28EA00)**

### Temperature
 **[DS1822 (3)](DS1822)** **[DS1825 (3)](DS1825)** **[DS1820 (3)](DS1820)** **[DS18B20 (3)](DS18B20)** **[DS18S20 (3)](DS18S20)** **[DS1920 (3)](DS1920)** **[DS1921 (3)](DS1921)** **[DS1821 (3)](DS1821)** **[DS28EA00 (3)](DS28EA00)** **[DS28E04 (3)](DS28E04)**

### Humidity
 **[DS1922 (3)](DS1922)**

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
 **[DS2406 (3)](DS2406)** **[-- TAI8570](--)**

## AVAILABILITY
 http://www.owfs.org

## AUTHOR
 Paul Alfille (paul.alfille@gmail.com) 