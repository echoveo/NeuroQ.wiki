# 1. Terminology  
**Driver:** Driver is a dynamically loaded component (.so file in Linux) of AnyLink IoT agent, which is responsible for communicating with field devices. There&#39;re two types of drivers in AnyLink IoT agent, one is task driver and the other is normal driver. The difference is that one instance of the normal driver can only process data for one device, while one instance of a task driver can process data for multiple devices.

**Driver version:** Starting from agent version 3.7.21, we introduced a new feature in which the agent automatically downloads a specific version of driver from the AnyLink cloud if the driver is not present in the AnyLinkIoT box. This feature requires the configuration of attribute `version` in the `driver` element. If attribute `version` is not configured, agent will NOT automatically download the driver from AnyLink Cloud even if the driver is not present in the box.

# 2. How to Auto Download Driver to the IoT box from AnyLink Cloud  
  AnyLink Agent can download a specific version of the driver from AnyLink Cloud automatically when it's configured in the ModuleConfig.xml by adding ***version*** attribute of the ***driver*** element as below (for ***Task drivers***, specify the driver version in the ***TaskDriver*** element. ). AnyLink Agent will use the existing driver in the IoT box if the version attribute is not specified.  
### Sample Configuration for Device driver:
```
  <driver n="IDrv.Custom:libDSerialFwd" config="127.0.0.1;1000" id="1" version="1.0.0">
```
### Sample Configuration for Task driver:
```
<TaskDriver>
  <driver n="T.IDrv.Task:libTMX200" config="/dev/ttyUSB0;9600;None;8;1;5000" id="1" version="1.0.3">
</TaskDriver>
```

# 3. How to Manually Deploy Driver to the IoT box using SSH
It's always recommended to use auto download driver feature available in the AnyLink IoT box. But in case the driver is not available in the AnyLink Cloud, you can always manually deploy the driver to the IoT box.  
Here's an example we deploy libDSerialFwd.so.1.0.0 into IoT box manually:
1. SSH into IoT box
2. Go to directory /opt/agent
```bash
  cd /opt/agent
``` 
3. Copy driver file into /opt/agent using SCP tool (i.e. WinSCP, BitVise, etc)
4. Remove libDSerialFwd.so if the file already exists
5. Create symbolic link to libDSerialFwd.so.1.0.0
```
  ln -s libDSerialFwd.so.1.0.0 libDSerialFwd.so
```
6. Reboot IoT box
7. Send new configuration file to IoT box via AnyLink Cloud RESTAPI : [/remoteAgent/sendAnylinkXML](https://github.com/anylinkcloud/NeuroQ/blob/main/docs/AnylinkCloud%20RestAPI.md#12-send-agent-configuration-file-anylinkxml-or-moduleconfigxml-to-agent)

# 4. How to Manually Deploy ModuleConfig.xml to the IoT box using SCP
1. SCP file ModuleConfig.xml to replace /opt/agent/ModuleConfig.xml
```bash
scp ModuleConfig.xml root@192.168.101.204:/opt/agent
```
2. SCP file ModuleConfig.xml to replace /opt/sdmwebs/web/conf/config.xml
```bash
scp ModuleConfig.xml root@192.168.101.204:/opt/sdmwebs/web/conf/config.xml
```
3. Reboot IoT box

# 5. Available Drivers
## 5.1 RS232 serial port data forwarding driver  
* Driver name: libDSerialFwd  
* Version: 1.0.0  
* File: [libDSerialFwd.so.1.0.0](https://github.com/anylinkcloud/NeuroQ/blob/main/drivers/libDSerialFwd.so.1.0.0)
* Hardware interface: USB (via USB to RS232 cable with FTDI chip) or RS232  
* Driver function: forward data to AnyLink Cloud when 1) time_out configured in the driver is reached or 2) it received buffer-full of data (32k bytes).  
* Sample configuration:
```xml
<model n="{DeviceModel}" id="1">
  <device n="{DeviceName}" id="1" ip="192.168.1.1" type="rs232">
    <driver n="IDrv.Custom:libDSerialFwd" config="/dev/ttyUSB0;9600;N;8;1;2000">
      <commDataItems>
        <dataItem id="2" n="data" alias="data" freq="10000" config="1" type="s" rw="0" report="1" />
      </commDataItems>
    </driver>
  </device>
</model>
```
Configure string definition for the driver:   
``` 
hardware_device;baud_rate;parity;data_size;stop_bits;time_out
```
Sample Configure String:  
```
config="/dev/ttyUSB0;9600;N;8;1;2000"
```

