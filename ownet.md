 **ownet** , **(libownet)** - easy C-language 1-wire interface to the owserver protocol

## SYNOPSIS
 **libownet** library to link with your program

### Handle
 **OWNET_HANDLE**  
 Handle to each owserver connection

### Initialization
 **OWNET_HANDLE OWNET_init( const char * ** _owserver_tcp_address_and_port _ **)**  
 Associate an  **owserver (1)** tcp/ip address with a handle.

### Directory listing
 **int OWNET_dirlist( OWNET_HANDLE ** _owserver_handle _ **, const char * ** _onewire_path_ **, char ** ** _comma_separated_list _ **)**  
 Create a comma-separated list of directory elements.

 **int OWNET_dirprocess( OWNET_HANDLE ** _owserver_handle _ **, const char * ** _onewire_path_ **, void (*** _dirfunc_ **) (void *, const char *), void * ** _passed_on_value _ **)**  
 **void ** _dirfunc_ **( void *** _passed_on_value_ **, const char *** _directory_element_ **)**  
 Apply function  _dirfunc_ to each directory element, along with an arbitrary passed_on_value.

### Get data
 **int OWNET_read( OWNET_HANDLE ** _owserver_handle _ **, const char * ** _onewire_path_ **, const char ** ** _return_string_ **)**  
 Read a value (of specified size) from a 1-wire device.

 **int OWNET_lread( OWNET_HANDLE ** _owserver_handle _ **, const char * ** _onewire_path_ **, const char ** ** _return_string_ **, size_t ** _size_ **, off_t ** _offset_ **)**  
 Read a value (of specified size and offset) from a 1-wire device.

 **int OWNET_present( OWNET_HANDLE ** _owserver_handle _ **, const char * ** _onewire_path_ **)**  
 Check if a 1-wire device is present.

### Set data
 **int OWNET_put( OWNET_HANDLE ** _owserver_handle _ **, const char * ** _onewire_path_ **, const char * ** _value_string_ **, size_t ** _size_ **)**  
 Write a value (of specified size) to a 1-wire device.

 **int OWNET_lwrite( OWNET_HANDLE ** _owserver_handle _ **, const char * ** _onewire_path_ **, const char * ** _value_string_ **, size_t ** _size_ **, off_t ** _offset_ **)**  
 Write a value (of specified size and offset) to a 1-wire device.

### Close
 **void OWNET_close( OWNET_HANDLE ** _owserver_handle _ **)**  
 Close the connection to a particular owserver.

 **void OWNET_closeall( void )**  
 Close all open owserver connections.

 **void OWNET_finish( void )**  
 Close all open owserver connections and free all memory.

### Temperature scale
 **void OWNET_set_temperature_scale( char ** _temperature_scale_ **)**  
 **char OWNET_get_temperature_scale( void )**  
 Set and retrieve the temperature scale used for all communications.

### Device format
 **void OWNET_set_device_format( const char * ** _device_format_ **)**  
 **const char * OWNET_get_device_format( void )**  
 Set and retrieve the 1-wire device serial number format used for all communications.

## FUNCTIONS


### OW_init
 _OW_init_string_ offers the full flexibility of the **owfs (1)** and **owhttpd (1)** command line.

 _Arguments_ Can be as simple as jus the device name, a full parameter specification. One or more device names (includes tcp, serial, usb...) and command line switches. See **owfs (1)** for full syntax.

 _Returns_ 0 for success. \-1 on error and _errno_ will be set. _OW_finish_ does not need to be called if _OW_init_ fails.

 _Sequence_ One of the _init_ functions must be called before accessing the 1-wire bus. _OW_finish_ is optional.

### OW_init_args
 _OW_init_args_ offers the full flexibility of the **owfs (1)** and **owhttpd (1)** command line.

 _Arguments_ One or more device names (includes tcp, serial, usb...) and command line switches. See **owfs (1)** for full syntax. Unlike _OW_init_string_ the arguments are in argv/argc format.

 _Returns_ 0 for success. \-1 on error and _errno_ will be set. _OW_finish_ does not need to be called if _OW_init_ fails.

 _Sequence_ One of the _init_ functions must be called before accessing the 1-wire bus. _OW_finish_ is optional.

