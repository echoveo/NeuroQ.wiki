## 1. How to use USB2RS232 cable on one NeuroQ to connect to RS232 on another NeuroQ
![image](https://user-images.githubusercontent.com/16547874/169197658-54137370-ecdd-4003-8619-f8f63aa3936b.png)  Figure 1  

![image](https://user-images.githubusercontent.com/16547874/169197706-8a3de6f7-a3a3-4cd6-8079-56af05741045.png)  Figure 2  



## 2. How to disable configuration edit of agent from NeuroQ local UI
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