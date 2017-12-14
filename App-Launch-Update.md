### Challenges
* We are currently experiencing technical difficulties in launching the app. The apk file is the core problem! We created the signed apk two weeks ago and finished our google play console. The apk file is successfully built and the analysis from android does not release any bug.
* However, there is one warning about mismatch in gradle build update, which has been occurring since we updated our Android Studio.
* Whenever we try to upload the apk file, the system responses is always "Failed to Upload. Try Again!"
* We checked out gradle and dependencies since we are using external libraries such as Amazon API and Google Firebase. We fixed the libraries and moved them to appropriate gradle file. 
* We submitted our request to Google Developers Help, and they directed us to the forum. 
* We were able to find a forum post, from this November that had a similar bug. Based upon the online comments and the post, some are saying the bug might be on Google's side.
![Google BUG](https://github.com/smalik02/BookClub/blob/MVP/GoogleAPKBUG.png)

### Updates
* In order to get feedback on our app, we ended up using the app on the emulator and uploaded it on our friends Android phones
* Currently, there is a bug for refreshing realm recylcerview, but has been fixed and will be pushed as the second update
* The recommendations section was only viewing one book, but we were able to fix that, and will be launched with the fix
* There were few comments on the color scheme for the books section, and we will make those changes for the second update.