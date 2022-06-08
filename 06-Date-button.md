# Organizing daily log from fastest to longest actions

* Status: Accepted <!-- optional -->
* Deciders: Majority of the team <!-- optional -->

## Context and Problem Statement

How to display a date on a daily log and should we possibly allow to modify it?

## Considered Options

* **Option 1**: Have a set date for the daily log and you can't modify it
* **Option 2**: Allow to modify the date and somehow show that it is changeable by the user
## Decision Outcome

Chosen option: **Option 2**. Allow to modify the date with some sort of visibility of that it is changeable.


## Pros and Cons of the Options <!-- optional -->

-  Option 1: Less things to worry about for the user. The date is set and they are just good to go for the other parts of the daily log. However, the main problem comes if they somehow wish to write down notes for some other day or try to fill-out the daily log for the day the possibly missed. That wouldn't even be an option for the user if we select such design.


### **Option 2:**
* Pros: The user is able to modify the date for the daily log for the flexibility. The date itself is a different colored button so the user can easily see that it is intractable and they can just click on it to pick a date from a calendar.
* Cons: Compared to the other option, there aren't really any cons. The only one is most likely bugs that could come up with allowing the user change the date.


<!-- markdownlint-disable-file MD013 -->
