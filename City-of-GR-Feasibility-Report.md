**Interactive Parking Locator Feasibility Study**
Quinn Meagher | Atone Joryman | Gabriel Fountain

**Overview**
Team City of GR seeks to create a web-based solution to allow Grand Rapids citizens to monitor downtown parking. This will feature an interactive map implemented with modern navigation and a mobile friendly design. The core functionality revolves around the integration of various city parking vendor APIs for current parking information which is then coupled with modern map visualization libraries. Additionally this will feature a dashboard to help Parking Management Services make informed operational decisions. The main component of this project is the web application but our team will also be using a hybrid mobile development framework to allow for deployment as a cross-platform mobile application. We will be working hand in hand with the city to deliver a product that will positively impact parking flow and city operational decisions.

**Languages**
The front-end will be built using Typescript which is an open-source language maintained by Microsoft. Typescript is a superset of the Javascript and allows for the static typing of variables. The back-end component will be built using C# which is an object oriented multi-purpose language that is commonly used for APIs. C# has a good history in web development and continues to add new functionality related to web applications. Both of these languages have lots of available documentation and community support owing to their popularity.

As with any web development solution this also involves HTML for the display and CSS/SCSS for styling.

**Frameworks, Libraries, APIs**
Both the front-end and back-end components of our project will feature strong frameworks on top of their respective languages. This allows us to take advantage of the strongest feature of the languages while increasing functionality in their desired role. 

For the front-end we will be using Angular 8 to create a modern single page application and an interactive map visualization experience. In addition to Angular 8 we will be focusing on the Nebular library for layout and Leaflet for the map visualization.

For the back-end we will be using .NET Core 2.2 which is a cross platform managed computer software framework. This adds functionality for web servers and complex data manipulation. Often this is combined with an object relational mapper and a database.

Additionally we will be contacting the various parking APIs that make up the city’s current parking Infrastructure to get current parking data. Primary this consists of four APIs, Passport, Flowbird, VEOCI, and Socrata. Passport is used in the city’s MOTU parking payment application. We will be using Flowbird to access data on the available parking spots within the city. The data is sourced directly from on-street kiosks managed in Grand Rapids. VEOCI handles any information related to meter reservation such as extended construction or service work. Lastly we will be using the city’s SOCRATA open digital portal to obtain the list and locations for all meters and zones in the city.

**Code Repository Organization**
For Source Code Management our group will be using Sourcetree. Sourcetree is a modern GUI for Git which allows for detailed visualization for code changes and history. Our project is hosted on Quinn Meagher’s Github account. This repository includes both our API and our SPA. Branches will be created and will be primary labelled by feature. As refactoring occurs we will inevitably need to touch up code from previous sprints which will use bug and todo branch notation. There will be a new branch per user story which will allow us proper separation of concerns when using Source Code Management software. Any merges into master will require a manual code review via a pull request and will need to be properly attended to on ZenHub.

**Potential Database Usage**
We have access to a wealth of data from the vendor APIs which allows us the flexibility to utilize a microservices pattern. Due to this access a database does not appear to be needed at this time. If a location is selected some data might be pulled from individual servers for information such as available spots or enforcement times. We reserve the right to implement a database in the future if the project requirements necessitate its functionality. 

**System Organization**
![image](https://user-images.githubusercontent.com/33142528/70653861-45e09280-1c23-11ea-940d-3023336680de.png)
In the above diagram we can see the source of our data lies in the vendor APIs we will be accessing. The backend component will handle the ingress of parking data and process everything into a neat package that our front-end can understand. Input from the front-end will be sent to the API and be used to make additional requests from the vendor APIs.

**Protocols**
The main protocol our project requires is HTTP(HyperText Transfer Protocol)HTTP is an application protocol for distributed, collaborative, hypermedia information systems. This is the standard for most web traffic and allows us to receive and send appropriately encrypted data. We will use this for all communications between backend and front end.

Additionally we will use JSON to retrieve and encode the data for use in both data processing and visualization. JSON stands for JavaScript Object Notation and is an open-standard file format consisting of key–value pairs and array notation. JSON is very popular in data processing and is the standard for HTTP communication.

**Development Settings and Environment**
Each of our team members leads a busy life so much of our development setting will be remote. We do plan on using the allotted work days to meet in person to get updates and receive additional guidance. Our sponsor has also scheduled a weekly stand up on Mondays at 2 pm. During this meeting we will share our updated project and discuss future requirement implementation.   

Visual Studio 2017 will be the primary development environment. This is a popular IDE and contains robust functionality for managing a solution and locally hosting our back-end components.

For the front-end we will be using Visual Studio Code. This is a source-code editor developed by Microsoft for Windows, Linux and macOS. It has excellent support for debugging, syntax highlighting, intelligent code completion, snippets, and code refactoring. Many of the extensions for front-end development can improve our quality of life and speed up development.
To help us test our back-end we will be using Postman. This is an API testing tool which will aid us in the documentation and validation of our API. Our team will be able to build and share a suite of tests that can be added to and refined.

**Non-Trivial Requirements**
Data Centralization
This requirement deals with our data source. We will be requesting data from different city vendor APIs. The integration with these datasets are a critical piece of our solution.

API - ParkingController
Our back-end only needs to implement a single controller for core map visualization. This will handle all of the data processing which will then be packaged up for use by the front-end. In the future we hope to have additional controllers for trivial requirements.

Single Page Application - Parking Visualization Dashboard
This will be the main visualization component of our solution. Using the interactive mapping library Leaflet we will create an overlay to to display current Grand Valley Parking information.

Mobile Application - Wrapper for Angular Application
In order to meet the timeline and requirements we are employing a hybrid development framework to allow for a shared code base between our Android and IOS applications. This will use our web application as a base with custom native landing pages and a wrapper to pack everything into a mobile friendly format.

**User Interface**

![image](https://user-images.githubusercontent.com/33142528/70653951-6b6d9c00-1c23-11ea-91de-c1c0d3dba933.png)

![image](https://user-images.githubusercontent.com/33142528/70654026-8809d400-1c23-11ea-99f4-5bfe0b39c7f7.png)

**Division of Labor**
Roles for our team are Quinn Meagher is the team liaison he will be in charge of communication with our sponsor. He will also be handling most of the C# .NET Core development as our back-end developer. Atone Joryman will be in charge of our mobile development using Xamarin forms. Gabriel Fountain will do our front-end development using angular 8 and Nebular.

**Sprint 1**
For sprint 1 the team will create a new project within the solution for the Parking Locator API in C# .NET Core. They will create a new project within the solution for the Parking Locator SPA in angular 8 using Nebular components for the styling. On the API they will centralize the data coming from the multiple parking API’s given by the City of Grand Rapids.

**Sprint 2**
For sprint 2 the team will create a new project within the solution for for the Parking Locator Mobile using Xamarin Forms. On the SPA they will create a parking map and tile components for the map to visually represent a parking spot. The team will send data from the API to place parking spots on the parking map.

**Deliverables**
Our deliverables will consist of a weekly meeting with the sponsor at 2 pm on Mondays. Additionally we will turn in a report via an interactive web form designed for sprint reviews by the city. Have sprint retrospectives and sprint planning. Code reviews should be done as a requirement for definition of done.

**Team Policies**
Team policies are code reviews are required before anything goes into our master branch. All team members should respond to communication within a twenty-four hour window. Early conflict management by pointing out problems ahead of time and working through them and open communication. Weekly stand ups on Mondays at 2 pm with our sponsor. Zenhub will be used for all issue tracking and Development Operations. The team will have per sprint retrospectives, sprint review demos and sprint planning meetings.
