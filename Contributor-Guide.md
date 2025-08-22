# How to Contribute

This page is for all of you who are willing to contribute to the project. You can find the guidelines for how to work on this page, such as how to commit, how to create issues etc.

## Code

 - Keep functions singular
 - Comments where needed
 - Python in snake_case
 - Java, C++, JS in camelCase

## Commit

 - Commit should be atomic
 - Start with issue number followed by a description of the task done.
 - Use imperative verb 
 - Format: #<*issue number*> <*imperative verb*> <*function | class | part of code | feature*>
 - Example: #2 Add restart menu

## Issue

 - One issue focus on one feature
 - Attach to correct labels such as *Backlog* or *In Progress* 
 - Should be named with descriptive noun
 - Example: Real-time temperature display

## Branch

 - Use feature branch
 - Create branches with issues
 - One issue corresponds to one feature branch

## Merge Requests

**Making the request**
 - Should contain **bolded headers** followed by a bullet list describing the changes made in each part of the stack.
 - For bug fixes and other miscellaneous issues, a single short bullet list suffices.
 - If any dependencies are added to the project, that is also documented under a bolded header.
 - Authors are annotated at the bottom

**Reviewing the request**
 - Read through changes
 - Test it, or communicate with the author who might have tested it already.
 - If you find something in the code that is unclear or a bad practice, make a comment for the author to fix it.
 - Once your comments have been resolved, resolve the threads.
 - Once you are confident there are no bugs in the affected parts of the code, approve the merge request.
 - If all of the above are done, you are ready to merge.

## Definition of Done

 - All libraries are added properly
 - The project should build on windows and mac
 - The project should run
 - The system should not crash
