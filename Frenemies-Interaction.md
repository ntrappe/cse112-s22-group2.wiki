# Frenemies Interaction

## End User Feedback
- test what previews look like with removing incomplete sections instead of greying them out
  - for example: if a user did not do **notes** then we would only include **trackers** and **journal** as icons on the preview 
  - currently: if a user did not do **notes** then **trackers** and **journal** were highlighted in green and **notes** in grey
- said that **`Edit`** button intuitive: knows it deletes/modifies the previews
- said that new log icon was intuitive: knew it would create a new long

## Peer Developer Feedback
- let users create a log for any date
  - users may want to create a log for a past date because they didn't get the chance to record their thoughts
  - most important is creating a log for the future to note something they should do/have done for that day
  - this means we'd have to allow the user to click on the date in the daily log + select one from a calendar
- info page would be helpful on homescreen
  - in case icons or interactions aren't obvious, we could have an info button/icon on the homepage that would take them to a page explaining what to do
  - alternative would be for first time users, we do a walk-through explaining the different features
- no performance issues (yay)
- check if it's ok to be using section as a nav child (standard is usually a list element)
  - this is relevant to the homepage
- make sure that "hidden" elements like modals/buttons aren't just hidden to visual users but also disappear in the HTML so screenreaders don't pick it up
  - suggestion to use aria labels (like `hidden` value)
- set aria labels, especially on sections/containers
  - helps screenreaders to know instantly if section valuable by labeling it
- very impressed with our component architecture + custom events
- liked the emphasis on aria labels/screenreader compatibility
- make sure backend (like add/delete in local storage) is in sync with front-end (on inbox) --> maybe a background routine