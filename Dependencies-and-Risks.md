# Risk 1: Performance and Speed with UI
Since we will have multiple screens with their own interaction, we do not want screens overlapping and causing conflicts
with other screens. We will be using fragments to avoid this issue. Layouts and action listeners are contained in the separate fragments.

# Risk 2: Exclusivity and the Autism Spectrum
We also realize that the Autism Spectrum is extensive and that our app addresses only a sliver of this. While we hope to develop a mobile app that is as inclusive as it can be, we will keep our focus very concentrated for the purposes of this project.

# Risk 3: Designing a Secure Database
Since all users will be required to create an account to use the application, we will have to make the database secure when fetching user login information. Database should not be readable/writable by no one, only the application should have that control. 

# Risk 4: UI and Functionality
The UI must react appropriately as it was programmed. If a user clicks on the task tab, they should be able to see what is supposed to be listed in the task tab. Therefore, it is important that background processes can render the UI correctly.

# Dependencies
## APIs
* [Firebase](https://firebase.google.com/docs/?authuser=1)
* [Imgur](https://apidocs.imgur.com/)
* [Android V4 Support Library](https://developer.android.com/topic/libraries/support-library/index.html)
* [MPAndroidChart](https://github.com/PhilJay/MPAndroidChart/wiki/Getting-Started)

## Toolset
* CircleCI
* GitHub
* Android Studio
* JUnit
