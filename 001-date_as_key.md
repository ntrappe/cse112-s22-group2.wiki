# Use the date as the key for key-value pairs storage.

* Status:  accepted 
* Deciders: Mingyu Li, George Gavrilov, Motoki Shintani

## Context and Problem Statement

LocalStorage utilizes key-value pairs in its storage. While the value could be anything that we would like, we were uncertain if we wanted to use the 'id' as the key. 

## Considered Options

* id
* uuid
* date

## Decision Outcome

Chosen option: "date", because date is particularly unique in our project (one unique log for one day). Meanwhile, any sort of "id" does not provide information as straightforward as "date" does.