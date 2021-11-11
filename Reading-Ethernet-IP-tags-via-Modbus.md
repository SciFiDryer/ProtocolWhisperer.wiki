ProtocolWhisperer allows bridging of Ethernet/IP tags to Modbus registers. This is useful for sending Allen-Bradley data to Modbus capable devices without purchasing additional hardware.

### Setting up a Modbus Slave bridge with 1 tag

* Go to data sources and select the "CIP Read Tag" driver. Click Add.
![](https://github.com/SciFiDryer/ProtocolWhisperer/blob/master/docs/datasource1.png)
* Click configure next to the driver you just created.
![](https://github.com/SciFiDryer/ProtocolWhisperer/blob/master/docs/datasource2.png)
* Add the IP address and slot number of the Ethernet/IP device.
* Click add tag.

![](https://github.com/SciFiDryer/ProtocolWhisperer/blob/master/docs/datasource3.png)
* The CIP Tag is the tag in the Ethernet/IP device. The Tag is the ProtocolWhisperer tag assignment. They can be the same.
* Click OK

![](https://github.com/SciFiDryer/ProtocolWhisperer/blob/master/docs/datasource4.png)
* Go to data destinations.
* Select "To Modbus Master" as the driver and click add.
![](https://github.com/SciFiDryer/ProtocolWhisperer/blob/master/docs/datadestination1.png)
* Click configure next to the driver you just created.
![](https://github.com/SciFiDryer/ProtocolWhisperer/blob/master/docs/datadestination2.png)
* Set the node ID and port of the Modbus slave to be created.
* Click add tag.
* Select the tag that was created in data sources to link to.
* Enter the register group, register number, and data type.
* Click OK.

![](https://github.com/SciFiDryer/ProtocolWhisperer/blob/master/docs/datadestination3.png)
* Go to general and click start bridge
* The data from the Ethernet/IP device is now accessible over Modbus.