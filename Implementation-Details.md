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
A User loads our page from the frontend-service. As this was implemented as a progressive web app, the whole page is loaded and the frontend-service is no longer needed. After some initial, general requests to the backend the user decides to click on a specific AirBnb and thus triggers a detailed request about it to the backend-service. The backend-service is the unifying service combining & delegating requests from the frontend to the database specific services.