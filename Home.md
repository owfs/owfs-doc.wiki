# OWFS :: 1Wire® File system

Welcome to the owfs-doc wiki!

## What is OWFS

OWFS is an easy way to use the powerful 1-wire system of Dallas/Maxim.

### Core components
It consists of several main components:
* owserver
* OWFS
* owhttpd
* owftpd
* owshell

A typical usage of owfs involves using <b>owserver</b> to talk to the hardware, with the other services,  owhttpd, owfs, owftpd, and owshell communicating with owserver to read/write data. 

For a walk-through of how this works and how to set it up, please see:
* OWFS usage
* OWFS installation
* OWFS man pages

### Language Modules
* owperl
* owcapi
* owpython
* ownet
* ...

## What is 1Wire®

Dallas/Maxim manufactures a line of sensors for various applications (see below for list). The sensors are designed to operate on a multi-drop network, many using parasitic power. Each devices is addressed using a unique 64-bit ROM, encoded with its type and function. This makes creating and extending multi-function networks relatively painless.

A summary of 1Wire devices/networks:
* Inexpensive devices, simple wiring, parasitic power
* Unique addresses, individually addressable
* USB, serial and i2c adapters
* Mature technology, consulting and aftermarket support
* iButton steel sealed devices
* 3rd-party designs that extend the proprietary device families

## 1Wire Devices

1Wire sensors comprise myriad functionalities. For a complete list, see the [1Wire Device List](1Wire Device List).

Some examples:
* Low-cost digital temperature sensors (see the ever-popular DS18B20)
* Memory (read/write, read-only, combinations)
* Thermocouple temperature
* Humidity
* RTD (via 3rd party)

Here is an image of two DS1995 devices in the popular iButton format:

![ DS1995-small](/owfs/owfs-doc/raw/master/DS1995-small.png)

## 1Wire Adapters

Here is a page link: [Introduction](Introduction)


### OWFS host adapter/driver options.
<table>
<tr>
  <th>Userspace low level driver</th>
  <td colspan="2" />
  <td>libusb<sup>1)</sup></td>
  <td colspan="2">libusb+libftdi<sup>1)</sup></td>
  <td colspan="11" />
</tr>
<tr>
  <th rowspan="2">Kernel</th>
  <td rowspan="2">w1 subsystem<sup>2)</sup></td>
  <td colspan="2">w1&nbsp;subsystem<sup>3)</sup></td>
  <td colspan="2">serio subsystem<sup>4)</sup></td>
  <td rowspan="2" colspan="5">serio subsystem</td>
  <td rowspan="2">parport<br />subsystem</td>
  <td rowspan="2" colspan="5">network subsystem</td>
</tr>
<tr>
  <td >I<sup>2</sup>C subsystem</td>
  <td colspan="3">USB subsystem</td>
</tr>
<tr>
  <th>Onewire host adapters</th>
  <td>GPIO<br />DS1WM<br />Matrox</td>
  <td>DS2482-100<br />DS2482-101<br />DS2482-800<br />DS2483</td>
  <td>DS9490R<br />DS9490S<br />DS2490</td>
  <td>USB9097</td>
  <td>LinkUSB</td>
  <td>LINK<br />LINK12<br />LINK45<br />LinkHUB</td>
  <td>HA7E<br />HA7S</td>
  <td>HA5</td>
  <td>DS9097U<br />DS2480</td>
  <td>DS9097E<br />passive RS232 adapters</td>
  <td>passive parport adapters<sup>5)</sup></td>
  <td>LinkHubE</td>
  <td>HA7NET</td>
  <td>OW-SERVER-ENET</td>
  <td>ser2net</td>
  <td>xport</td>
</tr>
</table>
<sup>1)</sup>optional.
<sup>2)</sup>only available with the Linux kernel.
<sup>3)</sup>optional, libusb not needed when used.
<sup>4)</sup>optional, libusb+libftdi not needed when used.
<sup>5)</sup>not supported.
