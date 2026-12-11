# Vynciro

Vynciro is a simple list-making app that allows you to bind each item of a list to a condition, allowing them to each relate to each other as needed. 

> Vynciro is still in development. As such, documentation may be limited, outdated, or not yet implemented.

Steps:
- Create condition
- In a list, bind an item to that condition

You can then view the valid items (given the conditions), alongside their alternatives or invalid ones.

Example: 
You have the conditions, "Trip to France" and "Scuba diving", which both contain a true/false value. 
You then bind an item in your list by clicking the button in the toolbar, which opens a simple menu prompting you to search for your condition or create a new one. 
Following our example, you'd locate "Trip to France" and "Scuba diving", then type in your phrase or result. For example, "Scuba diving in France". If the Trip to France condition and the Scuba diving condition is true, it will display "Scuba diving in France" as a valid item in the list. You can then repeat this with another condition, for example, if Scuba diving is false, then "Find something to do in France" could be displayed. 

## How it's stored:
Vynciro notes are stored in an on-device database [AceBase](https://github.com/appy-one/acebase), alongside their conditions. 
Conditions apply globally, meaning that every note referencing a condition will change with that condition.

In the program, each list and item form a list of JSON objects.
Below is a demo of one object:
```
{ id: "12345", name: "Bucket List", items: [{ name: "Scuba Diving", requirements: {paris_trip: false, scuba: true}}, { name: "Paris Diving", requirements: {paris_trip: true, scuba: true}}]}
```

### Cloud storage? 
Possibly, but for now local-first due to security concerns, funding, and potential legal issues. 😅

## The name:
I derived the name from the Latin word for "bind", *vincire*, which is directly relevant to the project's goal.

## UI design/inspiration
I designed the UI entirely myself, with no use of AI tools. I was inspired by the clean design of other notes apps and opted for a similar layout.

## Release date?
I aim to release the first version in a few days, but development is a bit slow at the moment!

## Human-made?
Yep, by ME! I wrote this README too (hi!) 
AI *was* lightly used for things like Tauri setup and config, commit messages (README mostly), debugging, code review, etc., but **NONE of the project's main app code or UI is AI-generated; all main code is hand-made.**
In summary, I do all the important stuff, AI helps with the boring/monotonous/repetitive setup stuff.
