# 2021-02-15 MerMEId Community Call #3

## Participants

Omar Siam, Margrethe Støkken Bue, David Lewis, Anastasia Wawilow, Daniel Schopper, Clemens Gubsch, Peter Stadler

## Agenda

### Code of conduct

See [PR #53]

* add Margrethe (margrethesb) to the community leaders 
* Margrethe will be assigned to this PR

### Contributing Guidelines

See [PR #54]

* change "maintainers" to "people"
* change "CI" to "DockerHub"
* Peter will do the above changes and David is assigned (to eventually push the button)

### external exist-db data directory

See issues [#49] and [#37]
* Omar is already working on it

### Other issues/PRs

* Omar is working on [#48] and will file a PR soonish
* David has begun work on customising other stuff (XSLT, CSS, HTML, Query modules, Jetty configuration)
  * remove authentication by injecting your own config file like `docker run … -v /my/own/conf/jetty.xml:/exist/etc/jetty/webapps/jetty.xml` (untested!)
* [PR #47] will be delayed until we figured out how to implement the external data directory issue
* [PR #46] assigned to Daniel 
* issue [#51]: first add the facility in the XQuery controller to forward from html to xq. Other things later … Clarity is needed on how this would help for the editing component of the MerMEId
* need to replace/update some prose in the footer and welcome page, with links to 
  * do we need an "Impressum" (imprint) page? --> needs to be customisable for each hosting provider
  * page for "privacy policy" ?!
  * list all contributors on some credits page
  * need a ticket for that, Peter will do

### AOB

none 


## Next meeting

15/03/2021 15:30 (GMT +01:00) – Zoom link is pinned in the Slack channel


[PR #53]: https://github.com/Edirom/MerMEId/pull/53
[PR #54]: https://github.com/Edirom/MerMEId/pull/54
[#49]: https://github.com/Edirom/MerMEId/issues/49
[#37]: https://github.com/Edirom/MerMEId/issues/37
[#48]: https://github.com/Edirom/MerMEId/issues/48
[PR #47]: https://github.com/Edirom/MerMEId/pull/47
[PR #46]: https://github.com/Edirom/MerMEId/pull/46
[#51]: https://github.com/Edirom/MerMEId/issues/51
