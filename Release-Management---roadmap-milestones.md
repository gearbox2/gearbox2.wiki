### High-level Workflow

Detailed guidelines can be found on each milestone as "Notes to maintainers", but here's how things generally work regarding the tickets:

* new tickets have no **milestone** set, the Trac developers use that as indicator that the ticket has not been triaged yet (among other reasons, _this is why you shouldn't set the milestone yourself_, otherwise you take the risk that the ticket will not be noticed for a while)
* if we're in the early period of the _stabilization_ of a major release (e.g. 1.4, 1.4.1, 1.4.2) and the ticket reports a valid _defect_, the ticket will likely go in **next-stable-1.4.x** pool of tickets
  * from there (or directly if the triager is also the developer going to fix it), a developer eventually picks it and moves it to the current **1.4.x** minor stable release; factors that influence this selection are the impact of the issue (severity), but also how well the defect is explained and documented, if there's a patch provided or not, etc.
  * the _later_ we are in a stable cycle (1.4.4, 1.4.5, …), the more unlikely the defect will be fixed part of that cycle, if it's _not a critical defect_ or _a security issue_
* if it's a proposed feature and we like it, or a minor defect we'll take care to fix one day, the ticket goes into the **next-major-releases pool** (mid or long-term) or **next-dev-1.5.x** (short-term)
  * from there, a developer eventually picks it and moves it to the **current 1.5.x minor development release**, when there's some actual code ahead
* if we don't really like the proposed feature, or think the reported defect is not worth fixing, but we're not strongly opposed to it either, the ticket becomes `unscheduled`; it may eventually move from there to a more concrete milestone depending on the involvement of contributors
* otherwise the ticket is rejected (`wontfix`)
* sometimes, the defect reported is real and serious but we can't actually do something about it because the culprit software is not maintained by us; if the problem is about some tool using Trac (typically a **plugin**), we'll close the ticket (`cantfix`); if the problem is about some tool used by Trac and we want to monitor what's happening, we keep it open in `not applicable`

More details about ticket triaging can be found in the _TracTicketTriage_ page.

You can usually influence how a ticket moves from one category to the other by providing the requested feedback, clarifications about the issue or the code you contributed (about code contributions, see _PatchWelcome_ for details).

Note that the planned release dates are _not bounding_, they should only be taken as an _estimation_. We're also using the dates as a way to order the milestones.

Finally, we also prepare for the future development directions in the wiki itself, look in TracDev, for **Development Proposals** and **Development Branches** for a list of such pages. See also SeaChange for a general discussion about what users (and developers) would like to see happening in Trac, as well as the TracDev/ToDo page for the ongoing stuff.