# Project Evaluation Guide

**Name:** 

**Project:**

**Project Link:**

***

## Overview
- Out of 10, how close was this product in completing its end goal? ____
- Out of 10, how solid was the architecture? ____
- Out of 10, how solid was the testing? ____
- Out of 10, how solid was the UI? ____
- Out of 10, how solid was the performance? ____
- Out of 10, how solid was the accessibility? ____

## End Goal Completion
- [ ] What was their target audience?
  - [ ] Was this audience too broad or too narrow
  - [ ] Does the product fit the target audience?
- [ ] What were the user needs/goals?
  - [ ] Does the product meet the needs/goals?

## Usability
- [ ] Does the UI respond well with small + large screen size?
- [ ] Does the UI respond well to a rotation?
- [ ] Is it usable by a screen-reader?
- [ ] Is it usable for those with the most general form of colorblindness?
- [ ] Does the UI respond well to enlarging the font size?
- [ ] Do elements have tags/labels for accessibility?
- [ ] Do things jump/move weirdly?
- [ ] Are there any typos, missing icons or fonts?
- [ ] Any other usability issues?

## Performance
- [ ] Test on Lighthouse
- [ ] How long does it take to load on modern vs older systems?

## Code Cleanliness
- [ ] Are the code files structured in a file system?
- [ ] Do most code files lack function headers, comments, or useful naming conventions?
- [ ] Code duplication?
- [ ] Any that shouldn't be there (i.e. removed by a `.gitignore`) like `node_modules`or `.swp`files?

## Architecture
- [ ] What type of architecture did they use (e.g. Components)?
- [ ] How do elements communicate/receive information?
- [ ] What is the scoping? Example: does every element know about each other?

## CI/CD Pipeline
- [ ] Do they have linting? And for what (e.g. HTML, CSS, etc.)
- [ ] Does it publish JSDocs/some form of docs?
- [ ] Does it deploy to a site?
- [ ] How easy/efficient is it to use?

## Documentation
- [ ] Did they document their architecture?
- [ ] Did they document design decisions (ADRs)?
- [ ] Did they document testing?
- [ ] Did they document how the file system is structured or any files?

## Testing
- [ ] Was the test coverage sufficient?
- [ ] Do they have unit tests?
  - [ ] How close to core functionality vs verbose?
- [ ] Do they have performance tests?
- [ ] Do they have UI tests?
- [ ] How clean or well designed were the test cases?

## Agile Process
- [ ] Did they break down the work into issues?
- [ ] Did they show evidence of test-driven-development?
- [ ] Is there a project board?
- [ ] Design patterns?
- [ ] Number of branches?
- [ ] How clean were the branches?
- [ ] Is there a code review system? How well done?