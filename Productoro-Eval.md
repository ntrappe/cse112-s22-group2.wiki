#### Team: Brute Force II | Group 2

# Overview
| Date       | Evaluator   | Github Project Link      |  Final Score | 
| ---------- | ----------- | ------------------------ | ------------ | 
| `04-17-22` | `Angelica Consengco` |`https://github.com/nidhigiridhar/cse110-w21-group35` | `7.275/10`       |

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


`Most features worked as intended as per the app description, including all graphics being rendered. However, what didn't work includes: slight bug in keyboard shortcuts (need to toggle to reset in order to start timer), and dots above timer either did not work or they did, but no description of what their purpose is was given. `
#### Score: 8.5/10

## Readability - 25%
> Is it easy to intuit what the code does? Are there comments, function headers, good variable names? Are the files very long? Does the file system follow some logical order? How easy is it to understand what each file does? How easy is it to understand what calls what, inputs or outputs, and the connections between files?

`+ clear function/class headers in js files (see image below)`  
![example header](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/images/angelica/example-comment.png)  
`- tests are not commented with description of test`  
`- could use more inline comments in all files`  
`- only a mention of documentation but could not find it, however src files are easily enough navigatable`
`+ src files are organized in a meaningful, easy to understand hierarchy that can also be found on the homepage (see image below)`  
![file hierarchy](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/images/angelica/repo-org.png)  


#### Score: 6/10

## User Experience - 20%
> Is it clear how to interact with the app? Where there signals for what to do, what happened, if something went wrong, etc. Did it feel natural/intuitive/easy? Designers typically evaluate this with a study of [affordances, signifiers, feedback, etc.](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/docs/DesignSlidesCSE110.pdf)

* `Signifiers: + clear start button, + thorough instructions, + clear settings button, + large font size`  
* `Affordances: + start button greyed out when timer is on which indicates it is running and when you press reset the buttons toggle, + most buttons become greyed out to show user clicked it, - unclear what dots above timer are supposed to do and what the colors mean (could be linked to it not functioning properly) (see below)`
![example header](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/images/angelica/dots.png) 
* `Feedback: + useful counter that indicates how many pomodoros are completed, - unclear how "streak" feature works (is it tied to user session cookie?)`  
* `Natural Patterns: + simple UI/UX that centers around the timer which is the main focus, so I'd say this shows meaningful design choices, + natural way to toggle settings (see image below)`
![example header](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/images/angelica/settings.png) 

#### Score: 8/10

## Tech Use - 10%
> Which tools, languages, or technologies did they use? How many? How much effort would it take for you to feel comfortable using those tools or writing in those languages?

* `Javascript, CSS, HTML - I have minimal experience in all three, however I have seen it in CSE 110 and also CSE 127 so I think I could try to manage, however there would definitely be a learning curve`  
* `Babel-Jest and Cypress frameworks - no personal prior experience or knowledge`  
* `EsLint and JSDoc for pipeline - slight exposure but would feel as if I would be starting from scratch to learn`  

#### Score: 4/10

## Motivation - 10%
> How much do you want to work or do not want to work on this project?

`I think that this project has a great foundation in both the working app and also the code base. I think that with a strong foundation, we could focus a lot more on optimization and adding features so it is appealing to take this project on. However, the nature of the app is quite simple, as it a timer so I feel like that might limit creativity because there is only so much we can add feature-wise without overdoing it. I would be interested to transform this project visually due to its simple nature in function. So, overall I would be satisfied and comfortable working on this project from its current state.`  

#### Score: 8/10