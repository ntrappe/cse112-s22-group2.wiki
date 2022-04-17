#### Team: Brute Force II | Group 2

# Overview
| Date       | Evaluator   | Github Project Link      |  Final Score | 
| ---------- | ----------- | ------------------------ | ------------ | 
| 04-16-22 | Alejandro Marquez | https://github.com/y-e-e-t-c-o-d-e/tag.it | 5.1/10       |

# Evaluation

## Functionality - 35%
> Does it load on the page? Do all the features work? Does it do what something of that category should do? Also check how well it works on other devices, networks, browsers, and on mobile.

### Feature Check
- Sign Up feature works + sends for verification email
- Login works, Expects verified email
- Inaccurate error message when I try to add same course twice at once.
- Cannot invite instructors when creating a course 410 Error
- Comments do not appear right away and comments can have infinitely nested comments.
- Adding Classes is error prone: added classes may not show up immediately (only after logout), adding a class could give false errors.
- No option to delete classes, should have since I can add classes
- Password recovery system works
- Searching for tags works
- Mostly follows RWD expect for courses page
- Adding tags does not work
- logout works


#### Score: 6/10

## Readability - 25%
> Is it easy to intuit what the code does? Are there comments, function headers, good variable names? Are the files very long? Does the file system follow some logical order? How easy is it to understand what each file does? How easy is it to understand what calls what, inputs or outputs, and the connections between files?

### Code Readibility
- Little to no code comments
- Few function headers
- good vairable names
- Most files are not long <= 100 lines
![yeet_eval-comments](https://raw.githubusercontent.com/ntrappe/cse112-s22-group2/main/admin/media/images/alejandro/yeet_eval-comments.png)

### File system
- Seperated by front end and backend, which is nice
- Repo uses files system where main topic is the folder name and inner contents few files. Can get a bit messy when there are many nested folders, just for a few files.
![repo](https://raw.githubusercontent.com/ntrappe/cse112-s22-group2/main/admin/media/images/alejandro/yeet_eval-repo.png)

### System Diagrams
- Most of the diagrams were only helpful from the user perspective on how to achevie a goal.
- Diagrams failed to show the interaction between different files on site rather only described what each file does.
![diagrams](https://raw.githubusercontent.com/ntrappe/cse112-s22-group2/main/admin/media/images/alejandro/yeet_eval-diagram.png)

#### Score: 4/10

## User Experience - 20%
> Is it clear how to interact with the app? Where there signals for what to do, what happened, if something went wrong, etc. Did it feel natural/intuitive/easy? Designers typically evaluate this with a study of [affordances, signifiers, feedback, etc.](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/docs/DesignSlidesCSE110.pdf)

### Not Intuitive
- At first I thought I could a course by any name, but you can allow select from preset courses (unless you create the course).
- I thought creating the course would add it to the list of aviable courses, which it does, but it also treats it as if you are instructing the course.
- Processes of making and editing tags took a long time to discover

### Frustrating
- Did not understand the tagging system or how it seeks to aid the user. It felt overwhelming since many of the tags were preset and there were many tags per class.
- All updates I made whether it was comments or course edits or additions were delayed to take effect

#### Score: 4/10

## Tech Use - 10%
> Which tools, languages, or technologies did they use? How many? How much effort would it take for you to feel comfortable using those tools or writing in those languages?

### Tools Used
- Express.js (backend)
- React (frontend)
- Mocha + Chai (testing)
- FireBase (DB)

### Estimated ramp up time
- Since I have some knowledge of both Express.js and Firebase, I found that these tools should not be a hassle to learn at all. I estimate that at most it will take a week to learn Firebase and Express.js.
- However, I do not have experience in Mocha, Chai, or React. Thus I do not feel comfortable making a good estimate, but I'd say it could take up to a week and half to learn these 3 tool. But the more people that have experience in these tools the more knowledge we can share.

#### Score: 8/10

## Motivation - 10%
> How much do you want to work or do not want to work on this project?

- Personally I did not feel a strong connection to this project as I found the project to be very error prone which led to a bad UX :(

#### Score: 4/10