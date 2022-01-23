# NEED STATEMENT

## Project Name
_**Enabled smart doors for monitoring body temperature and face mask detection**_

![](![IOT 1](https://user-images.githubusercontent.com/97141604/150688187-b3055586-927a-454e-92b7-d7d1759f6063.jpg))

## Requirements

### Software Requirements

1. **TensorFlow :** 
                   
TensorFlow is a machine learning software library that is open source and free. It was created to perform large numerical computations without regard for deep learning. This TensorFlow can be used for a variety of activities, but it is primarily focused on deep neural network inference and training. TensorFlow also supports traditional machine learning. Google's TensorFlow is a Python library that allows for quick numerical computation. Deep learning models are either generated directly using TensorFlow, which is also a base library, or they are created to simplify the process by using wrapper libraries built on top of TensorFlow. TensorFlow enables the creation of dataflow graphs and structures to determine how the data flows through the graph by receiving inputs as a multi-dimensional tensor array. It allows building a flow chart for these inputs which is carried out on the one end and is performed on the other.

2.  **Putty :** 
                 
Putty is an open-source software that provides both serial console and software transfer for network files. . It supports a wide range of network protocols, such as SCP, Telnet, SSH, rlogin, and a crude socket connection which can also be connected to a serial port. Putty is a terminal emulator which enables users to access the Raspberry Pi command-line interface from any laptop or desktop device. SSH (secure shell) is used for this, which opens a terminal window on the laptop or device that can be used to send commands to the Raspberry Pi and retrieve data from it before sending it to the computer. Putty itself has the main Ikey file format, known as ppk. Raspberry Pis are commonly used as stand-alone, lightweight network computers. Raspberry Pi is wired to the same local network as the remote computer. On the Raspberry Pi, SSH is enabled which is supported by default in some Raspberry Pi distributions, but it can be configured again later using the Raspi-config tools.

3. **Virtual Network Computing Viewer:** 
                                        
VNC is a graphical desktop sharing application that lets us monitor the desktop interface of one machine with another computer or mobile device remotely. The VNC viewer transmits to the VNC server with a mouse, keyboard, or touch case, receiving updates back on the display. Working directly on the Raspberry Pi is not always convenient. You may also want to include a remote control from another device to work on it. VNC uses Real VNC, which is used with the Raspberry OS. It comprises VNC Viewer, which allows users to remotely access a Raspberry with desktop, and a VNC server enables to monitor the Raspberry Pi remotely. It must be enabled first before using the VNC server. The VNC server provides the users with wireless monitoring to the Raspberry graphical desktop, which enables communication. However, the VNC server can be used to access the graphic remote if the Raspberry is headless and doesn't have a graphic screen.

### Hardware Requirements 

1. **Raspberry Pi:** 
                 
![](![Rasberry PI](https://user-images.githubusercontent.com/97141604/150688240-a684e979-5625-441e-a3dc-61eeaad1e15e.jpg))
     
The Raspberry Pi is a low-cost tiny computer that connects to a computer monitor or television and operates with a regular keyboard and mouse as shown in Fig 1 [8]. It is a handy little gadget that focuses on teaching people of all ages about scripting languages like Scratch and Python. It can perform all the functions of a desktop computer, such as internet surfing and viewing greater-definition clip, worksheets, and playing games. It has been used in several digital devices, including tweeting birdhouses, music machines, and detectors, as well as weather stations and infrared cameras since it is capable of interacting with the outside environment.

2. **Raspberry Pi Camera:** 
                         
 ![](![Rasberry PI Cam](https://user-images.githubusercontent.com/97141604/150688311-3058c8e6-f388-4f7d-8f79-33dc0077bc4a.jpg))

An 8-megapixel sensor Pi Camera of Raspberry is used in this project. This camera module consists of 1080p30, 720p60, and 640 × 480p90 video support and support resolution of 3270 × 2444 pixels resolution. Fig 2 shows a Raspberry Pi camera module. It has a fixed lens and a Sony IMX219 image sensor that was specifically made for the R Pi as an add-on board. The Pi module is linked to the RPi through one of the board's little ports on the top part, and it also makes use of the specialized CSI gui, which is specifically made for camera connectivity.

3. **IR Sensor:** 
            
![](![IR Senser](https://user-images.githubusercontent.com/97141604/150688388-b5582d6b-6682-479a-aaf1-045d2999aafe.jpg))

Infrared sensors are used to count and monitor the number of people who enter and leave the room. The IR sensor's operating voltage is 5VDC, and the I/O pins are 5V and 3.3V compatible. It comes with a variety of options. An IR Sensor that features a built ambient light sensor and a mounting hole, as well as an adjustable sensing range of up to 20cm.

4. **Temperature Sensor:** 
                     
![Temp senser](https://user-images.githubusercontent.com/97141604/150688404-fda47e8e-a425-4db2-9cbc-99aa9928c34d.jpg)

The temperature sensor (MLX90614) acts as an infrared non-contact temperature reader that reads the temperature without contacting them. Above Photo shows MLX90614 temperature sensor. Both the Signal ASSP and the IR Sentiment Detector Chip are in the same TO-39(is a type of 'metal can' (also known as 'metal header') package for semiconductor devices.). The thermometer's noise reducer amplifier, with a 17-bit ADC, and powerful DSP efficient unit is used which helps in achieving more correctness. The sensor does have a digital System Management Bus (SMBus) output, with PWN which has been factory calibrated and prepared. A 10-bit PWN is programmed to continuously broadcast the recorded temperature of approximately -19 to 130°C with an outcome resolved up to 0.15°C.

5. **Servo Motor:** 
             
![servo Meter](https://user-images.githubusercontent.com/97141604/150688415-e6cbf62d-555e-45cf-9ea4-c69439f3dcd7.jpg)

A servo motor is used to demonstrate the opening and closing of the main door. Above Photo shows a diagram of a Servo Motor [7], that produces velocity and torque based on the voltage and the amount of current supplied. It also works as a part of a closed-loop system providing velocity and torque as commanded from the servo controller with a feedback device to close the loop.

## Working Principle

The system can monitor an individual's body temperature and can perform face mask detection. The count of the people inside the room will be shown when the facemask detector model is loaded. When an individual passes through the IR sensor, it will proceed to the next level only if the people count inside the room is less than the defined limit. Then the temperature sensor detects their body temperature, and if it is less than the set limit, the Pi cam activates and checks if they are wearing a mask. The door automatically opens if the mask is detected and the count goes up by one; otherwise, the person is not allowed and the count stays the same. Similarly, if another person passes through the IR sensor, it tests their body temperature; if they meet all of the requirements, the count increases by one, and they will be allowed. The count increases until the maximum limit is reached; once the maximum limit is reached, the door will not open. When an individual moves through the exits, the 2nd IR sensor senses them, the door opens, and the count is reduced by one. An alert system is integrated into the system by use of the espeak library, a text-to-speech platform that generates a voice notification that informs a person who is not wearing a facemask if the body temperature is high and if the number of people exceeds the maximum set limit. The below Table shows the results of the test case of different scenarios.

|IR Count| Temperature Check| Mask Detection| Door open\close|
|--------|------------------|---------------|----------------|
|Count<10|Temp<39.c|Mask Detected| Open|
|Count>10|Temp<39.c|Mask Detected| Closed|
|Count<10|Temp>39.c|Mask Detected| Closed|
|Count<10|Temp<39.c|Mask Not Detected| Closed|

## Links 

https://www.sciencedirect.com/science/article/pii/S2666285X21000996#tbl0004
















