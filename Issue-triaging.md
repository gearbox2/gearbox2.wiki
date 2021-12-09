## Trac Project Ticket Triage
This page lists guidelines and conventions used within the Trac project for ​triage of tickets.

We focus on the **Milestone** information to decide whether a ticket has been triaged or not. Therefore, `still to be triaged` tickets can be found in queries specifying an unset milestone, such as query:status!=closed&milestone= or report:20.

There are currently:

24 untriaged tickets
0 tickets for which more feedback is required
1043 valid tickets to work on

### How to help?

Anyone with some knowledge about the Trac project can help to apply the triaging rules, detect duplicate requests, eliminate invalid tickets and identify the real issues by assigning them a milestone.

* tickets which have nothing to do with Trac should be closed as invalid with the `WrongTrac` mention in the comment.
* tickets regarding a Trac plugin should be closed as cantfix with the `PluginIssue` mention in the comment. If the identity of the plugin is easily determined, add the `TH:<Plugin>` mention in the comment.
  * if the plugin is "agilo", then mention `AgiloForScrum` and add `support[at]agile42.com` to the CC:
  * tickets which are clearly about installation issues or support requests should be invalidated as well, qualifying it as an InstallationIssue and directing the reporter to the MailingList.
  * for complaints about the long inactivity on opened tickets, refer to ThisTicketWasOpenedTenYearsAgo.

For the tickets that are waiting for user feedback, anyone can help: close tickets which haven't received feedback since a few months or further process them if they have received feedback.

Finally, among the valid tickets, many are categorized as defects. Those should probably get the most attention or be recategorized as enhancements if they are not real defects.

### Milestone

Setting milestones to tickets adheres to the following dos and don'ts.

#### Dos

If resolution is `fixed`, the Milestone should be set according to the RoadMap. See report:36 for tickets that should be corrected.
If resolution is `duplicate`, `cantfix`, `wontfix`, `invalid` or `worksforme`, the **Milestone** should be blank. See report:35 for tickets that should be corrected.
If the ticket is valid and related to Trac, but no developer is planning to work on it for a next release, use `unscheduled`.
If the ticket is valid and related to Trac, but not directly related to a release, use `not applicable`.

#### Don'ts

Don't assign a milestone without a reason or patch.
Don't modify a milestone as _anonymous_ and without a reason.
Don't assign a milestone of a _bugfix only_ release (e.g. 0.10.5) to enhancement request tickets.

### Status and Resolution

#### fixed
is used when the resolution of the ticket can be linked to some change in the repository, a code change, a primary documentation fix, a contribution script added, etc. For ticket type **task**, fixed is used even if there was no traceable change in the repository/documentation.
#### worksforme
the problem reported was not really a problem; the requested feature is already implemented or can be obtained in a different way.
#### cantfix / wontfix
the problem reported is not really Trac's problem (use `cantfix` when we don't control the code involved); alternatively, the requested feature won't be implemented, because we don't think it fits in the scope of the core of Trac and would therefore be better implemented as a _plugin_ (use `wontfix`).
* **Note**: In some cases however (e.g. #2611), we let the issue open even if the cause of the issue is not directly Trac's fault, so that workarounds and user experience can be collected.
* **Note**: If an API change is required to get a feature to work (that is intended to be implemented as a _plugin_), then a new ticket could be opened with the requested API changes. If it's not clear what that change should be, then keep the request for change next to the use case, ie keep that ticket opened for the purpose of the API change.
#### invalid
the ticket was a test ticket, intended for another Trac or something similar and should be closed as `WrongTrac`, `PluginIssue` or `InstallationIssue`.
#### duplicate
there is already another ticket about the same issue:
* If marking as `duplicate`, include referring ticket #s in both duplicate and duplicated tickets.
  * In duplicate ticket: This ticket is a duplicate of #1234.
  * In original request: #2345 has been marked as a duplicate of this ticket.
* We usually let open the ticket which contains the most up-to-the-point discussion about the issue, the one which contains an appropriate patch, or other than that, the oldest ticket.
* Finally, duplicates created many times should be listed in the ticket duplicates hall of fame `MostFrequentDuplicates`.
And also, don't close or reopen a ticket without a reason.