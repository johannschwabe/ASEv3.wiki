## Technologies

After initially considering a JavaScript (Node.js) backend we decided against it as there was more documentation for Java backends using the GraphQL interface.
Using GraphQL was a priority to us, not only as it seemed like an interesting novel technology, but as it fitted our needs well: 
often the frontend needed some specific information concerning a property or airbnb but was only interested in few of its fields.
This could be trivially implemented with GraphQL.

Other than that, there were no changes from the proposed technologies:

* CI/CD: Github
* Backend Services: Java (Spring Boot)
* Frontend : JavaScript (VueJS and Quasar)
* APIs : GraphQL for Java
* DBs : MySQL
* Testing : Jest (JS) & Junit (Java)
* VCS : Git (Github)
* Code Quality: SonarQube

## Microservices

To make our application scalable and maintainable we focused on highly cohesive and tightly coupled microservices. 
This we achieved by breaking up the backend into three services plus two databases. 
Even though, it would have been significantly easier in the short run to stuff the whole backend into a single "micro" service we resisted the temptation.

This resulted in an interaction best described by this example:
1. A User loads our page from the frontend-service. 
2. As this was implemented as a progressive web app, the whole page is loaded, and the frontend-service is no longer needed. 
3. After some initial, general requests to the backend the user decides to click on a specific property and thus triggers a detailed request about it to the backend-service. 
   The backend-service is the unifying service combining & delegating requests from the frontend to the database specific services. 
4. To display detailed information on the property, the backend-service calls the Sales-service which in turn queries the Sales-database.
5. To also display a rating of the property the backend calls the AirBnB & Sales services to return all properties in the neighbourhood.
   Again the AirBnB & Sales services query the corresponding databases.
   The Backend-service computes the score.
6. Having assembled the necessary information for the requested property, the backend-service returns it to the browser.

These services are running in 6 separate docker containers:

 - `frontend` - The web application running in the browser, accessible on http://localhost:8181.
   Request to the ``backend`` are sent over the network to http://localhost:8282/graphql.
   

 - `backend` - The business logic service.
   Provides everything the ``frontend`` needs.
   Requests to ``airbnbapi`` are sent internally via docker to http://airbnbapi:8080/graphql.
   Requests to ``salesapi`` are sent internally via docker to http://salesapi:8080/graphql.
   

 - `salesapi` - Provides the data from the `salesdb` to the `backend`.
   

 - `airbnbapi` - Provides the data from the `airbnbdb` to the `backend`.
   

 - `salesdb` - The database containing all sales data.
   

 - `airbnbdb` - The database containing all airbnb data.

### Request Diagram

<img src="https://github.com/johannschwabe/ASEv3/blob/main/wiki/request-diagram.png" alt="request-diagram" width="800"/>
