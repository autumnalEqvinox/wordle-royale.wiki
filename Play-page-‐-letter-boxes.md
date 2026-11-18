<img width="966" height="507" alt="image" src="https://github.com/user-attachments/assets/d7574a00-ee60-4bd3-8137-1fd265dce1b6" />

Here is code that is structured to fix each and every grid in this shaping with className="grid grid-cols-5 grid-rows-6 gap-2"

This would represent the first row and the 4th letter.

A couple things to keep in mind of. For guessedTextLength, the value of this is saved to be a length of every guessedText, since the guesses are infinite, but I set this to be the length of them minus 5. The reason is since this is the first row, and there will be 5 rows displaying words, I want to show the 5th last guess. 

The sixth row will be left blank, though there is code saved for it to handle logic. 

While you see it here, there is also a check to make sure that the letter in this box either matches exactly the placement in the word as the fourth guess, which would display a green box for this row while that letter in this this box, or it will display yellow if it belongs in the word but not in the right spot, or gray if it does not belong in the word at all. 

This logic essentially locks the letter to be displayed only in this box for that guess. 
<img width="891" height="252" alt="image" src="https://github.com/user-attachments/assets/24409701-9248-4aa0-bc39-feeb25017eea" />

Since the guesses are stored into a database, this code checks to see if there is a guess (displaying either the first guess for this round or the 5th last guess if there is an overflow of over 5 guesses in the database). 

guessedText[guessedTextLength] != null && guessedText[guessedTextLength] != ""
This string comparison just checks to see if there is a guess and if it is not blank. Just two edge cases to verify there is an actual guess to display. 

guessedText[guessedTextLength][0]
This code says to display that guess, but only the first letter in that word, which is why [0] is here to indicate the character to be displayed in the word. 

If there is not a guess, meaning guessedText[guessedTextLength] == null or an empty string, denoted as "", then it shall do this comparison: 
guessedText.length == guessedTextLength
This check asks to see if the database is empty. If there are no guesses, then the user's current word that they are typing, denoted as text, should display the character for this column, which is text[0]. if there is no text[0] in text, then show an empty string for this box. 

This code is the same for all of the 30 boxes, except I increment guessedTextLength by adding +1 for the second row, +2 for the third, and so on and so fourth. 

I also change the [0] to be [1], [2], [3], and [4] to represent the second, third, fourth, or fifth letter placement for these columns while in these rows. 
