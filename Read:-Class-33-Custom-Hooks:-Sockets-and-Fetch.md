Custom hooks begin with 'use' and may call other hooks.

They're the result of refactoring duplicated code from two or more functions. Extracted locally on one page, and imported into other components.

"By adding the word use to the beginning, it lets us know that this function follows the rules of Hooks" ie calling hooks at the top level.

1. useArray hook - manipulating arrays

2. react-use-form-state hook - manipulating form state

3. react-fetch-hook - making ajax calls

4. useMedia hook - tracks the state of a CSS media query

5. react-useportal hook - to render children into a DOM node that exists outside the DOM hierarchy of the parent component

6. react-firebase-hooks - for authentication or storage

7. use-onClickOutside hook - a way to know if the user clicks everything but a specific component

8. useIntersectionObserver hook - a way to asynchronously observe changes in the intersection of a target element with an ancestor element or with a top-level document’s viewport

9. use-location hook - used for getting the location of the browser

10. use-redux hook - returns the store and dispatch property