### OW_get
 _OW_get_ is used to get directory listings and file contents. The results are put in a dynamically allocated buffer.

 _Arguments_ _path_ is the path to the directory or file (property). _*buffer_ returns a pointer to a buffer containing the directory (comma separated) or value. _buffer_length_ returns the length of the value/string in _buffer_

 _Returns_ number of bytes on success. \-1 on error (and _errno_ is set).

 _Sequence_ One of the _init_ functions must be called before accessing the 1-wire bus. _OW_finish_ is optional.

 _Important note_ _buffer_ is allocated ( with malloc ) by _OW_get_ but must be freed in your program. See **malloc (3)** and **free (3)**

### OW_lread
 _OW_lread_ is used to read 1-wire memory chips. Think of it as a combination of _lseek_ and _read_ It allows random-access to the memory, specifying location and length. Unlike _OW_get_ directories cannot be obtained and the buffer must be pre-allocated rather than allocated by the routine. _buffer_ must be at least _size_ length.

 _Arguments_ _path_ is the path to the file (property). _buffer_ is the (pre-allocated) memory area where the value will be placed. _size_ is the length of bytes requested. _offset_ is the position in file to start reading.

 _Returns_ number of bytes on success. \-1 on error (and _errno_ is set).

 _Sequence_ One of the _init_ functions must be called before accessing the 1-wire bus. _OW_finish_ is optional.

### OW_put
 _OW_put_ is an easy way to write to 1-wire chips.

 _Arguments_ _path_ is the path to the file (property). _buffer_ is the value to be written. _buffer_length_ is the length of the value _buffer._ _Returns_ number of bytes on success. \-1 on error (and _errno_ is set).

 _Sequence_ One of the _init_ functions must be called before accessing the 1-wire bus. _OW_finish_ is optional.

### OW_lwrite
 _OW_lwrite_ is the companion of _OW_lread._ It allows writing to arbitrary positions in 1-wire memory. Think of it as a combination of _lseek_ and _write._ _buffer_ must be at least _size_ length.

 _Arguments_ _path_ is the path to the file (property). _buffer_ is the data to be written. _size_ is the length of bytes to be written. _offset_ is the position in file to start writing.

 _Returns_ number of bytes on success. \-1 on error (and _errno_ is set).

 _Sequence_ One of the _init_ functions must be called before accessing the 1-wire bus. _OW_finish_ is optional.

### OW_finish
 _OW_finish_ cleans up the _OWFS_ 1-wire routines, releases devices and memory.

 _Arguments_ None.

 _Returns_ None

 _Sequence_ _OW_finish_ is optional since cleanup is automatic on program exit.

## "DESCRIPTION"


### 1-Wire
 _1-wire _ is a wiring protocol and series of devices designed and manufactured by Dallas Semiconductor, Inc. The bus is a low-power low-speed low-connector scheme where the data line can also provide power.

 Each device is uniquely and unalterably numbered during manufacture. There are a wide variety of devices, including memory, sensors (humidity, temperature, voltage, contact, current), switches, timers and data loggers. More complex devices (like thermocouple sensors) can be built with these basic devices. There are also 1-wire devices that have encryption included.

 The 1-wire scheme uses a single  _bus master_ and multiple _slaves_ on the same wire. The bus master initiates all communication. The slaves can be  individually discovered and addressed using their unique ID.

 Bus masters come in a variety of configurations including serial, parallel, i2c, network or USB adapters.

### OWFS design
 _OWFS_ is a suite of programs that designed to make the 1-wire bus and its devices easily accessible. The underlying principle is to create a virtual filesystem, with the unique ID being the directory, and the individual properties of the device are represented as simple files that can be read and written. .PP  Details of the individual slave or master design are hidden behind a consistent interface. The goal is to  provide an easy set of tools for a software designer to create monitoring or control applications. There  are some performance enhancements in the implementation, including data caching, parallel access to bus  masters, and aggregation of device communication. Still the fundamental goal has been ease of use, flexibility and correctness rather than speed.

### libowcapi
 **libowcapi (1)** is an encapsulation of the full **libow** library for C programs.

 **libowcapi (1)** allows a C program to use _OWFS_ principles (consistent naming scheme, multiple adapters, devices, and compatibility) directly from a C program. There are analogous modules for other programming languages:

 _C_ libowcapi

 _perl_ owperl

 _php_ owphp

 _python_ owpython

 _tcl_ owtcl

## EXAMPLE
 /* Simple directory listing -- no error checking */  
 #include <ownetapi.h>  
 char * buf;  
 size_t s ;  
 OWNET_init("localhost:4304");  
 OWNET_dirlist("/",&buf,&s) ;  
 printf("Directory %s\n",buf);  
 free(buf);  
 OWNET_finish() ;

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