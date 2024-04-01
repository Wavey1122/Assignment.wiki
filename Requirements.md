 ### User stories
TODO: As a pet parent I want to find parks and green spaces in case I would like to take my pet for a walk.
      As a outdoor event manager I want to find parks and green spaces in case I would an need an area to host outdoor events.

### Actors
TODO: List and describe the actors/users for this product.
Actors: Environmentalists, pet parents and outdoor event managers.



| TODO: USE-CASE ID e.g. UC2,| TODO: Outdoor Event Manager | 
| -------------------------------------- | ------------------- |
| **Description** | TODO: As a outdoor event manager I want to find my a park for an outdoor event |
| **Actors** | TODO: Outdoor event manager |
| **Assumptions** | TODO: Browser supports geo-location
| **Steps** | TODO: 1. Opt to view table of parks and green spaces
                  2. Request Permission to access user location
                  3.Give permission to access user location 
                  4. Get nearest parks and green spaces from database
                  5.View table of nearest parks and green spaces   |
| **Variations** | The browser does not support geo-location |
| **Non-functional** | The service should run on Chrome |
| **Issues** | TODO: OPTIONAL - List of issues that remain to be resolved |


| TODO:  UC1, | TODO: USE-CASE N | 
| -------------------------------------- | ------------------- |
| **Description** | TODO: As a organiser of a outdoor walking group i am looking for a park|
| **Actors** | TODO: Browser supports geo-location |
| **Assumptions** | TODO: Browser supports geo-location
| **Steps** | TODO: Opt to view table of parks and green spaces
                  2. Request Permission to access user location
                  3.Give permission to access user location 
                  4. Get nearest parks and green spaces from database
                  5.View table of nearest parks and green spaces |
| **Variations** | TODO: The browser does not support geo-location |
| **Non-functional** | TODO: The service should run on Chrome |
| **Issues** | TODO: OPTIONAL - List of issues that remain to be resolved | 


TODO: Your Use-Case diagram should include all use-cases.

![Insert your Use-Case Diagram Here](images/use-case.png)

## Software Requirements Specification
### Functional requirements
FR1: The system shall get user geo-location from navigator.geolocation
FR2: The system shall get nearest parks and green spaces 
FR3: The system wont show nearest parks and green spaces on a map 

### Non-Functional Requirements
NFR1:It should display up to 10 of the nearest parks and green spaces on one page(usability)
NFR2:It must assume a sensible default on a browser with no user geolocation(reliability)
NFR3:The listed parks and green spaces should be no further than 1 mile from the environmentalist(usability)
NFR4:The App should work on Android(Portability)