## [Milestone 3](https://github.com/DIT112-V21/group-09/milestone/3)

Retrieve car telemetry results, feedback and data back from the emulator into database to process for the frontend.

### Summary
It would be in vain if the data being displayed was only accessible and visible for mere seconds. How would one benefit from that unless they had photographic memory? Thankfully, that was not our target audience although we all would benefit greatly if we had that type of memory. That is why we decided to integrate a database into the design. You ask why? The answer is simply to store all the information being passed between the emulator and the user. Traceability, accessibility and controllability. All three are keywords that coin our design. To enable the user to read, modify and update data. To be able to search and sort through data efficiently so that it can be found quick and easily. 

### Highlights
- Store data from the SmartRover in real time to establish traceability and accessibility. 
- Total access to mission result database
- Retrieving telemetry results, feedback and data is an optional activation and accessible tool for users
- All data is stored in a safe and highly reliable manner so that protection is ensured. 

### Description
Milestone 3 was of great importance. It was a milestone were we carefully fine tuned our functionalities. Making them more specialised. Instead of just displaying the data, we wanted to ensure and abide by the aforementioned principles of traceability, accessibility and controllability. We wanted the user to be able to trace back all their activities. When would this come in handy you may ask? Well if you have been assigned a mission task and all of a sudden you find yourself far from the madding crowd. Lost in other words. Then it might come in handy to trace back where something went awfully wrong. 

Not only should the user be able to trace their activities but also have everything accessible in a database.  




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
* The system shall display the car telemetry results, feedback and data to the frontend within a time period of 1 second set from the action.
* The system shall display accurate and reliable results from the emulator to the frontend application
* The database shall be able to store at least 1 MB of telemetry  results, feedback and data.
* The system shall display feedback in readable english textformat in time order

