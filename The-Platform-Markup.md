![The Platform](https://github.com/smalik02/BookClub/blob/images/images/The_Platform.png)


### The Platform & APIs
* Our platform will have a main database that our app will leverage. We use SQLite interface for our database.
* In order to populate the database, we will use the goodreads & amazon reviews APIs to gather book reviews, genres, and basic book informations (such as author, title, years, etc).
* We will also use the amazon and goodreads APIs, along with a machine learning library (still to be determined), to provide new book recommendation in the Discover section of the app.
* We are going to use the Facebook API to get users contacts, which will allow users to track what their friends are reading. This will not necessarily interact with the machine learning API. We are still thinking about linking different users together in order to display information in the Feed section of the app. 
* We are going to use PayPal & Stripe APIs to manage transactions for the subscription model, where we send books to users monthly based on their reading habits & preferences. 