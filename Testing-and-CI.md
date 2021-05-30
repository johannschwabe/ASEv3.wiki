## CI/CD Experiences
To get a fast development cycles, two things are crucial: Fast feedback on code changes, fast deployment.
**Fast Feedback**
On every commit to master/main & Dev and every Pullrequest every microservice was tested with GitHub actions and then evaluated using Sonarcloud. We would have liked to look at the Sonarcloud quality measures also on feature branches but this is reserved to the paid Sonarcloud version which we did not have. But the most important time for quality measures is certainly the pull requests. On pushes two feature branches some of the tests will fail anyway. But on pull request they certainly should not.
Executing the test using Github actions was fairly straight forward. Configuring Sonarcloud was not. Maybe it was our choice of a monolithic Git repository containing all micro services that made it difficult. But we got it working well enough for it to be useful.

**Automatic deployment**
Github Action did most of the heavy lifting here too: after building the docker containers they just have to be sent to a server to be deployed. Additionally they are send to docker-hub. But unfortunately we did not have a server. But having the compiled docker containers is already a big step in the way to a full autonomous deployment.