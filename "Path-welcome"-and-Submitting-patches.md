### "Patch Welcome"

"`Patch welcome`" is a colloquial term to indicate that at least an initial stab at a solution to a ticket would be useful to have developers review the ticket.

For unscheduled tickets, where many "patch welcome" type tickets end up, the requirements are a bit stronger: as no Trac developer has shown interest in making the bug or feature request part of the Trac roadmap, the patch has to be very convincing:

* well exposed rationale for the change
* clarity and correctness of the code
* unit tests, functional tests
* etc.

### Submitting Patches 

**Contents**

* What is a good patch?
* Getting started
* Make some changes
* [Adding files](https://trac.edgewall.org/wiki/TracDev/SubmittingPatches#Whatisagoodpatch)
* [Make the patch](https://trac.edgewall.org/wiki/TracDev/SubmittingPatches#Makethepatch)
* [Submit the patch](https://trac.edgewall.org/wiki/TracDev/SubmittingPatches#Submitthepatch)
* [Multiple Changesets](https://trac.edgewall.org/wiki/TracDev/SubmittingPatches#MultipleChangesets)

Have you made some changes you'd like to submit to Trac? Great! We love to see them. To make things go smoothly for everyone, here are some guidelines on submitting your changes.

#### What is a good patch?

Providing a patch is no guarantee that the change will actually make it into the repository. The patch has to be endorsed by a Trac developer, who will carry the burden to maintain that change over time. So the patch has to feature the following:

* clarity
  * no spurious changes like whitespace change or other random reformattings
  * no unrelated changes; if some refactoring really needs to be done prior to the actual change, better do that in a separate patch
  * strict adherence to the CodingStyle
* maintainability
  * comments for the parts that needs to be commented, no more, no less
  * add UnitTests or FunctionalTests
  * make sure existing tests still pass with your change applied
* code quality: the pertinence of the fix or the feature is the main criterion

See for example #8935, #9718.

That can be hard to get right the first time, so you'll certainly get asked to improve your patch. You should be willing to take feedback into account and maybe do a few iterations of the patch.

#### Getting started

First you will need to get a copy of the Trac source to make and test your changes. Use ​Subversion to get the source so that you can easily generate your patch.

Bug fixes for a current release may be added on the "stable" branch:

`$ svn checkout https://svn.edgewall.org/repos/trac/branches/1.2-stable trac-1.2-stable`
Features should be added on the "trunk" development version:

`$ svn checkout https://svn.edgewall.org/repos/trac/trunk trac-trunk`
If you're familiar with version control systems like Git or Mercurial, all the better, you should rather pick one of the official mirrors (see TracRepositories#OfficialMirrors) and develop your patches using these tools. The advantage over Subversion is that you can "document" your patches by directly adding a commit log message to them and the tool will help you maintain your patches while Trac continues to evolve upstream.

Then see how to setup a development environment.

#### Make some changes

Go ahead and make your changes to the Trac code.

It is a good idea to apply the **[CodingStyle](https://trac.edgewall.org/wiki/TracDev/CodingStyle)** of the Trac project to your changes, so that we won't ask you to rework your changes later on.

Test the changes using `tracd`.

Ideally, you should write some tests (_UnitTests_ or _FunctionalTests_) demonstrating the problem you're trying to address - the tests should fail before the fix and pass with your changes. Also, by running the tests, you will see if you didn't break anything else with your changes.

A sentence like "Added some more tests - all tests pass" in your commit message is guaranteed to earn you points from the maintainers!