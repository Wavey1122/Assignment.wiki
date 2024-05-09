 Implementation

Introduction

TODO: Describe the system implemented (Describe the dataset. Are there any known issues? Describe any configuration data).
The open data source designed to find parks and green areas typically consists of a database or collection of datasets that include geographic and metadata information.

Dataset Description
- **Content**: The dataset will include information about location coordinates, park names, types of green spaces (national parks, urban parks, nature reserves, playgrounds, gardens, etc.), facilities available (playgrounds, sports areas, picnic spots, etc.), and additional metadata like area size, hours of operation, and accessibility features.
- **Sources**: The data will be sourced from Bristol city council, public contributions. OpenStreetMap (OSM), USGS, and various government websites 
- **Format**: These datasets are usuaformat like CSV, JSON, GeoJSON, or shapefiles.

### System Implementation
- **Geographic Information System (GIS)**: A GIS application will be implemented to store, manage, and visualize the geographic data.
- **API**: An API will be created to allow easy access to the data by third parties, enabling them to query for specific parks or regions.
- **User Interface**: A web application will be developed for end-users to search for parks, filter results based on facilities, and visualize green areas on a map.


### Known Issues
1. Data Accuracy and Timeliness: Inconsistent updates can result in outdated or inaccurate information.
2. **Incomplete Data**: Some parks or green areas may be missing due to limited participation or irregular data collection.
3. **Standardization**: Variability in data formats and terminologies across sources can make integration challenging.
4. **Privacy Concerns**: Sharing too much information can raise privacy concerns, especially if crowdsourced data contains sensitive or personal information.

### Configuration Data
1. **Coordinate System**: The geographic data must adhere to a specific coordinate reference system for consistency, like WGS 84 or NAD83.
2. **Data Schema**: Clearly defined data schema with fields like park name, type, coordinates, facilities, and opening hours.
3. **API Configuration**: Limits on API requests per minute/hour, access tokens, and data filtering capabilities.
4. **Map Visualization**: Styling configurations, default viewports, map layers, and points of interest selection filters.

This setup provides a basic yet flexible framework for managing an open dataset on parks and green areas, although specific implementations may vary.

## Project Structure
TODO: Provide an outline of the project folder structure and the role of each file within it.
provide a table listing the number of jslint warnings/reports for each module.

## Software Architecture
TODO: Describe the major components of your architecture. Are any particular architectural styles being used?


### Major Architectural Components
1. **Data Layer**
   - **Database**: Stores all the data related to parks and green spaces, including their geographic locations, amenities, and operational information. May use a spatial database like PostGIS.
   - **GIS Processing**: A component or module that handles geographic data processing, conversion, and management using GIS tools.

2. **API Layer**
   - **REST API Server**: Serves as an interface between the backend data and the frontend application. Provides endpoints to search, filter, and retrieve park data.
   - **Authentication Service**: Manages user authentication and authorizes access to the API.

3. **Frontend Layer**
   - **Web Application**: A web-based UI allowing users to search and browse for parks and green spaces, view details, and get recommendations.
   - **Mobile Application**: A mobile app for a more tailored user experience on smartphones.

4. **Data Ingestion Layer**
   - **Data Scraper/Crawler**: Automatically collects new data from government websites, public APIs, or crowdsourced data submissions.
   - **Data Pipeline**: Cleans, transforms, and uploads the data into the database after quality checks.

5. **Analytics & Reporting**
   - **Reporting Tools**: Offers visualization and statistical reports based on the collected data.
   - **Recommendation Engine**: Suggests parks based on user preferences and historical data.

### Architectural Style
- **Microservices**: The architecture will be implemented using microservices, where each component is a self-contained service communicating over REST APIs. This ensures modularity and scalability.
- **Layered Architecture**: It follows a layered pattern with clear separation between data, API, and frontend layers, promoting loose coupling and clear responsibilities.
- **Event-Driven Architecture**: For the data ingestion layer, an event-driven approach ensures new data triggers ingestion and processing automatically.
- **GIS-Centric**: Incorporates GIS tools for accurate geospatial data processing and querying.

This structure facilitates easy management, testing, and deployment while enabling future scalability and maintenance.
## Bristol Open Data API

TODO: Document each query to Bristol Open Data

Query to List All Parks
URL: GET /api/v1/parks
Parameters:
limit: Optional, number of results per page.
offset: Optional, index from where to start results.

Query to Search Parks by Facilities
URL: GET /api/v1/parks/search
Parameters:
facility: Facility type to filter parks (e.g., "Playgrounds", "Hiking Trails").
limit: Optional, results per page.
offset: Optional, index to start results.

Query to Retrieve Park Details by ID
URL: GET /api/v1/parks/{park_id}
Path Parameter: {park_id}, the unique identifier for a specific park.

[UML Class diagrams representing JSON query results](![](file:///C:/Users/User/Downloads/DALL%C2%B7E%202024-05-09%2001.10.54%20-%20Create%20a%20simplified%20UML%20class%20diagram%20for%20an%20open%20data%20system%20to%20find%20parks%20and%20green%20areas.%20Include%20only%20the%20Park%20class%20with%20attributes%20like%20id%20(int).webp)images/class1.png)
TODO: Repeat as necessary
