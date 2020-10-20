 **owserver** - Backend server (daemon) for 1-wire control

## SYNOPSIS
 **owserver** [ _\-c_ config ] _\-d_ serialport | _\-u_ | _\-s_ [host:]port _\-p_ tcp-port

## "DESCRIPTION"


### 1-Wire
 _1-wire _ is a wiring protocol and series of devices designed and manufactured by Dallas Semiconductor, Inc. The bus is a low-power low-speed low-connector scheme where the data line can also provide power.

 Each device is uniquely and unalterably numbered during manufacture. There are a wide variety of devices, including memory, sensors (humidity, temperature, voltage, contact, current), switches, timers and data loggers. More complex devices (like thermocouple sensors) can be built with these basic devices. There are also 1-wire devices that have encryption included.

 The 1-wire scheme uses a single  _bus master_ and multiple _slaves_ on the same wire. The bus master initiates all communication. The slaves can be  individually discovered and addressed using their unique ID.

 Bus masters come in a variety of configurations including serial, parallel, i2c, network or USB adapters.

### OWFS design
 _OWFS_ is a suite of programs that designed to make the 1-wire bus and its devices easily accessible. The underlying principle is to create a virtual filesystem, with the unique ID being the directory, and the individual properties of the device are represented as simple files that can be read and written. .PP  Details of the individual slave or master design are hidden behind a consistent interface. The goal is to  provide an easy set of tools for a software designer to create monitoring or control applications. There  are some performance enhancements in the implementation, including data caching, parallel access to bus  masters, and aggregation of device communication. Still the fundamental goal has been ease of use, flexibility and correctness rather than speed.

### owserver
 **owserver (1)** is the backend component of the OWFS 1-wire bus control system. **owserver (1)** arbitrates access to the bus from multiple client processes. The physical bus is usually connected to a serial or USB port, and other processes connect to **owserver (1)** over network sockets (tcp port). Communication can be local or over a network. Secure tunneling can be implemented using standard techniques.

 Frontend clients include a filesystem representation: **owfs (1)** , and a webserver: **owhttpd (1).** Direct language bindings are also available, e.g: **owperl (3).** Several instances of each client can be initiated.

 Each client can also connect directly to the physical bus, skipping **owserver (1)** but only one client can connect to the physical bus safely. Simultaneous access is prevented by the operating system for USB ports, but unfortunately not serial ports. The safe way to share access to the 1-wire bus is via **owserver (1)** with the clients connecting. Note: **owserver (1)** can connect to another **owserver (1)** process, though the utility of this technique is limited (perhaps as a _readonly_ buffer?)

 **owserver (1)** is by default multithreaded. Optional data caching is in the server, not clients, so all the clients gain efficiency.

## "Device Options (1-wire Bus Master)"
 These options specify the device (bus master) connecting the computer to the 1-wire bus. The 1-wire slaves are connected to the 1-wire bus, and the bus master connects to a port on the computer and controls the 1-wire bus. The bus master is either an actual physical device, the kernel w1 module, or an  **owserver (1). **

 At least one device option is required. There is no default. More than one device can be listed, and all will be used. (A logical union unless you explore the \fI/bus.n/\fR directories.)

 Linux and BSD enforce a security policy restricting access to hardware ports. You must have sufficient rights to access the given port or access will silently fail.

