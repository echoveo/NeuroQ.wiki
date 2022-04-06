## Manually update firmware for IoT box
1. download OTA package from [OTA-NeuroQ-3.8.3.zip](https://github.com/anylinkcloud/NeuroQ/blob/main/firmware/OTA-NeuroQ-3.8.3.zip) to your local directory
2. SCP OTA-NeuroQ-3.8.3.zip to directory /PageFile on your IoT box at 192.168.101.204 
3. SSH into your IoT box and go to directory /PageFile
4. unzip OTA-NeuroQ-3.8.3.zip
```
unzip OTA-NeuroQ-3.8.3.zip
```
5. go to the newly created directory OTA-NeuroQ-3.8.3 and unzip NeuroQ-3.8.3.zip
```
unzip NeuroQ-3.8.3.zip
```
6. add execution privilege to update.py
```
chmod +x update.py
```
7. update firmware **(don't forget . at the end of the command, otherwise update will fail)**
```
./update.py .
```
8. reboot IoT box
9. Verify update result by logining into IoT box local web UI at 192.168.101.204 and go to page Advanced->Gateway Status. If update is successful, the firmware version should be 3.8.3 as the following:  
![image](https://user-images.githubusercontent.com/16547874/161408525-b459b3e2-ae3c-4c11-9352-eee01aa81206.png)

