<img width="713" height="772" alt="image" src="https://github.com/user-attachments/assets/62475694-5625-4ce4-9e3d-3d073a7c8e2b" />

For each letter button underneath the letter boxes, I have this code. 

The className uses backticks because I wanted to add a function that would change the background of the letter based on the placement of the letter and if it has been guessed properly in the right spot, guessed in the wrong spot but in the word, or does not belong in the word at all. 

Before explaining how this works, I am going to explain what bIsGreen does. 

Here is a photo of the function: 
<img width="808" height="580" alt="image" src="https://github.com/user-attachments/assets/c28f9645-c6aa-4796-acba-af6d8e580751" />


The idea of this is to do a loop over each letter in a guessed word and if any b's have been guessed in the right spot, then return a green background color. Otherwise, if b is in the word but has not been guessed in the correct spot, then return a yellow background value, and return a gray background if b does not belong in the valid word. 

Quick note about styling. I use 300 in bg-gray-300 to represent initial value, meaning it has not been used yet for letter guessing. 400 in bg-green-400, bg-yellow-400, and bg-gray-400 means that the letter has been guessed. And I added a hover effect, that if the letter is either bg-gray, bg-yellow, or bg-green, that the color will get darker by a shade of 100 more. So a grayed out letter will turn to a shade of bg-gray-500, or a greened out letter would turn to be bg-green-600, or a yellow letter will turn to be bg-yellow-500 if hovered over. And then the display sets back to 400. Even if the letter has not been guessed, I still have this styling so that a bg-gray-300 letter would still turn to a shade of bg-gray-500. 

I also added a pressedKey feature, which reacts to the keyboardDetector that was built to listen for keyboard inputs. The code checks to see if the letter has been pressed down or let up, and if it has, then it should flash the letter that was pressed, like a water droplet. 

Back to the code, 
<img width="713" height="772" alt="Screenshot 2026-11-18 123335" src="https://github.com/user-attachments/assets/27b538a5-e47a-49f3-b60e-40d3f515e4bf" />

Here in the code, this is why I have these comparisons to set the correct values, whether to set it to be yellow, green, or gray if guessed, show a pressedKey effect, or a hover effect. 

The onClick feature works the same as if the user is guessing. It stops the text that the user is using to guess from being more than the allotted space, which is 5 characters/letters. 