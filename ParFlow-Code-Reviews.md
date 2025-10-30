ParFlow uses a standard GitHub Pull Request process for reviewing code changes.   Code changes to the develop branch should almost be done with a PR and merge rather than direct pushes to the develop branch.   This is done to ensure every commit to the develop branch compiles and passes all the CI tests.

# What are the major requirements for accepting a PR?

* *Code must pass all regression tests:* This is enforced by the rules in GitHub.   All CI tests should pass.   Accepting PRs that do not pass all tests leads to problems for ALL developers in the community.   If a developer make changes and tests are already failing, have they made new failures with their changes?   Hard to say for certain.   Bugs have compounded when PF has not strictly followed this rule; it is not hypothetical.  Passing the CI tests verifies that the code configures, builds, runs, and results do not deviate from prior results to a specified tolerance.

* *Code should be reviewed:*  Generally code should be reviewed by someone other than the submitter.   This rule has not been strictly followed in PF's history; there are times when there is a single developer doing all the PR reviews.   It is not great practice and should be avoided.

* *New features should have a test of the feature:* All new features should have a test for that feature added to the CI test suite.   PF does not have extensive unit testing; we use regression testing (comparing results with prior "assumed correct" results for changes).

* *Documentation on the change:*   At a minimum a short description of the change should be included when submitting the PR.   Larger changes that impact the documentation should change/add documentation for users.   Adding new input keys MUST provide documentation in the user manual and in pftools.   [TODO reference where these are]

# What should be checked in the code review?

### Pull Request Review

* *Design:* Does the new code adhere to the design philosophy of PF.   We don't have documentation for the design of PF so follow the established patterns.   Deviations and changes to the patterns are OK but need to be intentional.   Consistency is a very useful trait in software.   Consistency aids in understanding and maintaining the code.

* *Building:*   Make sure the PR code builds and passes style checks before accepting.   We check both of these in the CI system, don't ignore those checks. 

* *Testing:* Make sure the PR code executes all existing tests correctly.   This is checked by the CI system; make sure tests are passing.   If new capabilities are added check to make sure the PR has added tests.   Reject the PR until tests are added.   Inspect the test to see if it is a reasonable test.  Simply building is not a good test, running without core dumping is not a good test.   At a minimum a reasonable test should check against a prior result that has been manually verified.   This is a compromise.  Ideally all the code code would be tested against analytically known results; we normally deviate from this ideal and most of the tests are regression tests against results that are assumed to be correct based on manual inspection of result.   The PF test suite is primarily composed of integration tests rather than unit tests.   We think these compromises have worked reasonably in practice.

* *Testing of a bugs:*  If the PR is a bugfix consider adding a test that exposed the original bug.   Likely the bug was found based on some failing case so adding that as a test is a way to grow the test suite coverage without large expenditures of developer time.

* *Documentation:* Is the new code itself documented and have there been additions to the User and/or Developer manuals that reflect the new capabilities?  Do the new manual changes build correctly and format correctly when viewed.   [TODO we should look at automating this]

# When should a PR be sidestepped?

This should rarely happen.   We have done this with perhaps one time per year or less so think really hard if it is really required.

On the extremely rare occasions the PR process may need to be bypassed by lead developers.   By default no developers are allowed to commit to the develop branch.  Changing the branch protection rules on the develop branch to allow commits or other changes should be done with great care and branch protection should be restored immediately following the changes.   Lead developers can make "git push" mistakes and we don't want those on the main develop branch.



