# Project Organization
## Scrum Methodology
To organize our project according to the Scrum methodology, we opted to use **Trello** as our task tracking system. We created three separate Trello boards (General, Frontend and Backend), with each being split into "Open", "In Progress", "Done" and "Deprioritized" sections. Tasks were then continuously updated in order to have an up-to-date overview of the project's status. Deciding who works on which tasks was done in remote meetings based on interest and expertise. This worked well in a group that small, especially since we were available for meetings often and on very short notices.

<img src="https://github.com/johannschwabe/ASEv3/blob/main/wiki/trello-general.png" alt="trello-general" width="800"/>
<img src="https://github.com/johannschwabe/ASEv3/blob/main/wiki/trello-backend.png" alt="trello-backend" width="800"/>
<img src="https://github.com/johannschwabe/ASEv3/blob/main/wiki/trello-frontend.png" alt="trello-frontend" width="800"/>

## Branching Style
To ensure that only working & tested code is merged into the main branch, every feature was implemented on a feature branch. When implemented, a Pull-request was opened and reviewed by at least one other team member. Additionally the Sonarcloud bot & the Github Action added their feedback as well. This worked well, many issues were commented on in PRs proving their importance. Unfortunately, this style was not always possible: to debug the CICD pipeline, direct commits to the main branch were necessary. But as no code was added there, the risk for the project was limited.

## Development Tools
The most important development tool used by all of us was Intelij and Webstorm. These IDEs for Java & Javascript respectively are fantastic. their integration with git simplifies merging branches and keeping track of branches. They can even be used to edit databases. Additionally, together with a linter they ensured that a shared coding style was used: same number of spaces per tab, same variable & function naming schema. For API testing and debugging we relied on Postman.

## Development Timeline
By setting a start and expected end-date to to cards in Trello, we could always monitor how far ahead/behind we were. The timeline was a bit optimistic and we got behind a bit in the end. But as the deadline gets closer, everyone gets more efficient :).

<img src="https://github.com/johannschwabe/ASEv3/blob/main/wiki/Frontend-timeline.png" alt="trello-frontend-timeline" width="800"/>
<img src="https://github.com/johannschwabe/ASEv3/blob/main/wiki/Backend-timeline.png" alt="trello-backend-timeline" width="800"/>
<img src="https://github.com/johannschwabe/ASEv3/blob/main/wiki/General-timeline.png" alt="trello-general-timeline" width="800"/>
  