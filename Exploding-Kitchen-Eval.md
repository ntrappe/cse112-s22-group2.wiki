#### Team: Brute Force II | Group 2

# Overview
| Date     | Evaluator     | Github Project Link      |  Final Score | 
| -------- | ------------- | ------------------------ | ------------ | 
| 04-17-22 | Nicole Trappe | [Exploding Kitchen](https://github.com/cse110-fa21-group33/cse110-fa21-group33) | `/10` |

# Evaluation
Create a copy of this guide for yourself and add it to the Wiki.

If you have issues in accessing the repo, contact the owner which you can find [here](https://github.com/ntrappe/cse112-s22-group2/wiki/04-15-Project-Eval-Part-I).

If you would like to add **images** to your write-up:
- drop the image in `admin/media/images/<your-name>` in the repo
-display it using `![<image name>](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/images/<your-name>/<file name>)`

If you would like to use a **video**:
- drop the video in `admin/media/videos/<your-name>` in the repo
- display it using `![<image name>](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/videos/<your-name>/<file name>)`

## Functionality - 35%
> Does it load on the page? Do all the features work? Does it do what something of that category should do? Also check how well it works on other devices, networks, browsers, and on mobile.

### Recipe Card
- search bar does not work while editing or on one recipe card
- cannot remove all instructions or ingredients at once
- cannot remove last instruction or ingredient

### Main Page
- really enjoy that every time you type in something, you can see the results changing to match

### Browsers
- minor differences across Firefox/Safari (all fixable with a few css commands)

### Audience
- because of the graphics, colors, and focus on "challenges" and level of spicy, seems geared towards a young, male (likely college) audience
  - from this audience, they are likely to put little effort into writing elaborate descriptions or too many steps
  - more likely they want **time**, **images**, a **list of ingredients**, and brief **directions**
  - unlikely to go back to a recipe after making it and click `I Made This!`
- I'd prefer we target a different audience and move away from the challenges taking up so much focus

#### Score: /10

## Readability - 25%
> Is it easy to intuit what the code does? Are there comments, function headers, good variable names? Are the files very long? Does the file system follow some logical order? How easy is it to understand what each file does? How easy is it to understand what calls what, inputs or outputs, and the connections between files?

`<Your notes here>`

#### Score: /10

## User Experience - 20%
> Is it clear how to interact with the app? Where there signals for what to do, what happened, if something went wrong, etc. Did it feel natural/intuitive/easy? Designers typically evaluate this with a study of [affordances, signifiers, feedback, etc.](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/docs/DesignSlidesCSE110.pdf)

### Error Handling
- limited error handling
  - tested invalid inputs like `-1`, `abc`, `100000000000` on all the inputs to the recipe card
  - when given invalid inputs to **Scoville Heat Units**, user isn't warned but it looks like it defaults to a more normal range when submitting (thought you can only see this once you try to `edit` again)
- if a user doesn't input the right search, could be helpful to give some close/popular suggestions so it's not just empty

### User Control
- minimum of one step to recipe required (cannot remove all and start over)
- only can delete a recipe after clicking `edit` (might not be super intuitive?) 
- for each ingredient, must add name, quantity, and metric
  - this feels like a lot of clicking and steps and isn't the most functional
  - too much back and forth between click --> type --> click --> type, etc. (introduce keyboard shortcuts so can focus more on typing)

### Design
#### Affordances
- buttons clearly clickable from cursor change (no other visible change)
- slider not clearly clickable (no change)
- text box entries have cursor change but no other indication it's modifiable
- the recipe cards do seem selectable (visible change) which is great

#### Signifiers
- in recipe card, Prep and Cook Time each have 2 entry boxes but they don't have any labels
  - user might not be sure if this is supposed to be the min/max cook times
- slider bar not obvious that it's a filter for spice level
- like the obvious signifier of the chilly pepper for spice level
- I'd expect that clicking the check box on a direction or ingredient would cross out (strike through) that text
  - unlikely that a user would spend the time to check this off (for the audience)

#### Feedback
- overall, very little feedback that an action occurred
- nothing for error handling, suggestions, or visual changes that you pressed, hovered, etc.

#### Accessibility
- images need text labels
- ordering should be modified in some places
  - for example, on recipe card, `edit` or action buttons should be higher in hierarchy so the screenreader can find it before reading through a long description
- buttons like on directions should have labels to know the state and how to interact
- keyboard shortcuts should be added
- passes Deutanopia + Protanopia (red/green) [tests](https://www.toptal.com/designers/colorfilter)
- large font resizing well supported

#### Score: /10

## Tech Use - 10%
> Which tools, languages, or technologies did they use? How many? How much effort would it take for you to feel comfortable using those tools or writing in those languages?

- I'm a sucker for HTML, CSS, & JavaScript. I've had experience using all for 3 quarters now and I think they're more legible and easier to learn as a beginner. They'll also mirror some of the 110 labs so we'll have references if we need them. It won't take too much effort. 
- For the pipeline, they used GitHub Actions to run the linter (eslint), Jest testing, JSDocs generation, and Codacy security scans. I'm familiar with Actions, eslint, and Jest. However, I've never used Codacy so that'll require some learning.

#### Score: 10/10

## Motivation - 10%
> How much do you want to work or do not want to work on this project?

- There's so much potential here! A lot of the hard stuff: creating a recipe card, storing it, deleting it, etc. is already done. The vast majority of improvements can be on the UI, accessibility, and perfecting some features (like search). 

#### Score: 9/10