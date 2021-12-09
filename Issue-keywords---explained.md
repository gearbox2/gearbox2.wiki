The purpose of keywords is to be able to generate pertinent and focused TracQueries, so use them appropriately.

* General indications - influencing the ticket workflow
  * ​`needinfo` — waiting on information from the reporter
​  * `needfixup` — waiting for corrections from the patch author
  * ​`verify` — the ticket looks to be a valid bug report, but it would be worth that someone actually reproduces it, mainly because the person doing the triage can't reproduce it himself for some reason (different platform / browser / database, etc.)
  * ​`consider` — interesting tickets, mainly for enhancements requests, that are worth to consider in the scope of a given milestone, but for which there's no commitment yet
​  * `helpwanted` — tickets which are looking for contributors
  * ​`bitesized` — bite-sized work items, ideal for new contributors to dive in
​  * `review` — peer review requested (or `escalation`)
  * ​`patch` — same as review keyword, but when a patch is created by a third party
​  * `documentation` — things that need to be better documented
​  * `tobedeleted` — noise tickets that could eventually be safely deleted one day
* Related to work done in branches: ​`setuptools`, ​`workflow` (see WorkFlow), ​`permissions` (see TracPermissions), ​`xref` (see TracCrossReferences), ​`tracobject` (see GenericTrac)
* Related to some technology/APIs used: ​`datetime`, ​`unicode`, ​`genshi`, ​`wsgi`, ​`babel`, ​`i18n`, ​`javascript`, ​`jquery`
* Wannabee components: ​`attachment`, ​`authz`, ​`batch-modify ​config`, ​`custom fields`, ​`diff`, `syntax ​highlighting`, ​`milestone`, ​`mimeview`, ​`plugin`, ​`preferences`, ​`query`, ​`session`
* Related to backends and other third party software:
  * DatabaseBackends: ​`mysql`, `postgresql`, `pysqlite`
  * VersionControlSystems: ​`svn` (​svn12, ​svn13, ​svn14, ​svn15, ​svn16, ​svn17, ​svn18), ​svk, ​mercurial, ​git
  * Repository hooks: ​pre-commit-hook, ​post-commit-hook, ​CommitTicketUpdater
  * Python compatibility issues: ​python25, ​python26, ​python27
  * Other Python packages used: ​pygments, ​docutils, ​pytz, ​textile
* Platform specific issues: ​`windows`, ​`solaris`, ​`macosx`
* Presentation issues:
  * ​`layout`, issues with the organization of the pages
  * ​`navigation`, main and meta navigation issues
  * ​css, ​javascript, ​xhtml, ​html5
  * Browser specific: ​`opera`, ​`iexplorer`, ​`iexplorer7`, ​`iexplorer10`, ​`iexplorer11`, ​`firefox`, ​`safari`, ​`chrome`
* Other kinds of grouping:
​  * `crash` — There is a segmentation fault or other serious OS level error implied.
  * ​`memory` — Out of memory condition, most probably involving memory leaks.
  * ​`security` — Security issues with Trac.
  * ​`performance` — Performance sensitive issues.
  * ​`refactoring` — Non-functional changes that improve the codebase.
  * ​`release` — Coordination of software releases
  * `weird` — Bugs from outer space.

See TracDev/Topics for an expanded view of the above.

#### Policy for closing tickets

Suggestions subjecting ticket-close-policies:

* User intentions should be taken in account.
* Avoid closing tickets without a comment of the reporter; this is especially true if the reporter is an active contributor.
* Be open minded and accept that the existing processes have some deficiencies see #4174.
* Following the update Matt did on #4222, I think we also need to document what is / would be the policy for outdated Trac releases (criteria to declare as wontfix, etc.) — eblot
* Core developers have final authority to close tickets.