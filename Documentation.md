# Source Code Documentation

For the documentation in the source code, we used the standard documentation style for Java and JavaScript respectively.
We documented all functions including tests.
No PR was approved, if there were any function documentations missing.

# Service Documentation

## Frontend

The forntend is built with VueJS and Quasar and the source code is structured as follows:

- `asssets`    - Contains the logo of the allplication.


- `components` - All Vue components.
  - `airbnb`   - Contains the card displaying details of an airbnb property.
  - `menu`     - The application header and menu drawer.
  - `property` - The card displaying sales property details. Split into several components.
  - `view`     - The map view for Google Maps and the list view showing all properties with scores.


- `constants`  - Here are all constants defined, that are used multiple times in the application.


- `data`       - Contains some helper functions to manipulate data received from the backend.


- `pages`      - The pages of the application. We only have one main page.


- `store`      - The Vue application store. The store is used to keep persistent data.


- `style`      - The style sheets.


- `test`       - Here are the test files containing the unit tests.


- `App.vue`    - The top level Vue component.


- `main.js`    - The Entry point of the application.


- `quasar.js`  - Initializes the Quasar framework.

## Backend

The backend is built with Spring Boot and GraphQL and is structured as follows:

- `main`       - The application logic and resources.


  - `java`     - The application logic.
    - `communication` - Helper classes that handle all communication with the two APIs.
    - `entity` - Classes for objects that are passed on through the API to the frontend.
    - `graphql` - Implementation of the GraphQL API.
    - `service` - The classes handeling the business logic.
    - `BackendApplication.java` - The entrypoint of the application.


  - `resources` - Contains the application properties for the Spring Boot application and the GraphQL schema.


- `test`       - The unit tests of the application. Tested are only functions that do not call an API.

## Airbnb API

The airbnb API is built with Spring Boot and GraphQL and is structured as follows:


- `main`       - The application logic and resources.


  - `java`     - The application logic.
    - `entity` - Classes for objects that are passed on through the API to the backend.
    - `graphql` - Implementation of the GraphQL API.
    - `repository` - The repositories handeling the communication with the database.
    - `util`   - Utility functions. 
    - `AirbnbApiApplication.java` - The entrypoint of the application.


  - `resources` - Contains the application properties for the Spring Boot application and the GraphQL schema.


- `test`       - The unit tests of the application.

## Sales API

The sales API is built with Spring Boot and GraphQL and is structured as follows:


- `main`       - The application logic and resources.


  - `java`     - The application logic.
    - `entity` - Classes for objects that are passed on through the API to the backend.
    - `graphql` - Implementation of the GraphQL API.
    - `repository` - The repositories handeling the communication with the database.
    - `SalesApiApplication.java` - The entrypoint of the application.


  - `resources` - Contains the application properties for the Spring Boot application and the GraphQL schema.


- `test`       - The unit tests of the application.
