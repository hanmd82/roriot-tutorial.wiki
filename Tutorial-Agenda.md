### [Session 1] (Session 1) - Jump into RoR
* Life-cycle of a HTTP Web request
    * Design Pattern: Model View Controller architecture - **MVC**
* Anatomy of a RoR web application
* Code Development and Deployment (GitHub + Heroku)
* Test Driven Development (TDD)
* Test-driving a single data model and API
    * **M**odels
        * Modeling Domain Logic and managing data persistence
        * Design Pattern: Object-Relational Mapping - **ORM**
    * **V**iews
        * Exposing a REST API
        * Data Serialization using JSON
    * **C**ontrollers
        * Request Routing and Handling

### [Session 2] (Session 2) - Data-driven Applications using RoR
* Model Associations using Domain Logic - Nodes & Measurements
    * creating associated Data Models - measurements
    * Design Pattern: Single Table Inheritance - **STI**
    * block data storage as serialized JSON
* API Querying
    * **GET** #index: handling query params, pagination etc
    * **POST** #create: generating new data, strong params
* Batch processing tasks (Ruby)
    * populating node data using IDA wifi-access points manifest
    * data ingestion, geocoding and duplicate removal

### Session 3.1 - Additional 3rd-party tools
* Data Visualization using Javascript libraries - d3.js
    * Visualizing time-series data
    * Visualizing node locations
* Data stream ingestion using publish-subscribe message broker (MQTT)

### Session 3.2 - Ruby & Rails refactoring
* Increase test code readability with `shoulda-context`
* Ruby Meta-programming
* Composition vs Inheritance (mixins)
* DRY-ing up code using Ruby **modules** - `extend` vs `include`
* Fat models, thin controllers