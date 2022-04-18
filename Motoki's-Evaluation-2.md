#### Team: Brute Force II | Group 2

# Overview
| Date       | Evaluator   | Github Project Link      |  Final Score | 
| ---------- | ----------- | ------------------------ | ------------ | 
| 04-16-22   |  Motoki Shintani | https://github.com/cse110-fa21-group33/cse110-fa21-group33 | 8.35 /10 |
9 * 0.35 + 8 * 0.25 + 8 * 0.2 + 7 * 0.1 + 9 * 0.1

# Evaluation

## Functionality - 35%
> Does it load on the page? Do all the features work? Does it do what something of that category should do? Also check how well it works on other devices, networks, browsers, and on mobile.

### Feature Check
- Almost all the functions the app is supposed to have are there and work perfectly
- There is a security issue that every user has a right to edit/delete uploaded recipes in the current version
- You can search recipe by name, change spiciness or select challenges to find the right recipe, and also create your own recipe and upload it.

#### Score: 9/10

## Readability - 25%
> Is it easy to intuit what the code does? Are there comments, function headers, and good variable names? Are the files very long? Does the file system follow some logical order? How easy is it to understand what each file does? How easy is it to understand what calls what, inputs or outputs, and the connections between files?

- Good amount of inline comments. It really helps me read the code
- Variables and methods are well-named
- They put several README.md file for explaining the specific packages used and showing how to download them 
- Also it has meeting notes uploaded in the repo. It may help us follow each step of implementation and figure out what functions we can add
- File structure is a bit messy, especially around the root directory

#### Score: 8/10

## User Experience - 20%
> Is it clear how to interact with the app? Where there signals for what to do, what happened, if something went wrong, etc. Did it feel natural/intuitive/easy? Designers typically evaluate this with a study of [affordances, signifiers, feedback, etc.](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/docs/DesignSlidesCSE110.pdf)

- Most of the features are very intuitive and easy to use
- Slightly hard to read the ingredients and directions of a recipe
- Any users can edit any recipes uploaded, which is not secure if someone tries to delete all of them

#### Score: 8/10

## Tech Use - 10%
> Which tools, languages, or technologies did they use? How many? How much effort would it take for you to feel comfortable using those tools or writing in those languages?

### Tools Used
- This project mainly consists of HTML, CSS, and JavaScript so I believe it doesn't need too much effort to just understand the code.
- They also utilized Dexie.js, Jest, ESlint, and some other tools that I haven't touched before. However, I'm assuming that it doesn't cause big trouble implementing other features since most of them are for error checking or testing.

#### Score: 7/10

## Motivation - 10%
> How much do you want to work or do not want to work on this project?

- I think this project has so much potential to work on. One of the features which I believe useful is the feature that the site automatically read out the directions of the recipe once a button is clicked.
- Also the site should have input checks before uploading a recipe. Now a user can create a recipe with no photos/instructions.

#### Score: 9/10