# Project Goal
Delta will leverage your change tracking system to more precisely run tests between versions. As you build a massive test suite which may take hours or days to run, Delta will determine which tests are actually affected by each small change. Currently, the two options are to run every test every time, which can drastically slow down development, or to run tests in larger batches, which makes it harder to track down the source of a specific error.

# High Level Design
The overarching idea behind Delta is that tests can be attached to the call hierarchy of the code, so each change only affects tests that are below that change in the hierarchy. Much like a Makefile, these changes are propagated up the tree until every affected test is run but tangential tests can be safely ignored. This means that as the collection of tests grows with the size of the codebase, the cost of testing a single change is not drastically affected. Delta will integrate with your change tracking system, such as git, so successful tests are guaranteed to remain successful until a change is made that affects the test.

## Warning
Much like a Makefile, the coverage of the tests is only as good as the quality of the call hierarchy. While the majority of the call hierarchy can be determined automatically, there may be cases where static analysis cannot accurately detect dependencies. Delta aims to provide sufficient tools and safeguards to prevent these cases from arising, but it is still recommended to run the full test suite before major or minor releases. Discrepancies between this full test and the incremental test will be used to detect broken dependencies which may need to be resolved manually.

# Breakdown of Tasks

* Determining Call Hierarchy: This component is specific to a programming language, and will likely leverage language-specific libraries or the AST of that language to break code into chunks and mark dependencies between those chunks. Language extensions will be required to expose a standard API and will be written incrementally.
* Unit Test Analysis: Much like the call hierarchy analyzer, this component will be tied to a specific test library or scheme. Multiple unit test analysis extensions can be used simultaneously, and each will tag the code blocks directly affected by a specific test. Unit test extensions will be required to expose a standard API and will be written incrementally.
* Integration with Version Control: This component will be responsible for retrieving code changes between versions and tagging each version with the results of its incremental tests. This component will include the command line interface because it is closely tied to the structure of the version control system.
* Core Testing Code: This component will inspect a diff of a codebase with the test results of the previous version tagged, and use the diff to run the tests which are affected by that change. It will also report differences in the dependency tree to help users identify potentially missing dependencies. This component will also provide a means for running all tests to ensure the dependency calculation is accurate.

## Future Ideas
* Graphical Unit Test Display