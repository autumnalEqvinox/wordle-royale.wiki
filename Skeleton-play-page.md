<img width="626" height="442" alt="image" src="https://github.com/user-attachments/assets/3749d975-59ae-457b-9d57-6fbd2288408a" />

<img width="706" height="560" alt="image" src="https://github.com/user-attachments/assets/1e918d3a-6e47-4647-ad50-538cdc1cab7b" />


I created a skeleton page that when the user logs into the game and the game is not done loading that it will show grayed out letters and a 5 by 6 box grid. 

I did a mapping and created 6 rows each with 5 boxes. The code is very simple, as it is just boxes. 

The function mapping: Array.from({ length: 30 }, (_, index) 

This code says to make 30 boxes, and to assign the keys as the index in the style starting from 1 to 30. Here is the code that restricts the boxes to have a shape: className="grid grid-cols-5 grid-rows-6 gap-2"

This className says to take the below code, the Array.from({ length: 30 }, (_, index)), and place in a grid format with 6 rows and 5 columns