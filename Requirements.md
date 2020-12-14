# Project requirements

The objective of the project is to produce a single visualisation of various sensors located around the university campus. We consider all sensors to run on Raspberry Pi devices. For the purpose of this project, data will mostly be randomly generated as opposed to queried.

### Project specifics

* Participants: The people involved in this project are myself (Mihnea Maldaianu) and my supervisor (Jeremy Singer). All the decisions and development is up to me, while my supervisor will provide me with feedback and guidance.

* Status: On-going

* Release: initial target is a prototype phase that demonstrates the capability of a basic, yet functioning, version of the end product. All the infrastructure will be set in this stage, along with a strong base to build new features upon. Deadline for this phase is mid-December when the first deadline is due. The aim is to finish developing in January and focus on writing the dissertation.  

### Goals

* Develop a web application capable of producing a single visualisation of data
* The information must be displayed clearly eg with the use of graphs, charts, tables etc
* The application must be easy to navigate
* The application must be scalable, as to comfortably support a few thousand concurrent users 
* The application must be able to support data originating from real sensors

### Background and strategic fit

Recent advances in IoT technology, such as wireless communication, have led several cities adopt an IoT approach to reduce the costs of administering the city by automating certain tasks, better monitoring and managing their available resources. The concept of a smart campus is derived from successful implementations of IoT in cities, and their results would be similar: smart campus could help improve student experience, assist staff with time-consuming tasks and reduce maintenance spending. University of Glasgow is undertaking a £1 billion campus development programme, and with the proved benefits of urban IoT, a functioning smart campus would not be only an idea. Everyone would be able to access information available within the app, but it is expected that the majority of users will be part of the university's community (staff and students, approx 40,000)

### Assumptions

* All sensors/ IoT nodes run on Raspberry Pi devices.
* All required computation is resolved on the Raspberry Pi - only the end result is sent
* The sensor network is already set and does not need implementation - for this reason the dashboard will use mock data

### User stories
(more information will be available soon)

| # | Description | Priority | Notes |
| --- | --- | --- | --- |
| 1 | Boyd Orr Building | MUST HAVE | <ul><li>L2: Lecture halls 221 and 222 : temperature, humidity, number of present people, time of measurement</li><li>L7: CS Labs: BO715, BO720, BO706 : temperature, humidity, available seats, time of measurement</li><li>L10: CS Lab: BO1028: temperature, humidity, available seats, time of measurement</ul> |
| 2 | Library | MUST HAVE | <ul><li> All levels: temperature, humidity, available seats, time of measurement</l1><li> L4 Jura and Islay labs: temperature, humidity, available seats, time of measurement</li></ul> |
| 3 | Parking Spaces | MUST HAVE | <ul><li>various locations: available spaces, time of measurement</li></ul>
| 4 | QMU (CS) | MUST HAVE | <ul><li> QMU CS Study Zone: temperature, humidity, available seats, time of measurement</li></ul> |
| 5 | Societies | SHOULD HAVE | <ul><li> various societies: event name, event time, venue</li></ul> |
| 6 | QMU | COULD HAVE | <ul><li> Bistro, Quodos, Jim's Bar: temperature, humidity, number of present people, time of measurement </li></ul> |
| 7 | GUU | COULD HAVE | <ul><li> Kitchen, Beer Bar, Hive, Billiards Hall: temperature, humidity, number of present people, time of measurement </li></ul> |

### Wireframes
![Library wireframe](https://github.com/Mihnea7/SmartCampus/blob/main/img/wireframe-lib.png)

### Not doing

* Data collection - although the project briefly demonstrates how data is collected and how it interacts with other components, it is not the goal of the project and most data will be randomly generated


