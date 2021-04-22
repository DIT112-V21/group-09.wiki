## [Milestone 3](https://github.com/DIT112-V21/group-09/milestone/3)

Retrieve car telemetry results, feedback and data back from the emulator into database to process for the frontend.

Functional Requirements:
* The system shall be able to store data received from emulator
* The website shall be able to access mission result database
* The system shall display data from the emulator on the frontend application
* The system shall display feedback to the user
* The system shall transmit every change made to the emulator on to the frontend application
* The system shall be able to make retrieving telemetry results, feedback and data an option visible on the frontend application
* The system shall store telemetry results, feedback and data from the emulator in a database
* The user shall be able to access the information stored in the database

Non-functional requirements:
* Complete and consistent set data is retrieved from emulator, saved into a database and fully accessible for frontend to process for user feedback
* The system shall display the car telemetry results, feedback and data to the frontend within a time period of 10 seconds maximum set from the action.
* The system shall display accurate and reliable results from the emulator to the frontend application
* The database shall be able to store at least 1 MB of telemetry  results, feedback and data.
* The system shall be able to withstand 1 user at a time
* The system shall display feedback in readable english textformat in time order
* The system shall have a safe connection to the MQTT server where a backup server is set in place in case of breakdown
* The system shall transmit data from the emulator to the MQTT server autonomously while activated by the user
* The system shall transmit data from the emulator to the MQTT server within 1 second after pressing the button

