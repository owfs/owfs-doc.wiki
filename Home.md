Welcome to the owfs-doc wiki!

This is just a test to see how well Githubs wiki support works.

Here is a page link: [Introduction](Introduction)

And this is an image of two DS1995 devices:

![ DS1995-small](/owfs/owfs-doc/raw/master/DS1995-small.png)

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