## "* Serial devices"
 _port _ specifies a serial port, e.g.  _/dev/ttyS0_ or an USB port accessed as serial port, e.g. \fI/dev/ttyUSB0\fR

 If OWFS was built with \fBlibftdi\fR support, you may be able to use the _ftdi:_ prefix in any of the options as \fIport\fR to address a FTDI-based USB device.  
 For details, see the FTDI ADDRESSING section.

 \fI-d port\fI \fR|\fR \fI--device=port\fI \fB(DS2480B)\fB DS2480B-based bus master (like the \fBDS9097U\fR or an adapter of the \fBLINK\fR family in emulation mode). If the adapter doesn't respond, a passive type (DS9907E or diode/resistor) circuit will be assumed.

 _--serial_flextime | --serial_regulartime \fB(DS2480B)\fB_  
 Changes details of bus timing (see DS2480B datasheet). Some devices, like the _Swart LCD_ cannot work with _flextime._

 \fI--baud=\fI\fR1200|9600|19200|38400|57600|115200\fR \fB(DS2480B,LINK,HA5)\fB Sets the initial serial port communication speed for all bus masters. Not all serial devices support all speeds. You can change the individual bus master speed for a device of the **LINK** family and **DS2880B** in the interface/settings directory. The **HA5** speed is set in hardware, so the command line baud rate should match that rate.  
 Usually the default settings (9600 for a device of the **LINK** family and **DS2480B** ) and 115200 for the **HA5** are sane and shouldn't be changed.

 \fI--straight_polarity\fI  \fR|\fR \fI--reverse_polarity\fI \fB(DS2480B)\fB Reverse polarity of the DS2480B output transistors? Not needed for the DS9097U, but required for some other designs.

 \fI--link=port\fI \fB(LINK)\fB **iButtonLink** _LINK_ adapter (all versions) in non-emulation mode. Uses an ascii protocol over serial.  
 This supports the simplified \fIftdi:\fB<serial number>\fR addressing scheme.

 \fI--ha7e=port\fI \fB(HA7E)\fB **Embedded Data Systems** _HA7E_ adapter ( and _HA7S_ ) in native ascii mode.

 \fI\-\-ha5=port | \-\-ha5=port:a | \-\-ha5=port:acg\fI \fB(HA5)\fB **Embedded Data Systems** _HA5_ mutidrop adapter in native ascii mode. Up to 26 adapters can share the same port, each with an assigned letter. If no letter specified, the program will scan for the first response (which may be slow).

 _--checksum | --no_checksum \fB(HA5)\fB_  
 Turn on (default) or off the checksum feature of the HA5 communication. 

 \fI--passive=port\fR | \fI--ha2=port\fR | \fI--ha3=port\fR | \fI--ha4b=port \fB(Passive)\fB Passive 1-wire adapters. Powered off the serial port and using passive electrical components (resitors and diodes).

 _--8bit | --6bit \fB(Passive)\fB_  
 Synthesize the 1-wire waveforme using a 6-bit (default) serial word, or 8-bit word. Not all UART devices support 6 bit operation.

 \fI--timeout_serial=5\fI Timeout (in seconds) for all serial communications. 5 second default. Can be altered dynamically under  _/settings/timeout/serial_

