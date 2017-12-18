### Technical Learning Objectives
* We were able to develop a multi-tiered app in Android (User Interface displaying the data, database interface and async tasks for fetching information via amazon apis, and the local database)
* We were able to connect our app with variety of APIs, such as Firebase and Amazon Reviews & Amazon Associates API
* We gained an understanding of how to change gradle versions and sdk compile versions, and also understand how that impacts different types of libraries the app uses
* We were able to deploy a local database for the users using Realm
* We used recyclerview to implement Realm, which required to us to build few adapters to handle view updates from creating new books and deleting current books
* We combined the recyclerview with Fragment layouts, which allowed us to program async tasks (such as pulling book recommendations from the web and deleting items from realm database)
* We implemented a webview in one of the tabs, which required us to handle SSL errors for secure connections
* We learned how to parse xml responses from Amazon Reviews and Associates API
* We understood how Override functions work for Fragments and how to connect them with the activities

### Profession Learning Objectives
*

### Improvements for Ming
* 

### Mistakes and How to Further Improve the Experience
* Understand that mobile development is going to be far worse than we originally thought
* We ended up jumping into coding without whiteboarding our design. We had done the wireframes, however, those were not entirely based upon how the coding and the backend would be structured
* Also, once a platform is picked, we should stick to it. We ended up switching from SQLite to Realm halfway through our development, and switched our UI from listview to recyclerview. In addition, we moved away from multiple activities to fragment activity
* All of this caused us to rewrite a lot of the code! We were able to learn a lot of different features of android, but slowed down our development
* We would also divide up the tasks more clearly. Due to the outside workload, we couldn't always meet our set deadlines. If we had set clear tasks of tackling one objective at a time, instead of diving straight into Book Recommendations, which required switching to fragments, understanding webview, ssl errors, amazon apis, and xml parsing, we would have divided tasks into more digestible sections. 

### Changes to Mobile Development
* The main bug that held our app deployment was the mismatch between different sdk and gradle versions
* We started with sdk 23, however, a lot of the support and design libraries were updated for v26+, and once we updated our android studio, the buildToolsVersion changed to 26 and the tools gradle changed to 3.0.1. This created a lot of mismatch in the layout files. We tried changing the tools gradle to the previous version, but were unable to do so
* We ended up changing some of the libraries to 23.4.0, which was the lowest google would let us go for recyclerview
* If we were able to launch on a more recent sdk version, a lot of the bugs for displaying the layouts correctly would have been easy to solve