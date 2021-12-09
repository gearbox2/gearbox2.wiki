So the issue you want to report has not been logged before, and you want to record it so that it be looked at and addressed at some point, whether it's a bug report or enhancement request.

Please follow these guidelines:

#### Provide a concise and precise `Summary`. 
* As when you write an e-mail, the ticket's summary is the first thing people will see about this ticket, in the timeline, reports and other places, so it's quite important to get it right.
#### What's the appropriate Ticket Type? 
* Is this a Defect report or an Enhancement request? A defect is an existing feature not working as advertised. A missing feature is an enhancement request, regardless of how important that feature is to you and you can use the severity field for ranking that.

#### Use the Description field to provide all the details about the issue. 
* Good descriptions for a problem report are the ones that make it easy for the developer to understand and/or reproduce the problem. 
* To that end, it's usually necessary to give the following information:
  * How To Reproduce: describe what you were doing when the problem happened, so that someone following those instructions should be able to reproduce the problem.
  * System Information: list the software components involved with their version
    * the Operating System
    * the Python version used
    * the database backend and their bindings if relevant
    * the versioning system and their bindings if relevant
    * for `Trac` itself, you should pick the appropriate version from the drop down list. If devel is chosen, which usually means you're using trunk​ or a branch, you should additionally specify the branch used, and the precise revision number used. Also, if you're using a patched version, it's necessary to refer to the patches used. (`Trac` is the sample application system.)
  * Python backtrace: if you have one, append it at the end of the description, enclosed in a {{{ … }}} block.
* The following ticket fields should be correctly set by you:
  * The Version of the `Trac` software you were using. This can usually be seen in the About page.
  * The Component specifies the _subsystem_ of `Trac` in which the error happened or where the enhancement should be made
  * The Severity is a rough estimation of the impact of the problem or the importance of the enhancement
  * The Keywords can contain a few important words about the issue, though we tend to use some conventions about the keywords themselves, see [TracTicketTriage#Keywords](https://github.com/gearbox2/gearbox2/wiki/Issue-keywords---explained) for more details.
* The following ticket fields should be left empty:
  * The Assign to person will be the developer taking responsibility for the ticket, or the patch contributor if the patch is good enough to be mostly applied as is.
  * The Priority will be arbitrarily set by a Trac developer.
  * The Milestone will also be set by us after the ticket triage. So it's important to leave the milestone field empty, which is used by us as an indicator that the ticket has not yet been triaged.

#### More on `ticket type` and `ticket description`...

##### Ticket Type

When the ticket is neither about something that requires a modification to the documentation or the code, use the task type.

##### Ticket Description

Only administrators can edit ticket descriptions. They are only edited to fix formatting errors, not the actual content. Occasionally, we may also add editorial notes to not spread misleading information, eg #4297 or to summarize the current status of a long running issue, eg #4132 or #2611. In all cases, it should be quite clear from the formatting what's coming from the original author and what has been annotated afterwards.