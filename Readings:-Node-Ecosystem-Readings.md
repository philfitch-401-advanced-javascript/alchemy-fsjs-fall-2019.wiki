### Some notes on TDD:

Red - Green - Refactor:
- Write a failing test; 
- Write the simplest code that makes it pass; 
- Check if it can be refactored for readability and performance.

Array.join is faster than concatenation -- and easier to read!

"Refactoring is one of the delicacies of programming and should be savoured whenever possible."

A stub is a piece of code that has the same API and behaviour as the ‘real’ code, but with much reduced functionality. Usually this means returning static data instead of interacting with some external resource.
Typical stubs might replace things like:

- Queries to a relational database;
- Interaction with the file system;
- Accepting user input; or
- Complex computations that take a long time to calculate.

### NPM
A package is a small building block that solves one problem and does it well.