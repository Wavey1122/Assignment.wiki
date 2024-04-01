## Test Plan
TODO: 

User Interface Testing:

Input Validation: Make sure that the user may enter a variety of queries, such as city names, park names, event dates, and so on.
Search Functionality: Manually search for parks using various parameters such as location, size, and facilities, and ensure that appropriate results are returned.

Map Integration: If there is a map component, ensure that it accurately displays parks and their locations.
Error Handling: Enter erroneous or incomplete information and see if the system provides you with suitable error messages.
Compatibility Testing:

To ensure compatibility and responsiveness, run the program on various platforms (PCs, tablets, cell phones) and browsers.

Scenario Testing:


Create various scenarios, such as searching for a park with specific facilities (e.g., restrooms, picnic spaces), searching for a park within a given distance of a specified place, and so on, and ensure that the system delivers accurate results.
Performance Testing:


Test the system's response time when looking for parks, especially when dealing with a huge dataset.
Requests permission to access user location
 
| Use-Case ID | Requirement ID | Test Case | Status 

|  TF1.1 | UAT | Requests permission to access user location | 1.User clicks "Find on Map"
                                                               2.Confirmation box appears, requesting permission|

|  TF1.3 | UAT | Map centred on user location | 1.User clicks "Find on Map"
                                                 2.User grants permission
                                                 3.Map appears centred on user location |

| TF1.4| UAT | Markers added to the map for each tool station | 1.User clicks "Find on Map"
                                                                2.User grants permission
                                                                3.Map shows markers for each tool station in the area |

| TNF1.1 | UAT | Defaults to Bristol City Centre | 1. User clicks "Find on Map" |
                                                   2.User denies permission
                                                   3.Map centred on Bristol City Centre |

|  TNF1.5a | UAT | The app should respond to the user within 5 seconds  | 1. User clicks "Find on Map" 
                                                                          2. Maps appear on 5 seconds |

|  TNF1.5b | UAT | The app should respond to the user within 5 seconds | 1. User clicks "Find by type"
                                                                         2. Table appears by 5 seconds |

|  TNF1.6 | UAT | The app should work on Chrome and Safari browsers  | 1. Perform all test on Chrome/Safari |

|  TNF1.8 | UAT | The data should be up to date and less than one year old | 1.Confirm last update on Bristol Open data |

| Use-Case ID | Requirement ID | Software module | Test case ID | Status |

| UC1 | FR1.1  | index.html  | TF1.1 | Pass |

| UC1 | FR1.3  | map.html  | TF1.3 | Pass |

| UC1 | FR1.4 | map.html  | TF1.4 | Pass |

| UC1 | NFR1.1 | map.html  | TNF1.1 | Pass |

| UC1 | NFR1.5 | map.html  | TNF1.5a | Pass |

| UC1 | NFR1.5 | table.html  | TNF1.5b | Pass |

| UC1 | NFR1.6 | ALL  | TNF1.6 | Pass |



