### Completed
* We successfully implemented Realm as our local database. We switched from SQLite because Realm is a lot easier to use, once set up, and it is a lot faster. Since we are going to have numerous books for each user, we thought it would be better if we improved query speeds.
* We have set up authentication for users through Firebase. Firebase has a great set of tools, and the group presenting on it did a great job explaining it. We are also using Firebase for hosting our app.
* We updated the interface so that the user's books appear with relevant information.

### To Do
* We need to keep working on the interface because if the text on one item is too big, it does not auto scale.
* We have a bug where the settings icon (the three dots) is not appearing on the toolbar. Thus, the sign out button is not showing up. Once the user signs in, they are unable to sign out again.
* Implement goodreads API to fetch some basic recommendations for the user.
* Break down big activities into smaller sub-classes (such as firebase activity) so that other classes can reference helper functions, such as sign out or changing user information.

### Reflection
* We have realized that this app is going to be very complicated and planning is very vital. For example, when we were implementing user authentication, we had to think about which activity it should be placed in, and how should it switch to next activity. App development, in our opinion, is very difficult because we have to plan out the abstraction aspect of coding. Comp40 assisted in thinking about user, interface, implementation, and abstraction, however, 