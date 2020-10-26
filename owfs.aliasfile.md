NAME
====

**owfs Alias File** - owfs programs alias file

SYNOPSIS
========

An OWFS alias file is specified on the command line:

**owfs -a alias\_file \[other options\]**  
The file name is arbitrary, there is no default alias file used.

USAGE
=====

An alias file can be invoked for any of the OWFS programs ( **owfs (1)
owhttpd (1) owserver (1) owftpd (1)** ) or any of the language bindings
( **owperl (1) owcapi (1) owtcl (1) owphp owpython** ) to set aliases
for 1-wire device serial numbers.

SYNTAX
======

Similar to Unix shell script or perl syntax

Comments  
\# Any *\#* marks the start of a comment  
\# blank lines are ignored

<!-- -->

Options  
**option** **option = value** \# options need a value

DESCRIPTION
===========

1-Wire
------

*1-wire* is a wiring protocol and series of devices designed and
manufactured by Dallas Semiconductor, Inc. The bus is a low-power
low-speed low-connector scheme where the data line can also provide
power.

Each device is uniquely and unalterably numbered during manufacture.
There are a wide variety of devices, including memory, sensors
(humidity, temperature, voltage, contact, current), switches, timers and
data loggers. More complex devices (like thermocouple sensors) can be
built with these basic devices. There are also 1-wire devices that have
encryption included.

The 1-wire scheme uses a single *bus master* and multiple *slaves* on
the same wire. The bus master initiates all communication. The slaves
can be individually discovered and addressed using their unique ID.

Bus masters come in a variety of configurations including serial,
parallel, i2c, network or USB adapters.

OWFS design
-----------

*OWFS* is a suite of programs that designed to make the 1-wire bus and
its devices easily accessible. The underlying principle is to create a
virtual filesystem, with the unique ID being the directory, and the
individual properties of the device are represented as simple files that
can be read and written.

Details of the individual slave or master design are hidden behind a
consistent interface. The goal is to provide an easy set of tools for a
software designer to create monitoring or control applications. There
are some performance enhancements in the implementation, including data
caching, parallel access to bus masters, and aggregation of device
communication. Still the fundamental goal has been ease of use,
flexibility and correctness rather than speed.

Configuration
-------------

**owfs.aliasfile (5)** allows aliases to be set for 1-wire serial
numbers.  
"alias=path-to/alias-file" In the owfs configuration file sets the path
to the alias file.  

OPTIONS
=======

-     
    The alias file should contain a list of aliases one per line in the
    format, serial-number = alias  
    ie. 12.0AB668000000 = office  

  

> -   The serial number is in hexadecimal in any format that owfs
>     accepts
>
>     -   2 dots are optional
>
>     -   CRC8 is optional but must be accurate if specified
>
>     -   Initial / in the path is allowed
>
>     -   hexadecimal upper or lower case
>
> -   The separator between ID and name can be any combination of
>     spaces, tabs and the = sign
>
> -   Empty lines are ignored
>
> -   Bad lines are ignored

  
There are some caveats:  

> -   Only devices can get human readable names, not individual
>     properties.
>
> So in the example above  
>
> 12.0AB668000000 = office  
>
> NOT  
>
> 12.0AB668000000/PIO.B = office
>
>   
>
> -   Alias names can't interfere with "reserved words" like uncached,
>     statistics, alarm...
>
> -   Alias names can't be a directory. E.g no "bedroom/light"
>
> -   Spaces in names might be confusing to some of the programs.
>
> -   Alias files must be specified locally

  
The current design:

> -   Aliases can be initially assigned in the alias file and specified
>     on the command line
>
>     -   Same format: serial\_number = alias\_name
>
>     -   multiple lines allowed
>
>     -   repeats of name or serial numbers allowed, but duplicates will
>         be overwritten
>
> -   The list of currently known alias pairings can be generated
>     dynamically by reading  
>
> /settings/alias/list
>
> -   Alias names can be changed by writing to a device's alias property

  

SAMPLE
======

Here is a sample alias file.  

2C.66FE04000000 = Window  
2C.1B7900000000 = Door  
22.367A03000000 = Vacant\_room  
12.C4DF1F000000 = Hall closet  
81.6B1B24000000 = BusMasterID  
89.BD29C300705E = Light  

SEE ALSO
========

Programs
--------

**owfs (1) owhttpd (1) owftpd (1) owserver (1)** **owdir (1) owread (1)
owwrite (1) owpresent (1)** **owtap (1)**

Configuration and testing
-------------------------

**owfs (5) owfs.aliasfile (5) owtap (1) owmon (1)**

Language bindings
-----------------

**owtcl (3) owperl (3) owcapi (3)**

Clocks
------

**DS1427 (3) DS1904(3) DS1994 (3) DS2404 (3) DS2404S (3) DS2415 (3)
DS2417 (3)**

ID
--

**DS2401 (3) DS2411 (3) DS1990A (3)**

Memory
------

**DS1982 (3) DS1985 (3) DS1986 (3) DS1991 (3) DS1992 (3) DS1993 (3)
DS1995 (3) DS1996 (3) DS2430A (3) DS2431 (3) DS2433 (3) DS2502 (3)
DS2506 (3) DS28E04 (3) DS28EC20 (3)**

Switches
--------

**DS2405 (3) DS2406 (3) DS2408 (3) DS2409 (3) DS2413 (3) DS28EA00 (3)**

Temperature
-----------

**DS1822 (3) DS1825 (3) DS1820 (3) DS18B20 (3) DS18S20 (3) DS1920 (3)
DS1921 (3) DS1821 (3) DS28EA00 (3) DS28E04 (3)**

Humidity
--------

**DS1922 (3)**

Voltage
-------

**DS2450 (3)**

Resistance
----------

**DS2890 (3)**

Multifunction (current, voltage, temperature)
---------------------------------------------

**DS2436 (3) DS2437 (3) DS2438 (3) DS2751 (3) DS2755 (3) DS2756 (3)
DS2760 (3) DS2770 (3) DS2780 (3) DS2781 (3) DS2788 (3) DS2784 (3)**

Counter
-------

**DS2423 (3)**

LCD Screen
----------

**LCD (3) DS2408 (3)**

Crypto
------

**DS1977 (3)**

Pressure
--------

**DS2406 (3) -- TAI8570**

AVAILABILITY
============

http://www.owfs.org

AUTHOR
======

Paul Alfille (paul.alfille@gmail.com)
