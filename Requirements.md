 As a pet parent I want to find parks and green spaces in case i would like to take my pet for a walk.
      As a outdoor event manager i want to find parks and green spaces in case i would an need an area to host ooutdoor events.

### Actors
TODO: List and describe the actors/users for this product.
Actors: Environmentalists,pet parents and outdoor event managers.

### Use Cases
TODO: Describe each use case (at least one per team member).
    Give each use case a unique ID, e.g. UC1, UC2, ...
    Summarise these using the use-case template below.

| TODO: USE-CASE ID e.g. UC1, UC2, ... | TODO: USE-CASE NAME | 
| -------------------------------------- | ------------------- |
| **Description** | TODO: As a outdoor event manager i want to find my a park for an outdoor event |
| **Actors** | TODO: Outdoor event manager |
| **Assumptions** | TODO: Browser supports geo-location
| **Steps** | TODO: 1. Opt to view table of parks and green spaces
                  2. Request Permission to access user location
                  3.Give permission to access user location 
                  4. Get nearest parks and green spaces from database
                  5.View table of neasrest bike pumps  |
| **Variations** | The browser does not support geo-location |
| **Non-functional** | The service should run on Chrome |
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