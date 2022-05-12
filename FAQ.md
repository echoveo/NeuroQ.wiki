## How to disable configuration edit of agent from NeuroQ local UI
To disable configuration edit of agent from NeuroQ local UI, add the following line into `<BasicInfo>` element in file /opt/sdmwebs/web/conf/AnyLink.xml (or using API [/v2/remoteAgent/sendAnylinkXML](https://github.com/anylinkcloud/NeuroQ/blob/main/docs/AnylinkCloud%20RestAPI.md#12-send-agent-configuration-file-anylinkxml-or-moduleconfigxml-to-agent) ) 
```
<DriverConfigUI>0</DriverConfigUI>
``` 

Here’s an example:
```
<AnyLink>
    <WebServer>ON</WebServer>
    <BasicInfo>
        <DriverConfigUI>0</DriverConfigUI>

...
<AnyLink>
```