## "* USB devices"
 The only supported true USB bus masters are based on the DS2490 chip. The most common is the DS9490R which has an included 1-wire ID slave with family code 81.

 There are also bus masters based on the serial chip with a USB to serial conversion built in. These are supported by the serial bus master protocol. 

 _\-u  \fR|\ \fI\-\-usb_ DS2490 based bus master (like the DS9490R).

 _\-u2  \fR|\ \fI\-\-usb=2_ Use the second USB bus master. (The order isn't predicatble, however, since the operating system does not consistently order USB devices).

 _\-uall  \fR|\ \fI\-\-usb=ALL_ Use all the USB devices.

 _\-\-usb_flextime | \-\-usb_regulartime_ Changes the details of 1-wire waveform timing for certain network configurations.

 _\-\-altusb_ Willy Robion's alternative USB timing. 

 _\-\-timeout_usb=5_ Timeout for USB communications. This has a 5 second default and can be changed dynamically under _/settings/timeout/usb_

## "* I2C devices"
 I2C is  2 wire protocol used for chip-to-chip communication. The bus masters: _DS2482-100, DS2482-101_ and _DS2482-800_ can specify (via pin voltages) a subset of addresses on the i2c bus. Those choices are

 _i2c_address_

 0,1,2,3 0x18,0x19,0x1A,0x1B

 4,5,6,7 0x1C,0x1D,0x1E,0x1F (DS2482-800 only)

 _port_ for i2c masters have the form  _/dev/i2c-0, /dev/i2c-1, ..._

 \fI\-d port\fR | \fI\-\-device=port This simple form only permits a specific  _port _ and the first available _i2c_address_

 \fI\-\-i2c=port\fR | \fI\-\-i2c=port:i2c_address\fR | \fI\-\-i2c=port:ALL Specific i2c _port_ and the _i2c_address_ is either the first, specific, or all or them. The  _i2c_address_ is 0,1,2,...

 \fI\-\-i2c\fR | \fI\-\-i2c=:\fR | \fI\-\-i2c=ALL:ALL Search the available i2c buses for either the first, the first, or every i2c adapter.

 The _DS2482-800_ masters 8 1-wire buses and so will generate 8 _/bus.n_ entries.

## "* Network devices"
 These bus masters communicate via the tcp/ip network protocol and so can be located anywhere on the network. The _network_address_ is of the form tcp_address:port

 E.g. 192.168.0.1:3000 or localhost:3000

 _\-\-link=network_address_ LinkHubE network LINK adapter by  **iButtonLink**

 _\-\-ha7net=network_address | \-\-ha7net_ HA7Net network 1-wire adapter with specified tcp address or discovered by udp multicast. By **Embedded Data Systems**  
 _\-\-timeout_ha7=60_ specific timeout for HA7Net communications (60 second default).

 _\-\-etherweather=network_address_ Etherweather adapter

 \fI\-s network_address\fR | \fI\-\-server=network_address Location of an **owserver (1)** program that talks to the 1-wire bus. The default port is 4304.

 _\-\-timeout_network=5_ Timeout for network bus master communications. This has a 1 second default and can be changed dynamically under _/settings/timeout/network_

## "* Simulated devices"
 Used for testing and development. No actual hardware is needed. Useful for separating the hardware development from the rest of the software design.

 _devices_ is a list of comma-separated 1-wire devices in the following formats. Note that a valid CRC8 code is created automatically.

 10,05,21 Hexadecimal _family codes_ (the DS18S20, DS2405 and DS1921 in this example).

 10.12AB23431211 A more complete hexadecimal unique address. Useful when an actual hardware device should be simulated.

 DS2408,DS2489 The 1-wire device name. (Full ID cannot be speciifed in this format).

 _\-\-fake=devices_ Random address and random values for each read. The device ID is also random (unless specified).

 _\-\-temperature_low=12 \-\-temperature_high=44_ Specify the temperature limits for the _fake_ adapter simulation. These should be in the same temperature scale that is specified in the command line. It is possible to change the limits dynamically for each adapter under _/bus.x/interface/settings/simulated/[temperature_low|temperature_high]_

 _\-\-tester=devices_ Predictable address and predictable values for each read. (See the website for the algorhythm).

## "* w1 kernel module"
 This a linux-specific option for using the operating system's access to bus masters. Root access is required and the implementation was still in progress as of owfs v2.7p12 and linux 2.6.30.

 Bus masters are recognized and added dynamically. Details of the physical bus master are not accessible, bu they include USB, i2c and a number of GPIO designs on embedded boards.

 Access is restrict to superuser due to the netlink broadcast protocol employed by w1. Multitasking must be configured (threads) on the compilation.

 _\-\-w1_ Use the linux kernel w1 virtual bus master.

 _\-\-timeout_w1=10_ Timeout for w1 netlink communications. This has a 10 second default and can be changed dynamically under _/settings/timeout/w1_

## "FTDI ADDRESSING"
 FTDI is a brand of USB-to-serial chips which are very common. If your serial device is connected via a USB serial dongle based on a FTDI chip, or if your  adapter uses a built-in FTDI USB chip (for example, the LinkUSB), you can use this FTDI addressing.

 The main benefit with this mode of access is that we can decrease the communication delay, yielding twice as fast 1-Wire communication in many cases.

 The following values for \fIport\fR can be used to identify a specific FTDI port in several of the serial devices options.  
 Note that this requires that OWFS is built with libftdi support, which might not be the case in standard repositories.

 \fIftdi:d:\fB<device-node>\fB path of bus and device-node (e.g. "003/001") within usb device tree (usually at /proc/bus/usb/ or /dev/bus/usb/)

 \fIftdi:i:\fI\fB<vendor>:<product>\fB first device with given vendor and product id, ids can be decimal, octal (preceded by "0") or hex (preceded by "0x")

 \fIftdi:i:\fI\fB<vendor>:<product>:<index>\fB as above with index being the number of the device (starting with 0) if there are more than one

 \fIftdi:s:\fI\fB<vendor>:<product>:<serial number>\fB the device with given vendor id, product id and serial number string

 The above formats are parsed fully by libftdi (minus the \fIftdi:\fR prefix).

### Simplified device \fBserial-only\fB support
 An additional format is supported, for certain bus types. This only specifies the USB serial number.

 \fIftdi:\fI\fB<serial number>\fB Identifies a FTDI device by serial number only. Currently, this is only valid for the VID/PID found on the LinkUSB (i.e. --link). Note that those VID/PID's are the default for any FT232R device, and in no way exclusive to LinkUSB.

### Permsissions
 In order to run \fBowserver (1)\fR without root privileges - as you should, you must have sufficient permissions to the raw USB node your adapter is connected to e.g. "003/001" (usually at /proc/bus/usb/ or /dev/bus/usb/).

 An easy way to achieve this would be using \fBchown (1)\fR:

 \fBsudo chown :<your user> /dev/bus/usb/003/001 changes the group of the raw USB node "003/001" from default "root" to "<your user>"

 You can also write a \fBudev (1)\fR rule for your adapter:

 \fBSUBSYSTEM=="usb", DRIVER=="usb", ATTR{idVendor}=="0403", ATTR{idProduct}=="6001", ATTR{serial}=="AK0048A0", GROUP="owsrv"\fR saved as a file e.g. "10-FTDI-LinkUSB.rules" in "/etc/udev/rules.d/", this rule will automate the process of changing the group to "owsrv" of the raw USB node the LinkUSB adapter with S/N:AK0048A0 is connected to.

### Serial USB node
 Communication in FTDI mode accesses the RAW USB node and NOT the serial USB node your OS might have created automatically e.g. /dev/ttyUSB0.  
 As a side effect, if existing, the serial USB node e.g. /dev/ttyUSB0 is removed on successful starting of \fBowserver (1)\fR. After it's termination un- and re-plugging the adapter, or un- and reloading of the module ftdi_sio will recreate the serial USB node.

### Finding FTDI related information on your USB adapter
 \fBowusbprobe\fR is THE tool to find the information needed for direct FTDI addressing  
 However this tool might not yet be packaged in your version. Alternatively you can also use lsusb to find the usb node your adapter is connected to, and then use lsusb again on this very node:

 \fBsudo lsusb -D /path/to/your/raw/USB/device/node  |egrep "idVendor|idProduct|iSerial" sudo is necessary to get the value of iSerial field, if the permissions are still unchanged

### Examples FTDI addressing


 \fBowserver -d ftdi:s:0x0403:0x6001:A800bXHr\fR starts owserver with a LinkUSB (VID:0x0403,PID:0x6001,S/N:A800bXHr) as bus master in DS2480B-based emulation mode with direct FTDI access

 \fBowserver --link=ftdi:A800bXHr\fR starts owserver with a LinkUSB (S/N:A800bXHr) as bus master identified by serial number only in native mode with direct FTDI access

## SPECIFIC OPTIONS


### \-p
 TCP port or IPaddress:port for _owserver_

 Other OWFS programs will access owserver via this address. (e.g. owfs \-s IP:port /1wire)

 If no port is specified, the default well-known port (4304 -- assigned by the IANA) will be used.

## TEMPERATURE SCALE OPTIONS


### \-C \-\-Celsius 


### \-F \-\-Fahrenheit 


### \-K \-\-Kelvin 


### \-R \-\-Rankine
 Temperature scale used for data output. Celsius is the default.

 Can also be changed within the program at _/settings/units/temperature_scale_

## PRESSURE SCALE OPTIONS


### \-\-mbar (default) 


### \-\-atm


### \-\-mmHg 


### \-\-inHg


### \-\-psi 


### \-\-Pa
 Pressure scale used for data output. Millibar is the default.

 Can also be changed within the program at _/settings/units/pressure_scale_ 

## FORMAT OPTIONS
 Choose the representation of the 1-wire unique identifiers. OWFS uses these identifiers as unique directory names.

 Although several display formats are selectable, all must be in  _family-id-crc8_ form, unlike some other programs and the labelling on iButtons, which are _crc8-id-family_ form.

### \-f \-\-format="f[.]i[[.]c]"
 Display format for the 1-wire devices. Each device has a 8byte address, consisting of:

 _f_ family code, 1 byte

 _i_ ID number, 6 bytes

 _c_ CRC checksum, 1 byte

 Possible formats are _f.i_ (default, 01.A1B2C3D4E5F6), _fi fic f.ic f.i.c_ and _fi.c_

 All formats are accepted as input, but the output will be in the specified format.

 The address elements can be retrieved from a device entry in owfs by the  _family, id and crc8_ properties, and as a whole with _address._ The reversed id and address can be retrieved as _r_id_ and  _r_address._

## JOB CONTROL OPTIONS


### \-r \-\-readonly


### \-w \-\-write
 Do we allow writing to the 1-wire bus (writing memory, setting switches, limits, PIOs)? The _write_ option is available for symmetry, it's the default.

### \-P \-\-pid-file "filename"
 Places the PID -- process ID of owfs into the specified filename. Useful for startup scripts control.

### \-\-background | \-\-foreground
 Whether the program releases the console and runs in the _background_ after evaluating command line options. _background_ is the default.

### \-\-error_print=0|1|2|3


 _=0_ default mixed destination: stderr foreground / syslog background

 _=1_ syslog only

 _=2_ stderr only

 _=3_ /dev/null (quiet mode).

### \-\-error_level=0..9


 _=0_ default errors only

 _=1_ connections/disconnections

 _=2_ all high level calls

 _=3_ data summary for each call

 _=4_ details level

 _>4_ debugging chaff

 _--error_level=9_ produces a lot of output

## CONFIGURATION FILE


### -c file | --configuration file
 Name of an **owfs (5)** configuration file with more command line parameters 

## HELP OPTIONS
 See also this man page and the web site http://www.owfs.org

### \-h \-\-help=[device|cache|program|job|temperature]
 Shows basic summary of options.

 _device_ 1-wire bus master options

 _cache_ cache and communication size and timing

 _program_ mountpoint or TCP server settings

 _job_ control and debugging options

 _temperature_ Unique ID display format and temperature scale

### \-V \-\-version
 _Version_ of this program and related libraries.

## TIME OPTIONS
 Timeouts for the bus masters were previously listed in _Device options._ Timeouts for the cache affect the time that data stays in memory. Default values are shown.

### --timeout_volatile=15
 Seconds until a  _volatile _ property expires in the cache. Volatile properties are those (like temperature) that change on their own.

 Can be changed dynamically at  _/settings/timeout/volatile_

### --timeout_stable=300
 Seconds until a  _stable _ property expires in the cache. Stable properties are those that shouldn't change unless explicitly changed. Memory contents for example.

 Can be changed dynamically at  _/settings/timeout/stable_

### --timeout_directory=60
 Seconds until a  _directory _ listing expires in the cache. Directory lists are the 1-wire devices found on the bus.

 Can be changed dynamically at  _/settings/timeout/directory_

### --timeout_presence=120
 Seconds until the _presence_ and bus location of a 1-wire device expires in the cache.

 Can be changed dynamically at  _/settings/timeout/presence_

 **There are also timeouts for specific program responses:**

### --timeout_server=5
 Seconds until the expected response from the **owserver (1)** is deemed tardy.

 Can be changed dynamically at  _/settings/timeout/server_

### --timeout_ftp=900
 Seconds that an ftp session is kept alive.

 Can be changed dynamically at  _/settings/timeout/ftp_

## PERSISTENT THRESHOLD OPTIONS
 These settings control the behavior of **owserver (1)** in granting and dropping persistent tcp connections. The default settings are shown. .PP  In general no changes should be needed. In general the purpose is to limit total resource usage from an errant or rogue client.

### --timeout_persistent_low=600
 Minimum seconds that a persistent tcp connection to **owserver (1)** is kept open. This is the limit used when the number of connections is above _--clients_persistent_low_

### --timeout_persistent_high=3600
 Maximum seconds that a persistent tcp connection to **owserver (1)** is kept open. This is the limit used when the number of connections is below _--clients_persistent_low_

### --clients_persistent_low=10
 Maximum number of persistent tcp connections to **owserver (1)** before connections start getting the more stringent time limitation _--timeout_persistent_low_

### --clients_persistent_high=20
 Maximum number of persistent tcp connections to before no more are allowed (only non-persistent at this point). **owserver (1)** before no more are allowed (only non-persistent at this point).

## DEVELOPER OPTIONS


### --no_dirall
 Reject DIRALL messages (requests directory as a single message), forcing client to use older DIR method (each element is an individual message)

### --no_get
 Reject GET messages (lets owserver determine if READ or DIRALL is appropriate). Client will fall back to older methods.

### --no_persistence
 Reject persistence in requests. All transactions will have to be new connections.

### --pingcrazy
 Interject many "keep-alive" (PING) responses. Usually PING responses are only sent when processing is taking a long time to inform client that owserver is still there. 

## EXAMPLE
 **owserver -p 3001 -d /dev/ttyS0** runs owserver on tcp port 3001 and connects to a physical 1-wire bus on a serial port.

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