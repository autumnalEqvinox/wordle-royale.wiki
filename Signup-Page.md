SIGNUP PAGE 

<img width="1919" height="677" alt="image" src="https://github.com/user-attachments/assets/26a2a0b4-1543-4b68-8d65-e1908c05cc5b" />


The signup page allows users to create an account through the input of a username, email address, and password. It also allows users to sign in through Google which automatically navigates them to the "play" option page in login. After users successfully signing up, they are then navigated to the same "play" option page in login. 

COMPONENTS

* signup/page.tsx - displays registration form and Google sign-in button. 
* Link - provides navigation back to the home page 
* LogOut - icon for the back to home button 

FUNCTIONS 

* handleSubmit() - prevents default form submission, checks for password validation, updates profiles, saves the user information, and sends verification email 

* createUserWIthEmailAndPassword() - creates the firebase authentication account 

* updateProfile() - sets user's Firebase display name to the username they entered 

* doc() - references the Firestore doc. with their UID 

* setDoc() - saves user and email in users->uid collection 

* sendEmailVerification() - sends an email w/ verification link


<img width="744" height="241" alt="image" src="https://github.com/user-attachments/assets/a8b5a3a8-f942-4047-8062-4c831f1602a9" />


FIREBASE

<img width="1680" height="661" alt="image" src="https://github.com/user-attachments/assets/bfa1ca87-b238-40f8-8e42-b3970dbbfdc3" />


