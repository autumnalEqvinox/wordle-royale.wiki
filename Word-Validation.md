In Wordle, if you type in random text, it will not be accepted because it is not an actual word. To handle word validation in Wordle Royale, there is a validWords.ts file inside the features folder that contains a list of all words used by Wordle. There is also function definitions for isValidWord and getRandomWord.

<img width="975" height="368" alt="image" src="https://github.com/user-attachments/assets/a1f4e9aa-365a-40ef-8860-660587471f6d" />

The first function checks if the word that is typed by the user is an actual word in the word list and is triggered in page.tsx for the on screen keyboard and for physical keyboards.

<img width="877" height="571" alt="image" src="https://github.com/user-attachments/assets/48e38d76-0d72-4d14-9e3b-604d740bc8dc" />

If the word is not valid, then it raises an alert that tells the user that it is not valid. 