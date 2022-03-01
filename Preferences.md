When opening the `Preferences` in the `Ribbon`, the center of the GUI shows the different general settings for the GUI.
  
<img src="https://github.com/IMTEK-FreiStat/FreiStat-GUI/raw/main/Wiki/Assets/Preferences.JPG" width="800">  

The following settings can be configured through this overview:
- Low performance mode: Enable/ Disable low performance mode
- Low performance mode latency: Define update interval in ms if Low performance mode is enabled
- WLAN mode: Enable/ Disable WLAN mode
- Server IP: IP of the device the GUI is running on
- Server Port: Port of the device the GUI is running on
- Client IP: IP of the FreiStat
- Client Port: Port of the FreiStat
  
The preferences are saved in the following location:
```
EXECUTIONPATH_OF_THE_GUI\preferences
```
  
The data inside the preferences file is saved as a list:
```Python
[['pGLPM', 0], ['pGLPML', '1'], ['pWM', 0], ['pSIP', '192.168.1.2'], ['pSPO', '20001'], ['pCIP', '192.168.1.1'], ['pCPO', '20000']]
```
