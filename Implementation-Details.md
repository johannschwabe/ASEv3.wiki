# Architecture
## Technologies
After initially considering a JavaScript (Node.js) backend we decided against it as there was more documentation for Java backends using the GraphQL interface. Using GraphQL was a priority to us, not only as it seemed like an interesting novel technology, but as it fitted our needs well: often the frontend needed some specific information concerning a property or airbnb but was only interested in few of its fields. This could be trivially implemented with GraphQL.
Other than that, there were no changes from the proposed technologies:
* CI/CD : Github
* Backend / microservices : Java
* Frontend : JavaScript (VueJS)
* APIs : GraphQL
* DBs : MySQL
* Testing : Jest & Junit
* VCS : Git (Github)
* Code Quality: SonarQube

## Microservices
To make our application scalable and maintainable we focused on highly cohesive and tightly coupled micro services. This we achieved by breaking up the backend into three services plus two databases. Even though it would have been significantly easier in the short run to stuff the whole backend into a single "micro" service we resisted the temptation.
This resulted in a interaction best described by this example:
A User loads our page from the frontend-service. As this was implemented as a progressive web app, the whole page is loaded and the frontend-service is no longer needed. After some initial, general requests to the backend the user decides to click on a specific AirBnb and thus triggers a detailed request about it to the backend-service. The backend-service is the unifying service combining & delegating requests from the frontend to the database specific services. To display detailed information on the AirBnB property, the backend-service calls the AirBnB-service which in turn calls the AirBnB-database. But to also display a rating of the property the backend calls the AirBnB & Sales services to return all properties in the neighbourhood. Again the AirBnB & Sales-services formulate an SQL-like query and send it to the corresponding databases. Having assembled the necessary information for the requested property, the backend-service returns it to the browser.

## CI/CD Experiences
To get a fast development cycles, two things are crucial: Fast feedback on code changes, fast deployment.
**Fast Feedback**
On every commit to master/main & Dev and every Pullrequest every microservice was tested with GitHub actions and then evaluated using Sonarcloud. We would have liked to look at the Sonarcloud quality measures also on feature branches but this is reserved to the paid Sonarcloud version which we did not have. But the most important time for quality measures is certainly the pull requests. On pushes two feature branches some of the tests will fail anyway. But on pull request they certainly should not.
Executing the test using Github actions was fairly straight forward. Configuring Sonarcloud was not. Maybe it was our choice of a monolithic Git repository containing all micro services that made it difficult. But we got it working well enough for it to be useful.

**Automatic deployment**
Github Action did most of the heavy lifting here too: after building the docker containers they just have to be sent to a server to be deployed. Additionally they are send to docker-hub. But unfortunately we did not have a server. But having the compiled docker containers is already a big step in the way to a full autonomous deployment