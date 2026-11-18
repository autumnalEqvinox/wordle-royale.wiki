<img width="920" height="302" alt="image" src="https://github.com/user-attachments/assets/df61b833-5df0-4fa7-83cf-55c6625845ba" />

<img width="1392" height="445" alt="image" src="https://github.com/user-attachments/assets/adbaa54e-72c2-4f4d-b057-9503ac662a0c" />

I have a global has_won feature in the firebase that will flag true when someone guesses correctly, and will turn of as the board finishes resetting. 

The reason is as the handleSubmit button inside the Enter logic page. I want to make it where if someone gets the word right, everyone sees the pop up and not just the person who submitted the word. This way, now everyone will see the popup. But teh code up top still makes it where you can click off, but it will not let you register types or submit guesses to allow for equal and fair guesses.

Here is the logic that turns it off in our board resetter: 
<img width="361" height="187" alt="image" src="https://github.com/user-attachments/assets/077e65ff-3fbf-49cc-a8d7-76078a67080d" />


If it needs to be turn on, it will be the same setup, but turning on setHasWon and our setHasWonRef, which our setHasWonRef is the value: 
const setHasWonRef = doc(db, "game", "has_won");