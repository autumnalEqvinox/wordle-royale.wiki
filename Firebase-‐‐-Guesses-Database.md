<img width="1583" height="620" alt="image" src="https://github.com/user-attachments/assets/a797503c-c8cc-4af4-b56b-377d2971fd25" />

Here in firebase I made a room called round-1, where it was supposed to create multiple rooms, but as I was coding, I realized all I needed to do was increment the currentRoomID and the guesses will look as if they refreshed. This does provide a database of guesses for us to see if what and who guessed each word in each round. 

When the room updates, it will pull every guess with the same roomID according to the currentRoomID, and display them on the user's page. 