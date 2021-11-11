ProtocolWhisperer organizes data points into tags. Tags are named in data sources. Tags can be monitored, converted to other protocols, logged, or all of the above.

### Basic Modbus TCP to Ethernet/IP bridge
* Set up a modbus [data source](https://github.com/SciFiDryer/ProtocolWhisperer/wiki/Data-Sources)
* Set up an Ethernet/IP (CIP) [data destination](https://github.com/SciFiDryer/ProtocolWhisperer/wiki/Data-destinations)
* Start the bridge

The data will be updated when the bridge retrieves data. The rest interval controls how often data points are retrieved.

### Basic data logging with SQLite

* Set up a [data source](https://github.com/SciFiDryer/ProtocolWhisperer/wiki/Data-Sources)
* Download the [SQLite JDBC connector](https://github.com/xerial/sqlite-jdbc/releases) and move the jar file to the plugins folder
* Set up a datalog with the data source tag