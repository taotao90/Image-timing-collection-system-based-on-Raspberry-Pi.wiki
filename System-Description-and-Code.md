一、System Function
1. The camera takes photos and saves them to the system memory card> 
2. Collect the current GPS position information and current power information embed it into the captured image
3. Send photos with location information to the designated mailbox
4. The system starts up at a fixed time interval to execute the above procedures, and then shut down
5. The system parameters can be modified by sending mail
6. The system can charge the battery through the solar panel

二、System Image
![systemimage](https://user-images.githubusercontent.com/79480858/108919551-29851600-766e-11eb-951d-42baec3a0090.jpg)

三、Mian Hardware List
1. Raspberry Pie Zero
2. SIM7600X 4G & LTE Cat-1 HAT
3. Pisugar 2

四、System Code
1.  [Collect GPS information and embed images.py](https://github.com/taotao90/Image-timing-collection-system-based-on-Raspberry-Pi/blob/main/Collect%20GPS%20information%20and%20embed%20images.py)
2. [Power on and power off regularly.sh](https://github.com/taotao90/Image-timing-collection-system-based-on-Raspberry-Pi/blob/main/Power%20on%20and%20power%20off%20regularly.sh) 
3. [Send mail to modify system parameters.py](https://github.com/taotao90/Image-timing-collection-system-based-on-Raspberry-Pi/blob/main/Send%20mail%20to%20modify%20system%20parameters.py) 
4. [Send photos with location information to the designated mailbox.py](https://github.com/taotao90/Image-timing-collection-system-based-on-Raspberry-Pi/blob/main/Send%20photos%20with%20location%20information%20to%20the%20designated%20mailbox.py) 
5. [Take photos and save them to the system.py](https://github.com/taotao90/Image-timing-collection-system-based-on-Raspberry-Pi/blob/main/Take%20photos%20and%20save%20them%20to%20the%20system.py) 