### Lint
* We ran lint and received numerous warnings and one error. The error was related to inconsistent gradle versions for different app support features
* The error was specifically highlighting two different places for the bug. Examples include com.android.support:support-v4:24.0.0 and com.android.support:animated-vector-drawable:23.4.0
* We went through hidden folders and changed all of them to API 23. But the bug is still present
* We plan on correcting these versions as we keep working on the app
* Also, this bug is not necessarily our bug since we have never edited animated-vector-drawable file
* The other warnings were improved. We will update the borderless button soon because we are trying to get a good UI (color schema, etc) done together
* Since we do not have our logo yet, so we did not remove the firebase's standard picture yet

* Overall, lint was a very helpful tool because it gave a basic breakdown of different warnings. However, it only looks them from a functional aspect. Security is not necessarily tackled by lint. We are planning on using warnings to improve the UI because it highlighted the borderless features, unused resources, TextView internationalization, and using left/right instead of start/end attributes. In our opinion, lint made us appreciate Android Studio a little bit more as we got a nice overview of our warnings and errors, along with recommendations and explanations. However, since our error was related to android studio itself, we again realized the pain of mobile development. 