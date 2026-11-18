<img width="901" height="487" alt="image" src="https://github.com/user-attachments/assets/ff697689-4c26-48d4-982d-cd95e2e06607" />

In this snippet of code, we have a timer that will decrement as we get the board and guesses and round set and cleared as we move into a new room. So what This code is doing is it is changing the room by increasing the roomId by one, and it saves the user into the database to display who won the current round. 

runTransaction makes the effect global, meaning if someone submits the correct word but leaves that it will still process the command in the background. 

Towards the bottom, I have these functions set to turn off the pop up window and the function that is stopping players from guessing more as the round clears. We also clear every user's database of guesses locally so they can see that the board is empty. And since the roomId is on a new room, there is a fresh database for users to guess into. 