## 5.2 RS232 serial port command driver  
* Driver name: libTetraSerialCmd  
* Version: 1.0.3  
* File: [libTetraSerialCmd.so.1.0.3](https://github.com/anylinkcloud/NeuroQ/blob/main/drivers/libTetraSerialCmd.so.1.0.3)
* Hardware interface: USB (via USB to RS232 cable with FTDI chip) or RS232  
* Driver function: establish serial connection to device RS232 port with specified parameters and send serial command to device from AnyLink Cloud via REST API call ([/control/device](https://github.com/anylinkcloud/NeuroQ/blob/main/docs/AnylinkCloud%20RestAPI.md#5-send-ascii-command-to-rs232))  
* Sample configuration:  
“type” attribute for <device> element and “config” attribute for <driver> element are for information only, they require non-empty values.   
```xml
<model n="Http2Serial" id="1">
  <device n="Http2Serial1" id="1" ip="192.168.1.1" type="RS232">
    <driver n="IDrv.Custom:libTetraSerialCmd" config="RS232">
      <commDataItems/>
    </driver>
  </device>
</model>
```
* How driver works:
Serial port communication flow chart:  
![image](https://user-images.githubusercontent.com/16547874/159818814-7020f8b7-08e2-4b94-b09e-2b06093959cc.png)

Each AnyLink Cloud REST API call ([/control/device](https://github.com/anylinkcloud/NeuroQ/blob/main/docs/AnylinkCloud%20RestAPI.md#5-send-ascii-command-to-rs232)) can contain multiple commands. libTetraSerialCmd driver will sequentially execute each of the command in the call. Driver will establish a new serial connection for each of the command and finish the sequence as in the diagram above. 

Buffers in RS232 serial port communication:  
![image](https://user-images.githubusercontent.com/16547874/159953976-e6d90ced-4be9-4f2f-9c77-c72f2a0179f7.png)

**Note:** It is extremely important to set the **res_len** parameter in the ([/control/device](https://github.com/anylinkcloud/NeuroQ/blob/main/docs/AnylinkCloud%20RestAPI.md#5-send-ascii-command-to-rs232)) API call so it can contain the full response from the command. Otherwise, the response will be cut off and may spill into the response for the next command. 

Useful links for serial port communication:
1. [serial-communication](https://learn.sparkfun.com/tutorials/serial-communication/all)
2. [Serial Terminal Basics ](https://learn.sparkfun.com/tutorials/terminal-basics/all)


## 5.3 GPIO driver  
* Driver name: libDGPIO 
* Version: 1.1.0  
* File: [libDGPIO.so.1.1.0](https://github.com/anylinkcloud/NeuroQ/blob/main/drivers/libDGPIO.so.1.1.0)
* Hardware interface: GPIO, resource ID for DI1 is 77, DI2 is 23  
* Driver function: collect data from GPIO interface   
* Sample configuration:  
"type" attribute for `device` element is for information only, it requires a non-empty value.  
"config" attribute for `dataitem` element contains the resource ID for the hardware interface. 77 for DI1 and 23 for DI2. **in** means it's for input. 
```xml
<model n="gpio">
  <device n="gpio-001" id="1" ip="192.168.1.1" type="gpio">
    <driver n="IDrv.Custom:libDGPIO" config="" id="1">
      <commDataItems>
      <dataItem id="1" n="DI1" config="77;in" type="b" rw="0" freq="30000" report="2" alias="DI1-77" />
      <dataItem id="2" n="DI2" config="23;in" type="b" rw="0" freq="30000" report="2" alias="DI2-23" />
      </commDataItems>
    </driver>
  </device>
</model>
```

## 5.4 Modbus driver  
* Driver name: libDModbus 
* Version: 1.4.3  
* File: [libDModbus.so.1.4.3](https://github.com/anylinkcloud/NeuroQ/blob/main/drivers/libDModbus.so.1.4.3)
* Hardware interface: Ethernet or Serial Port  
* Driver function: collect data from Modbus slaves via TCP/RTU  
* Sample configuration:  
"type" attribute for `device` element is for information only, it requires a non-empty value.  
"ip" attribute for `device` element is the IP address of the Modbus device.  

"config" attribute for `driver` element contains the communication parameter talking to Modbus slave  
  * Modbus TCP: TCP;IP_Address;Port  i.e. `TCP;192.168.1.101;502`  
  * Modbus RTU: RTU;serial_port;baud_rate;parity;data_bit;stop_bit   
i.e. `/dev/ttyO1;9600;None;8;1`   

"config" attribute for `dataItem` element contains the following information:  
  * station_id;function_code;address;calculation;data_type;read/write;endianess    
    * station_id: station id of the modbus device
    * function_code: modbus function code
    * address: an integer with range 0-65535  
    * calculation: a decimal used to multiply by the value read from Modbus  
    * data_type: supported types: BOOLEAN BYTE WORD DWORD FLOAT DOUBLE  
    * read/write: 1 is read and write; 0 is read only  
    * endianess: 0 - big endian; 1 - little endian  
  i.e. `1;3;1;1;WORD;1;0`  

```xml
<model n="Modbus" id="1" >
  <device n="Modbus" id="1" ip="192.168.101.22" type="tcp">
    <driver n="IDrv.Custom:libDModbus" config="tcp;192.168.101.22;502" id="1">
      <commDataItems>
        <dataItem id="1" n="d1" alias="" config="1;3;0;1;WORD;0;0 " type="a" rw="0" freq="5000" report="1" />
        <dataItem id="2" n="d2" alias="" config="1;3;1;1;WORD;0;0 " type="a" rw="0" freq="5000" report="1" />
      </commDataItems>
    </driver>
  </device>
</model>

```

## 5.5 ADC driver  
* Driver name: libdADC 
* Version: 1.1.1  
* File: [libdADC.so.1.1.1](https://github.com/anylinkcloud/NeuroQ/blob/main/drivers/libdADC.so.1.1.1)
* Hardware interface: A1 or A2 Port  
* Driver function: collect data from current (0-20mA) or voltage (0-5v) input and convert it to a digital value  
* Sample configuration:  
"type" attribute for `device` element is for information only, it requires a non-empty value.  
"ip" attribute for `device` element is the IP address of the Modbus device.  

```xml
  <model n="ADC" id="2" d="IDrv.Custom:libdADC" config="60" devicedriver="libdADC">
    <device n="ADC" id="2" ip="192.168.1.1" type="test">
      <driver n="IDrv.Custom:libdADC" config="" id="5">
        <commDataItems>  
        <dataItem id="1" n="adc0" config="/sys/devices/qpnp-vadc-8/mpp4_vadc" type="a" rw="0" freq="30000" report="2" alias="input1" />
        <dataItem id="2" n="adc1" config="/sys/devices/qpnp-vadc-8/mpp6_vadc" type="a" rw="0" freq="30000" report="2" alias="input2" />
        </commDataItems>
      </driver>
    </device>
  </model>

```