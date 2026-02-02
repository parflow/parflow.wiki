ParFlow uses a standard GitHub fork and pull request development process for code submissions. Code changes to the `master` branch should almost always be done with a pull request (PR) and merge rather than direct pushes to the `master` branch. This ensures that every commit to the `develop` branch compiles and passes all CI tests.  

[Collaborating with pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests) has helpful documentation on forking and how to submit a pull request.

# What are the major requirements for accepting a PR?

* *Code must pass all regression tests:* This is enforced by rules in GitHub. All CI tests should pass. Accepting PRs that do not pass all tests leads to problems for all developers in the community. If a developer makes changes when tests are already failing, have they introduced new failures with their changes? It is hard to say for certain. Bugs have compounded when PF has not strictly followed this rule; it is not hypothetical. Passing the CI tests verifies that the code configures, builds, runs, and that results do not deviate from prior results beyond a specified tolerance.

* *Code should be reviewed:* Generally, code should be reviewed by someone other than the submitter. This rule has not been strictly followed in PF’s history; there have been times when a single developer has done all the PR reviews. This is not great practice and should be avoided.

* *New features should have a test of the feature:* All new features should have a test for that feature added to the CI test suite. PF does not have extensive unit testing; we primarily use regression testing (comparing results with prior “assumed correct” results). We are moving from the TCL interface to the Python interface; a Python test should be provided and TCL is optional.

* *Documentation on the change:* At a minimum, a short description of the change should be included when submitting the PR. Larger changes that impact the documentation should update or add documentation for users. The user manual is deployed to Read the Docs using the files in `docs/user_manual`. Adding new input keys must include documentation in the user manual and in pftools. Documentation for new keys should be added to `docs/user_manual/keys.rst` and to an appropriate file in the pf-keys definitions in `pf-keys/definitions/*.yaml`. See where related keys are defined to determine the exact file to use.

# What should be checked in the code review?

### Pull request review

* *Design:* Does the new code adhere to the design philosophy of PF? We do not have formal documentation for the design of PF, so follow the established patterns. Deviations and changes to the patterns are acceptable but need to be intentional. Consistency is a very useful trait in software; it aids in understanding and maintaining the code.

* *Sustainability:* Code that is easy to maintain is often better than clever code. Unfortunately, the ParFlow development team does not have unlimited resources. When evaluating new features, especially large code submissions, consider how generally useful the new feature is and whether the ParFlow team feels that the feature can be sustained long term (does the team understand the submission well enough to maintain it?).

* *Building:* Make sure the PR code builds and passes style checks before accepting it. We check both of these in the CI system; do not ignore those checks.

* *Testing:* Make sure the PR code executes all existing tests correctly. This is checked by the CI system; make sure tests are passing. If new capabilities are added, check to make sure the PR has added tests; reject the PR until tests are added. Inspect the tests to see if they are reasonable. Simply building is not a good test, and running without core dumping is not a good test. At a minimum, a reasonable test should check against a prior result that has been manually verified. This is a compromise. Ideally, all the code would be tested against analytically known results, but we normally deviate from this ideal and most of the tests are regression tests against results that are assumed to be correct based on manual inspection of results. The PF test suite is primarily composed of integration tests rather than unit tests. We think these compromises have worked reasonably well in practice.

  * Check that all existing tests continue to pass.
  * If new results are provided for existing tests, do a sanity check that the results should be changing.
  * If new tests are added, ensure they are being run as part of the CI suite (for example, added in the CMake/CTest configuration).

* *Testing of bugs:* If the PR is a bug fix, consider adding a test that exposes the original bug. Often the bug was found based on some failing case, so adding that as a test is a way to grow the test suite coverage without large expenditures of developer time.

* *Documentation:* Is the new code itself documented, and have there been additions to the user and/or developer manuals that reflect the new capabilities? Do the new manual changes build correctly and format correctly when viewed?

  * Check that new code has Doxygen comments for all macros, data structures, functions, and objects.
  * Check that new features have sufficient user manual updates for a user to use the feature.
  * Check that new keys are documented both in the user manual and in the pf-keys definition files.

# When should a PR be sidestepped?

This should rarely happen. We have done this infrequently with some complex refactorings. Think carefully about whether it is truly required.

On extremely rare occasions, the PR process may need to be bypassed by lead developers. By default, no developers are allowed to commit directly to the `develop` branch. If bypassing is required, temporarily change the branch protection rules on the `develop` branch to allow the necessary commits or other changes, and restore branch protection immediately after the changes. Lead developers can make `git push` mistakes as easily as anyone else, and we do not want those on the main `develop` branch.

---

If you would like, I can also tighten this further for a style guide (for example, enforcing all-caps “PF” vs “ParFlow”, or standardizing on “Pull Request” vs “PR” everywhere).


