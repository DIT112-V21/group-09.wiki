## [Milestone 2](https://github.com/DIT112-V21/group-09/milestone/2)

Being able to send MQTT commands from the front end website to the current SMCE-gd emulator and manually control the car.

Functional Requirements:
- The system shall be able to send commands from the front end website to the emulator in order to control the SmartRover 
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