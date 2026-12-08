# Vynciro

Vynciro is a simple note-taking app that allows you to bind each item/section of a note to a condition, allowing them to each relate to each other as needed. 

> Vynciro is still in development. As such, documentation may be limited, outdated, or not yet implemented.

Steps:
- Create condition
- In a note, bind a statement to that condition

You can then view the valid conditions, alongside their alternatives or invalid ones.

Example: 
You have the condition, "Spain trip", which contains a true/false value; whether or not you are going to Spain. 
You then bind a phrase in your note by clicking the button in the toolbar, which opens a simple menu prompting you to search for your condition or create your own. 
Following our example, you'd locate "Spain trip", then type in your phrase or result. For example, "Visit Madrid" if the Spain trip condition is true. You can then repeat this with another condition, for example, if Spain trip is false (not going to Spain), then "go on holiday" could be displayed. 

## How it's stored:
Vynciro notes are stored as standard .md (Markdown) files on your device. Upon opening them, it might look slightly different to normal .md files, featuring Vynciro's custom syntax for binding, as shown below.
```
<bnd:"Spain trip"=false> Visit Madrid </bnd>
```
### Cloud storage? 
Possibly, but not yet. 

## The name:
I derived the name from the Latin word for "bind", *vincire*, which is directly relevant to the project's goal.

## UI design/inspiration
I designed the UI entirely myself, with no use of AI tools. I was inspired by the clean design of other notes apps and opted for a similar layout.

## Human-made?
Yep, by ME!
AI *was* lightly used for things like Tauri setup and config, cross-platform weirdness, debugging, code review, etc. **None of the project's main app code or UI is AI-generated.**
In summary, I do all the important stuff, AI helps with the boring/monotonous/repetitive setup stuff.
