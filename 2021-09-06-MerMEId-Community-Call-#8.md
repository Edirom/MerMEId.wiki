# 2021-09-06 MerMEId Community Call #8


## Participants

Daniel Jettka, Clemens Gubsch,
Kevin Page, Omar Siam, Peter Stadler


## Agenda

### Outstanding issues 

* apply to the MEI board for formation of a MerMEId IG (Action on Peter)


### [PR #79] "Be more nice in shared hosting"

Group decides to add a build-argument to the Dockerfile for the base image.
This way we can easily maintain one Dockerfile but may build different MerMEId images
from different base images. Omar will update the PR accordingly and Peter
will add a matrix build to the GitHub actions.


### Testing

Anastasia may have some time to look into automated GUI tests (see [#41]).
Cypress and Selenium are mentioned as tools and Omar recommends for Selenium.


### AOB

There are several open issues concerned with XForms and Zsofia was the only
one so far to look into this technology. Omar stresses that we need to build 
up more expertise in this regard.


## Next meeting

18/10/2021 15:30 (GMT +02:00) – Zoom link is pinned in the Slack channel. 


[PR #79]: https://github.com/Edirom/MerMEId/pull/79
[#41]: https://github.com/Edirom/MerMEId/issues/41