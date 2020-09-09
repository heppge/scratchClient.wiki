Scratch does not allow direct interfacing to hardware.
For scratch Version1.4, as available on RaspberryPi raspbian, the 'Remote Sensor Protocol' allows to attach
hardware modules to scratch.
When activated, scratch acts as a server on port 42001 and clients can connect to this socket.

Scratch acts as a server for the 'remote sensor protocol' /rsp/ . Clients can connect to the server. Clients do not need to be located on the same computer as scratch, but could also be remote on a network.
The sensor protocol is generally usable on different computer platforms, and not limited to Raspberry Pi.
The Raspberry Pi offers easy to be attached GPIO (general purpose Input Output), which leads to simple
and low cost implementations.
The data exchange are broadcast events from scratch to client, sensor-updates from scratch to client and
sensor-updates from client to server. Sensor-updates are similiar to broadcasts, but carry an addititional
value.
Broadcasts are used for simple commands like 'start' or 'stop'.
Sensor-updates are used to carry additional values like voltage measurements, speed values, or pin state
like '0' or '1'.
There are some client implementations available for this protocol. See /simon/ and /silent/, there are many if you search the net.
For an afterschool workschop for 7th class programming novices, I needed a flexible approach to have
hardware attached to scratch.
The available implementations are either too specialized, or lack some flexibility in configuration.
The code provided here is based on code from /simon/, which was basically reorganized.
The implementation has the following goals:
<ul>
<li> Modularization of Software (server connection, data model, configuration)</li>
<li>Configuration in XML for various adapter-settings; versioning of config files.</li>
<li>GUI for monitoring and simulation on non-Raspberry environments</li><li>some documentation</li>
<li>dynamic mapping of broadcast names and variable names to the scratch world</li>
<li>GPIO-Numbering is BCM related.</li>
<li>on the backend, use Rpi.GPIO library, but allow for exchange with other libraries.</li>
</ul>
Performance was not a primary goal. If you need to squeeze out a few cpu-cycles, then head for a C++
based implementation.

/simon/ see http://cymplecy.wordpress.com/2013/04/22/scratch-gpio-version-2-introduction-for-beginners<br/>
/silent/ „SILENT: un’interfaccia tra Scratch e LEGO NXT“, Luca Zenatti<br/>
/rsp/ see https://en.scratch-wiki.info/wiki/Remote_Sensors_Protocol