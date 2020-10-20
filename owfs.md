 **owfs.conf** - owfs programs configuration file

## SYNOPSIS
 An OWFS configuration file is specified on the command line:

 **owfs -c config_file [other options]** The file name is arbitrary, there is no default configuration file used.

## USAGE
 A configuration file can be invoked for any of the OWFS programs ( **owfs (1) owhttpd (1) owserver (1) owftpd (1)** ) or any of the language bindings ( **owperl (1) owcapi (1) owtcl (1) owphp owpython** ) to set command line parameters.

## SYNTAX


 Similar to Unix shell script or perl syntax

 Comments # Any  _#_ marks the start of a comment  
 # blank lines are ignored 

 Options **option ** # some options (like 'foreground') take no values  
 **option = value ** # other options need a value  
 **option value   ** # '=' can be omitted if whitespace separates  
 **Option** # Case is ignored (for options, not values)  
 **opt            ** # non-ambiguous abbreviation allowed  
 **-opt --opt     ** # hyphens ignored

 _owserver_ **server: ** opt = value # only _owserver_ effected by this line  
 **! server: ** opt = value #  _owserver_ NOT effected by this line

 _owhttpd_ **http: ** opt = value # only _owhttpd_ effected by this line  
 **! http: ** opt = value #  _owhttpd_ NOT effected by this line

 _owftpd_ **ftp: ** opt = value # only _owftpd_ effected by this line  
 **! ftp: ** opt = value #  _owftpd_ NOT effected by this line

 _owfs_ **owfs: ** opt = value # only _owfs_ effected by this line  
 **! owfs: ** opt = value #  _owfs_ NOT effected by this line

 Limits # maximum line length of 250 characters  
 # no limit on number of lines

## "DESCRIPTION"


### 1-Wire
 _1-wire _ is a wiring protocol and series of devices designed and manufactured by Dallas Semiconductor, Inc. The bus is a low-power low-speed low-connector scheme where the data line can also provide power.

 Each device is uniquely and unalterably numbered during manufacture. There are a wide variety of devices, including memory, sensors (humidity, temperature, voltage, contact, current), switches, timers and data loggers. More complex devices (like thermocouple sensors) can be built with these basic devices. There are also 1-wire devices that have encryption included.

 The 1-wire scheme uses a single  _bus master_ and multiple _slaves_ on the same wire. The bus master initiates all communication. The slaves can be  individually discovered and addressed using their unique ID.

 Bus masters come in a variety of configurations including serial, parallel, i2c, network or USB adapters.

### OWFS design
 _OWFS_ is a suite of programs that designed to make the 1-wire bus and its devices easily accessible. The underlying principle is to create a virtual filesystem, with the unique ID being the directory, and the individual properties of the device are represented as simple files that can be read and written. .PP  Details of the individual slave or master design are hidden behind a consistent interface. The goal is to  provide an easy set of tools for a software designer to create monitoring or control applications. There  are some performance enhancements in the implementation, including data caching, parallel access to bus  masters, and aggregation of device communication. Still the fundamental goal has been ease of use, flexibility and correctness rather than speed.

### Configuration
 **owfs.conf (5)** allows a uniform set of command line parameters to be set.

 Not all OWFS programs use the same command line options, but the non-relevant ones will be ignored.

 Command line and configuration options can mixed. They will be invoked in the order presented. Left to right for the command line. Top to bottom for the configuration file.

 Configuration files can call other configuration files. There is an arbitrary depth of 5 levels to prevent infinite loops. More than one configuration file can be specified.

## OPTIONS


 Sets the path to the alias file. The alias file should contain a list of aliases one per line in the format, serial-number = alias  
 ie. 12.0AB668000000 = office  
 See owfs.aliasfile (5) for more information about the owfs alias file.

## SAMPLE


 Here is a sample configuration file with all the possible parameters included. # **Sources**  
 _device_ = /dev/ttyS0 # serial port: DS9097U DS9097 ECLO or LINK  
 _device_ = /dev/i2c-0 # i2c port: DS2482-100 or DS2482-800  
 _usb_ #       USB device: DS9490 PuceBaboon  
 _usb_ = 2 #   Second DS9490  
 _usb_ = all # All DS9490s  
 _altUSB_ # Willy Robison's tweaks  
 _LINK_ = /dev/ttyS0 #     serial LINK in ascii mode  
 _LINK_ = [address:]port # LINK-HUB-E (tcp access)  
 _HA7_ # HA7Net autodiscovery mode  
 _HA7_ = address[:port] # HA7Net at tcp address (port 80)  
 _etherweather_ = address[:port] # Etherweather device  
 _server_ = [address:]port # **owserver** tcp address  
 _FAKE_ = 10,1B # Random simulated device with family codes (hex)  
 _TESTER_ = 28,3E # Predictable simulated device with family codes  
 #  
 # **Sinks**  
 # # **owfs** specific  
 _mountpoint_ = filelocation # _FUSE_ mount point  
 _allow_other #_ Short hand for _FUSE_ mount option "\"\-o allow_other\""  
 # # **owhttpd owserver owftpd** specific  
 _port_ = [address:]port # tcp out port  
 #  
 # **Alias File**  
 _alias=/home/username/onewire-aliases.config_  
 #  
 **Temperature scales**  
 _Celsius_ # default  
 _Fahrenheit_  
 _Kelvin_  
 _Rankine_  
 #  
 # **Timeouts (all in seconds)**  
 #                    cache for values that change on their own  
 _timeout_volatile_ = value # seconds "volatile" values remain in cache  
 #                    cache for values that change on command  
 _timeout_stable_ = value # seconds "stable" values remain in cache  
 #                    cache for directory lists (non-alarm)  
 _timeout_directory_ = value # seconds "directory" values remain in cache  
 #                    cache for 1-wire device location  
 _timeout_presence_ = value # seconds "device presence" (which bus)  
 _timeout_serial_ = value # seconds to wait for serial response  
 _timeout_usb_ = value # seconds to wait for USB response  
 _timeout_network_ = value # seconds to wait for tcp/ip response  
 _timeout_ftp_ = value # seconds inactivity before closing ftp session  
 #  
 # **Process control**  
 _configuration_ = filename # file (like this) of program options  
 _pid_file_ = filename # file to store PID number  
 _foreground_  
 _background_ # default  
 _readonly_ # prevent changing 1-wire device contents  
 _write_ # default  
 _error_print_ = 0-3 # 0-mixed 1-syslog 2-stderr 3-suppressed  
 _error_level_ = 0-9 # increasing noise  
 #  
 # **zeroconf / Bonjour**  
 _zero_ #   turn on zeroconf announcement (default)  
 _nozero_ #   turn off zeroconf announcement  
 . I announce = name  # name of announced service (optional)  
 _autoserver_ #   Add owservers descovered by zeroconf/Bonjour  
 _noautoserver_ #   Don't use zeroconf/Bonjour owservers (default)  
 #  
 # **tcp persistence**  
 _timeout_persistent_low_ = 600 # minimum time a persistent socket will stay open  
 _timeout_persistent_high_ = 3600 # max time an idle client socket will stay around  
 .I  
 #  
 # **Display**  
 _format_ = f[.]i[[.]c] # 1-wire address _f_ amily _i_ d code _c_ rc  
 #  
 # **Cache**  
 _cache_size_ = 1000000 # maximum cache size (in bytes) or 0 for no limit (default 0) #  
 # **Information**  
 # (silly in a configuration file)  
 _version_  
 _help_  
 _morehelp_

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