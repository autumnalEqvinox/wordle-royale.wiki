LOGIN PAGE 

This page allows users that have already signed up to log in using their email address and password through Firebase Authentication. Once signing in, users are able to see their display name, navigate to the play page, or log out. There is also a button at the top left corner that allows users to navigate back to the home page. 
<img width="961" height="537" alt="image" src="https://github.com/user-attachments/assets/58ba3a78-6f6f-434d-aef0-4bd64b932d5d" />

COMPONENTS

* login/page.tsx - file for displaying the login form 
* link - provides navigation from page to page 
* Swords & LogOut - icons used for the buttons on login page 

FUNCTIONS

* handleSubmit() - prevents the default form submission, trims the email, and attempts to sign in and then displays whether the submission was successful or a failure. 

* signInWithEmailAndPassword() - authenticates email and password through Firebase 

* onAuthStateChanged() - monitors authenticaiton changes and updates the current user and loading state

* handleLogout() - responsible for logging users out 

* unsubscribe() - pages stops listening for authentication when the user navigates out of play page / when the page component unmounts. 

FIREBASE

The Firebase Authenticator handles the sign-in, sign-out, and authentication of each user and is connected through the imported "auth" from firebase 
<img width="1202" height="811" alt="image" src="https://github.com/user-attachments/assets/2f42731d-d7fa-4ab2-a35b-171c04ab0956" />


