 .if t .wh -1.3i ^B .nr ^l \n(.l .ad b .de AP .ie !'\\$4'' .TP \\$4 .el \{\ .   ie !'\\$2'' .TP \\n()Cu .   el          .TP 15 .\} .ie !'\\$3'' \{\ .ta \\n()Au \\n()Bu \&\\$1	\\fI\\$2\\fP	(\\$3) .\".b .\} .el \{\  
 .ie !'\\$2'' \{\ \&\\$1	\\fI\\$2\\fP .\} .el \{\ \&\\fI\\$1\\fP .\} .\} .. .de AS .nr )A 10n .if !'\\$1'' .nr )A \\w'\\$1'u+3n .nr )B \\n()Au+15n .\" .if !'\\$2'' .nr )B \\w'\\$2'u+\\n()Au+3n .nr )C \\n()Bu+\\w'(in/out)'u+2n .. .AS Tcl_Interp Tcl_CreateInterp in/out .de BS  
 .mk ^y .nr ^b 1u .if n .nf .if n .ti 0 .if n \l'\\n(.lu\(ul' .if n .fi .. .de BE .nf .ti 0 .mk ^t .ie n \l'\\n(^lu\(ul' .el \{\ .\"	Draw four-sided box normally, but don't draw top of .\"	box if the box started on an earlier page. .ie !\\n(^b-1 \{\ \h'-1.5n'\L'|\\n(^yu-1v'\l'\\n(^lu+3n\(ul'\L'\\n(^tu+1v-\\n(^yu'\l'|0u-1.5n\(ul' .\} .el \}\ \h'-1.5n'\L'|\\n(^yu-1v'\h'\\n(^lu+3n'\L'\\n(^tu+1v-\\n(^yu'\l'|0u-1.5n\(ul' .\} .\} .fi  
 .nr ^b 0 .. .de VS .if !'\\$1'' .br .mk ^Y .ie n 'mc \s12\(br\s0 .el .nr ^v 1u .. .de VE .ie n 'mc .el \{\ .ev 2 .nf .ti 0 .mk ^t \h'|\\n(^lu+3n'\L'|\\n(^Yu-1v\(bv'\v'\\n(^tu+1v-\\n(^Yu'\h'-|\\n(^lu+3n' .sp -1 .fi .ev .\} .nr ^v 0 .. .de ^B .ev 2 'ti 0 'nf .mk ^t .if \\n(^b \{\ .\"	Draw three-sided box if this is the box's first page, .\"	draw two sides but no top otherwise. .ie !\\n(^b-1 \h'-1.5n'\L'|\\n(^yu-1v'\l'\\n(^lu+3n\(ul'\L'\\n(^tu+1v-\\n(^yu'\h'|0u'\c .el \h'-1.5n'\L'|\\n(^yu-1v'\h'\\n(^lu+3n'\L'\\n(^tu+1v-\\n(^yu'\h'|0u'\c .\} .if \\n(^v \{\ .nr ^x \\n(^tu+1v-\\n(^Yu \kx\h'-\\nxu'\h'|\\n(^lu+3n'\ky\L'-\\n(^xu'\v'\\n(^xu'\h'|0u'\c .\} .bp 'fi .ev .if \\n(^b \{\ .mk ^y .nr ^b 2 .\} .if \\n(^v \{\ .mk ^Y .\} .. .de DS .RS .nf .sp .. .de DE .fi .RE .sp .. .de SO

## "STANDARD OPTIONS"


 .nf .ta 4c 8c 12c .ft B .. .de SE .fi .ft R

 See the \\fBoptions\\fR manual entry for details on the standard options. .. .de OP

 .nf .ta 4c Command-Line Name:	\\fB\\$1\\fR Database Name:	\\fB\\$2\\fR Database Class:	\\fB\\$3\\fR .fi

 .. .de CS .RS .nf .ta .25i .5i .75i 1i .. .de CE .fi .RE .. .de UL \\$1\l'|0\(ul'\\$2 .. .HS table tk .BS Owtcl \- OWFS library access commands for Tcl

## SYNOPSIS
 \fBpackage \fBrequire \fBow .sp \fBow\fI \fIoption \fR?\fIarg ...\fR? .sp \fB::OW::init\fI \fIinterface \fR?\fIinterface ...\fR? \fR?\fIarg ...\fR?  
 \fB::OW::finish  
 \fB::OW::isconnect  
 \fB::OW::get\fI \fR?\fIpath\fR? \fR?\fIarg ...\fR?  
 \fB::OW::put\fI \fIpath \fR?\fIvalue\fR?  
 \fB::OW::isdirectory\fI \fIpath  
 \fB::OW::isdir\fI \fIpath  
 \fB::OW::exists\fI \fIpath \fR

## DESCRIPTION


### 1-Wire
 _1-wire _ is a wiring protocol and series of devices designed and manufactured by Dallas Semiconductor, Inc. The bus is a low-power low-speed low-connector scheme where the data line can also provide power.

 Each device is uniquely and unalterably numbered during manufacture. There are a wide variety of devices, including memory, sensors (humidity, temperature, voltage, contact, current), switches, timers and data loggers. More complex devices (like thermocouple sensors) can be built with these basic devices. There are also 1-wire devices that have encryption included.

 The 1-wire scheme uses a single  _bus master_ and multiple _slaves_ on the same wire. The bus master initiates all communication. The slaves can be  individually discovered and addressed using their unique ID.

 Bus masters come in a variety of configurations including serial, parallel, i2c, network or USB adapters.

### OWFS design
 _OWFS_ is a suite of programs that designed to make the 1-wire bus and its devices easily accessible. The underlying principle is to create a virtual filesystem, with the unique ID being the directory, and the individual properties of the device are represented as simple files that can be read and written. .PP  Details of the individual slave or master design are hidden behind a consistent interface. The goal is to  provide an easy set of tools for a software designer to create monitoring or control applications. There  are some performance enhancements in the implementation, including data caching, parallel access to bus  masters, and aggregation of device communication. Still the fundamental goal has been ease of use, flexibility and correctness rather than speed.

### owtcl
 **owtcl (3)** is a Tcl extension that provides an interface to OWFS. The underlying interface to the 1-wire bus is identical to  **owfs (1)** (filesystem view) and  **owhttpd (1) ** web server interface. Only the top layer has been modified to return native Tcl data.

## COMMANDS
 Performs one of several operations, depending on \fIoption\fR. The legal \fIoption\fRs (which may be abbreviated) are:

 \fBow open \fIarg ...\fR Connect to 1-wire adapter or \fIowserver\fR. \fIarg ...\fR defines a way of connection to the 1-wire bus.  
 The full set of initialization args is extensive. They correspond roughly to the command line args of **owfs (1)** **owhttpd (1)** and **owftpd (1)** 

 \fBow close Close connection to 1-wire bus or owserver. 

 \fBow version\fR ?\fI-list\fR? Return version of the owtcl and owlib/ 

 \fBow opened Return 1 if connected to 1-wire adapter or \fIowserver\fR, otherwise 0. 

 \fBow error\fR \fIlevel\fR \fIvalue\fR Set debug options. See **owfs (5)** 

 \fBow error\fR \fIprint\fR \fIvalue\fR Set debug options. See **owfs (5)** 

 \fBow get\fR \fIpath\fR \fR?\fI-list\fR? Returns contents of OWFS directory as the list if path contains name OWFS directory. If path is name of OWFS file, returns of contents of this file. For files *.ALL returns a values list.  

 \fBow put \fIpath \fR\fIvalue\fR Puts \fIvalue\fR in OWFS file indicated in \fIpath\fR. For files *.ALL use a value list. 

 \fBow isdirectory \fIpath If \fIpath\fR is the directory return 1. Otherwise return 0. 

 \fBow isdir \fIpath Synonym of \fBow isdirectory 

 \fBow set \fIpath Creates a new \fBow\fR-like command with root in the \fIpath\fR. A new command allows options \fIget\fR, \fIput\fR, \fIisdirectory\fR, \fIisdir\fR and \fIset\fR.  

## LOW-LEVEL COMMANDS
 The following low-level commands are possible:

 \fB::OW::init \fIinterface \fR?\fIinterface ...\fR? \fR?\fIarg ...\fR? Connect to 1-wire adapter or \fIowserver\fR. \fIinterface\fR and \fIarg ...\fR defines a way of connection to the 1-wire bus.  
 The full set of initialization options is extensive. They correspond roughly to the command line options of **owfs (1)** **owhttpd (1)** and **owftpd (1)** 

 \fB::OW::finish Close connection to 1-wire bus or owserver. 

 \fB::OW::isconnect Return 1 if connected to 1-wire adapter or \fIowserver\fR, otherwise 0. 

 \fB::OW::get \fR?\fIpath\fR? \fR?\fI-list\fR? Returns contents of OWFS directory as the list if path contains name OWFS directory. If path is name of OWFS file, returns of contents of this file. For files *.ALL returns a values list. If path is not defined, contents of root OWFS directory come back. 

 \fB::OW::put \fIpath \fR?\fIvalue\fR? Puts \fIvalue\fR in OWFS file indicated in \fIpath\fR. For files *.ALL use a value list. If /fIvalue\fR is not defined, puts a empty string. 

 \fB::OW::isdirectory \fIpath If \fIpath\fR is the directory - return 1. Otherwise return 0. 

 \fB::OW::isdir \fIpath Synonym of \fB::OW::isdirectory 

 \fB::OW::exists \fIpath If \fIpath\fR is exists - return 1. Otherwise return 0. 

## EXAMPLE
 .CS package require ow  ow open \-d /dev/ttyS0 \-t 60  set save_templow [ow get /28.86BF80000000/templow] ow put /28.86BF80000000/templow 10  set room_sensor [ow set /28.86BF80000000] $room_sensor put temphigh 50  set room_temp [$room_sensor set temperature] set current_temp [$room_temp get] .CE 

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
 Serg Oskin (serg@oskin.ru) .sp  