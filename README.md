# Vynciro


> Vynciro is still in development. As such, documentation may be limited and outdated.

# How it works:
Vynciro is a simple note-taking app that allows you to bind each item/section of a note to a condition, allowing them to each relate to each other as needed. 

Steps:
- Create condition
- In a note, bind a statement to that condition

You can then view the valid conditions, alongside their alternatives or invalid ones.

Example: 
You have the condition, "Spain trip", which contains a true/false value; whether or not you are going to Spain. 
You then bind a phrase in your note by clicking the button in the toolbar, which opens a simple menu prompting you to search for your condition or create your own. 
Following our example, you'd locate "Spain trip", then type in your phrase or result. For example, "Visit Madrid" if the Spain trip condition is true. You can then repeat this with another condition, for example, if Spain trip is false (not going to Spain), then "go on holiday" could be displayed. 

# How it's stored:
Vynciro notes are stored as standard .md (Markdown) files. Upon opening them, it might look slightly different to normal .md files, featuring Vynciro's custom syntax for binding, as shown below.
```
<bnd:"Spain trip"> Visit Madrid </bnd>
```

## The name:
I derived the name from the Latin word for "bind", *vincire*, which is directly relevant to the project's goal.

## Human-made?
Yep, by ME! **As of right now, no AI was used in the development of this project.**

**Possible** future uses for AI:
- Feedback
- Debugging
- Marketing
- Research
- Ideas
- Porting to other devices
- Security verification
