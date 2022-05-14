#### Team: Brute Force II | Group 2

### Overview
| Date       | Time      | Type of Meeting          | Where   | Note Taker |
| ---------- | --------- | ------------------------ | ------- | ---------- |
| `05-13-22` | `5:00pm`    | `e.g. planning, kickoff` | Zoom    | `Maggie`     |

### Retro, what to improve
- Alex: Wants to start taking initiative instead of Nicole carrying us
- Mingyu: We put too much time doing things that are not coding. Wants to be more proactive and put more time, communicate more with the team
- Motoki: Thinks we should be more responsible instead of waiting for work to be assigned to us
- Maggie: Taking on initiative, don't have to wait until weekly meeting to work on stuff. Communicate about questions
- George: Wants to actually start putting work into the project
- Angelica: Was nervous to mess up. Will continue to reach out for help / clarifications
- Baitong: Was nervous on communicating with others. Will also take more initiative
- Rudy: Appreciates when anyone talks. Whole point of the project is for everyone to learn to build confidence. Midterm made us lag on design, which impacted everything else. Biggest issue: Communication. Need to up our pace
- Nicole: Felt frustrated this past week because she was pulling too much weight (We appreciate you Nicole <33 will make sure to put in more work). We need standups to know where things are in the pipeline. Would be nice to have more support. Will put more definitive tasks

### Team / Generic Action items
- Please do standups
- Link the meeting notes in the wiki
- Feel free to look at issues, or create your own when at a loss of what to do

### Design
- Todo: Default the entry date to today
- Todo: See results of trackers over time
- Todo: Eventually add color scheme customization
- Question: What happens when you click on a day?
- Question: How would you put down a task that's due in a few days / weeks?
- Question: Daily log should be a priority, progress can wait

### MVP
- CRUD: Create something, fetch it, change it, delete it
  - Default date, the ability to change dates 
  - Functionalities are most essential, don't necessarily care about how it looks at this stage
  - Backend: Handle saving the HTML element
  - Frontend: Create the UI. Adding error messages for user interactions
    - Two HTML pages: One for choosing which log, one for the actual entry
- Split the tasks into components that people can work on
- We can avoid authentication and password protection, anything like that later as add-ons

### Assigning roles
- Backend: Motoki, George, Mingyu(✨)
- Frontend, edit team
  - Deleting stuff
  - Displaying the summaries of each daily log
  - Members: Angelica, Maggie(👉👈), (Rudy), (Nicole)
- Frontend, create team:
  - Creating the UI that allows the user the edit a daily log, or create a new one
  - Members: Alex(✨), Baitong, (Rudy), (Nicole)

### Todo
- Backend
  - Given a custom component, see if you can change / delete it
  - Create functions for e.g. Deleting all components
  - Make sure you can id each component / log
  - Need to return a success / error message
- Frontend, logs
  - Implement the different sections, getting them in place
    - Semantic HTML, use `<section>` tags
  - Journal: Should be the most straightforward part, default title
  - Notes: Hitting enter should create a new line, default title
  - Trackers: Make sure it's clickable
  - Date: Use JS call to fetch current date
  - Outputs: Changed at all? Saving?
    - Making the save button grey out if nothing is changed
  - Inputs: New or previous log
  - Potentially: Create custom component that is a preview of the daily log
- Frontend, inbox
  - How to display each preview custom components
  - How the edit button changes the toolbar display of the page
  - Delete buttons: Make sure they are clickable
  - Create button: Make sure it's clickable
  - Error messages: Are you sure you want to do this? Wtf are you doing? 😳
  - Inputs: Whether the logs are successfully fetched
  - Outputs: What is to be deleted

### Moving forward
- Finish tasks (check in) by Sunday night, see what we can add and remove by then

### Misc
- Nicole went through design
- Midterms: Finish grading by Monday 8am

Meeting adjourned <33

### Attendance
- [x] Rudy Kassem
- [x] Alejandro Marquez 
- [x] Angelica Consengco
- [x] Baitong Hu
- [x] George Gavrilov
- [x] Mingyu Li
- [x] Motoki Shintani
- [x] Maggie Mao
- [x] Nicole Trappe