<img width="831" height="482" alt="image" src="https://github.com/user-attachments/assets/edc7f944-1994-4056-8902-ba2fcc3821c8" />


This is a base function, but this will go in and check the letter, row, and position (column or character), and see how many of that letter is in the word, and then, for every time the letter is guessed, it will decrement by 1. The reasoning is that I wanted to have the code check to see if a word like 'SASSY' will have duplicate letters, and let's say the validWord that everyone is guessing for is SHARK, then only one S should appear. 

<img width="957" height="710" alt="image" src="https://github.com/user-attachments/assets/dbc51030-9d77-49d2-bd19-7d3835fb3118" />

before, this is what would happen whenever someone would guess. With the new code here and this logic in every single box, this would help force the letters to be displaying first any letters in the right spot, then letters in the wrong spot but in the word, and then any gray blocks for it not being in the word: 

<img width="886" height="307" alt="image" src="https://github.com/user-attachments/assets/8192e62c-b8fe-45c2-8deb-c6af7017a71d" />

If there are not any duplicates, or at least one letter not in the right spot, then return gray. But it will show green if right letter in the right spot, and yellow if right letter but wrong spot