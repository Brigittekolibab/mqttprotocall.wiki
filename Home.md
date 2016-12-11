
# MQTT PROTOCALL 
Mqtt means:  Message Queuing Telemetry Transport

in basic terms this means that one device can communicate to many devices and many devices can communicate with one device. This process is used for small devices. 

Our objective: After the instruction, hopefully your raspberry pi can communicate with another raspberry pi.
There are 4 roles in Mqtt communication.

1.	The publisher: the initial device that relays the message to communicate with the subscriber

2.	The Topic: is the realm in which the publisher and the subscriber have the ability to communicate

3.	The subscriber: Receives the message

4.	The broker: the broker works like a post office- for the ease of our simple instruction we will (possibly) eliminate the broker

# What you need to set up:

1.	Your raspberry pi

2.	A friend with a raspberry pi

3.	A windows laptop or computer

4.	a way to connect your raspberry pi to the same wifi internet as your computer

5.	The program: puTTy configuration- to communicate with the raspberry pi


# For setup:

Open up PuTTy using the IP address of your raspberry pi 

Type: cd mosquito (gets you into mosquito directory)

Then Type: wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key (downloads the file saving it into the directory

Then type: sudo apt-key add mosquitto-repo.gpg.key (which gives you administrative power to add to our mosquito)

The type: cd /etc/apt/sources.list.d/ (which brings us to a new directory)

Then type:  sudo wget http://repo.mosquitto.org/debian/mosquitto-jessie.list (gives administrative power to save this “Jessie list” into the directory)

When you are prompted to continue type: Y (for yes) this gives permission to send and receive messages 

Then type: sudo apt-get install mosquitto git python-pip (many people had problems during this step, if you have problems, continue without mosquito which is our broker.)

 These are the steps you would use to continue if the broker had been working:

service mosquitto status
	ps -ef | grep mosq
	netstat -tln | grep 1883
sudo pip install paho-mqtt

To bring us back to the directory you need to be in type: cd /home/pi/mosquitto

Type: git clone https://github.com/pradeesi/MQTT_Broker_On_Raspberry_Pi (downloads this file)

Then type: cd MQTT_Broker_On_Raspberry_Pi (this brings us to the broker directory enabling us to become publisher or subscriber)

Then type: nano  publisher.py (this give us administrative privileges to become publisher)

In publisher.py: you will have different variables in different colors. Here you will create a topic. In the 
MQTT_TOPIC= section you will create a topic name that the subscriber will also use. This places you in the same “chat room”

Then in: MQTT_MSG = you are able to type your message. Ex. “Hello!”

Now Exit using Ctrl X.

When prompted to save type: Y

Now type: nano subscriber.py (this makes you the subscriber)

The multicolored screen will come back as file: subscriber.py

There, make sure the topic is the same as the subscriber who you are subscribing to
Now by typing: Ctrl X

And typing Y to save after being prompted you would be about to communicate with another raspberry pi
After when you type:

python subscriber.py

python  publisher.py

you will be subscribing to the Topic

# conclusion
using these steps it should be possible to communicate with another device.
We did not end up using a broker
remember that right click is a way to paste
remember to connect a pi to the computer the wires need to be

red: on the first pin
black wire: on the third pin
white wire: on the 4th pin
green wire: on the 5th pin
