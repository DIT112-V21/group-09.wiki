## [Milestone 2](https://github.com/DIT112-V21/group-09/milestone/2)

Milestone 2 was were our efforts were designated to creating and establishing a communication gateway via MQTT by keeping bandwidth requirements to a minimum, reducing update rates to mere seconds, maximising bandwidth along with establishing remote sensing and control. Perfectly suitable for our project both in terms of technicality and with resembling a close to real life experience which is something that runs through our entire work. 

The gateway for sending data and commands between the SmartRover and the frontend website is something which uniquely identifies our project. The design model of client/server which [MQTT](https://mqtt.org/) is based upon is well beyond suitable for our application where it allows us to utilise all of its benefits to maximise the user experience. Making our application fast, efficient and highly reliable and safe. Thus centralising all the decision making to the user. 

![Manual Control](https://user-images.githubusercontent.com/69873607/119181656-326d6400-ba72-11eb-9acc-670752fbd86d.png)


Everything from steering the SmartRover, assigning mission tasks, choosing what to display on the frontend application to activating any of the desired and inbuilt functionalities. 

[]
Being able to send MQTT commands from the front end website to the current SMCE-gd emulator and manually control the SmartRover.

Functional Requirements:
- The system shall be able to send commands from the front end website to the emulator 
- The system shall allow for the User to control the SmartRover manually
- The system shall allow for the User to set the SmartRover to drive autonomously
- The system shall allow for control with buttons
- The system shall allow for control with text commands
- The system shall allow for the user to control the speed of the SmartRover
- The system shall allow for the user to control the direction of the SmartRover


Non-functional requirements:
* The system shall have a safe connection to the MQTT server where a backup server is set in place in case of breakdown
* The system shall transmit data from the emulator to the MQTT server autonomously while activated by the user
* The system shall transmit data from the emulator to the MQTT server within 1 second after pressing the button
* The buttons shall be easily identified by the User
* The different functions for the buttons shall be easily understood by the User
* The text commands shall be easy to understand for the User
* The system shall allow for the User to easily connect to the MQTT server