#### Team: Brute Force II | Group 2

# Overview

| Date       | Evaluator    | Github Project Link                                   | Final Score |
| ---------- | ------------ | ----------------------------------------------------- | ----------- |
| `04-17-22` | `Maggie Mao` | `https://github.com/nidhigiridhar/cse110-w21-group35` | `8.55/10`   |

# Evaluation

Create a copy of this guide for yourself and add it to the Wiki.

If you have issues in accessing the repo, contact the owner which you can find [here](https://github.com/ntrappe/cse112-s22-group2/wiki/04-15-Project-Eval-Part-I).

If you would like to add **images** to your write-up:

-   drop the image in `admin/media/images/<your-name>` in the repo
    -display it using `![<image name>](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/images/<your-name>/<file name>)`

If you would like to use a **video**:

-   drop the video in `admin/media/videos/<your-name>` in the repo
-   display it using `![<image name>](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/videos/<your-name>/<file name>)`

## Functionality - 35%

> Does it load on the page? Do all the features work? Does it do what something of that category should do? Also check how well it works on other devices, networks, browsers, and on mobile.

### Functionality tests

-   Starting / resetting a clock with buttons works
-   Starting / resetting a clock with hot key works
-   Alarm rings when I finish a work session
-   When I finish a work / break session, the corresponding circle turns gray
-   Streak and total pomo completed increases when I finish a work session
-   When on a break, we can't reset the clock (which is intended behavior)
-   The settings and help buttons work, and the respective popups can be closed
-   After changing the settings, the changes were properly applied
-   Only problem: refreshing the page resets the streak and total pomos completed to 0

### Performance

![Lighthouse audit report overview](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/images/maggie/evaluation/lighthouse-overall.png?raw=true)
![Lighthouse audit report performance metrics](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/images/maggie/evaluation/lighthouse-metrics.png?raw=true)
![Lighthouse audit report opportunies](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/images/maggie/evaluation/lighthouse-opportunities.png?raw=true)

While the performance is generally good, the load time could be improved, which is a minor problem at this stage, but eventually needs to be fixed

### Mobile performance

Though some texts are cut off on some devices, all the functionalities still work on mobile

#### Score: 9/10

## Readability - 25%

> Is it easy to intuit what the code does? Are there comments, function headers, good variable names? Are the files very long? Does the file system follow some logical order? How easy is it to understand what each file does? How easy is it to understand what calls what, inputs or outputs, and the connections between files?

### Structure

-   It is easy to tell what each file does just by its name
-   The tests, audio, and images are in their own folder

![Example of code that could be simplified](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/images/maggie/evaluation/file-organization.png?raw=true)

### Comments

-   Each function has headers
-   HTML file has comments about what each section renders

### Code cleanliness

-   Generally, the code is very easy to follow
-   Used CSS variables for better readability
-   Function / classes / tests have names that make sense
-   Nit: Repetitive code. Instead of calling `document.getElementbyId()` to get the same object for multiple times, we could save them into a variable. We could also combine switch statement cases that do the same thing (see screenshot below)

![Example of code that could be simplified](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/images/maggie/evaluation/code-nit-picks.png?raw=true)

### File length

Most files are of reasonable length (< 200 lines), with the exceptions of `timer.js`, `styles.css`, and `timer.test.js`

#### Score: 9/10

## User Experience - 20%

> Is it clear how to interact with the app? Where there signals for what to do, what happened, if something went wrong, etc. Did it feel natural/intuitive/easy? Designers typically evaluate this with a study of [affordances, signifiers, feedback, etc.](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/docs/DesignSlidesCSE110.pdf)

### General layout

-   Timer was big and in the center
-   All the buttons were obvious and do what the user would expect them to do

### UI clues

-   Disabled buttons are properly grayed out
-   Background color changes make it easy to tell the current state
-   After changing the settings, there is no feedback telling the user that the changes have been saved. I believe feedback is especially important in this scenario, since there is no 'save' button, and the user needs to press the 'x' button to close the popup, which would normally discard their changes

### Interactions

#### Great things

-   When hovering the 'start', 'reset', 'help', and 'settings' button, the cursor changes to pointer
-   When hovering the disabled buttons, the cursor does not change, which is expected behavior

![Active vs disabled buttons](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/images/maggie/evaluation/active-vs-disabled-buttons.png?raw=true)

#### Minor frustrations

-   When pressing space bar to start / reset a timer, the page shifts down
-   Hovering the close 'x' does not change my cursor to pointer
-   For the 'help' popup, the 'x' button does not stay at the top. You need to scroll all the way up to find the button
-   It is not obvious that we can press the space bar to start / pause a timer. We need to go into 'help' and read realtively carefully to find this information

![Disappeared x button](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/images/maggie/evaluation/disappeared-x-button.png?raw=true)

#### Score: 7.5/10

## Tech Use - 10%

> Which tools, languages, or technologies did they use? How many? How much effort would it take for you to feel comfortable using those tools or writing in those languages?

-   It mostly used vanilla HTML, CSS, and JavaScript, which is easy to follow
-   I don't have any previous experiences with JavaScript testing, but am happy to try and learn it
-   I am decently familiar with ESLint, and it shouldn't be too hard to pick up either

#### Score: 9.5/10

## Motivation - 10%

> How much do you want to work or do not want to work on this project?

I like this projects for sure! It is clean, easy to use, and has a well-organized code base. To be completely honest, I am amazed by the great code quality. In terms of functionality, code organization and readability, this project did a lot better than what my group did in 110
It is, however, a bit frustrating to test this project. There are indeed automated tests available, but in case part of the test fails, we literally need to wait at least 25 minutes to see what the screen looks like and debug from there. Unless there is another approach that I don't know of, I suggest adding a '1 minute' option to both work and break sessions for testing
Also, while it is a very smart decision to keep the features minimal in 110, I am a bit worried that we won't have a lot to work on for this project, since it is quite minimalistic

#### Score: 8/10
