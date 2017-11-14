### Tasks Completed
* We worked on improving the color scheme of the app, from basic blue and red to a more dark layout with light blue as primary and dark red as the accent. It definitely makes the app look better and not like the tiny app
* We finally got the settings action button to show up! It turns out that we were incorrectly overwriting our action bar in our layouts
* We also switched different activities into one major activity with fragments. This allows for a more user friendly interface and reduces the need for starting new activities whenever an individual switches the current task. This required a lot of work, as we had to use fragmentmanager and Pageradapter. We think that working with fragments really opened our eyes to how activities and fragments are connected, and how android queues tasks. For example, one can use the ViewPager with a FragmentPagerAdapter to create swipe interfaces. The FragmentPagerAdapter code is much cleaner than a regular adapter, and it controls instantiations of the individual fragments
* We also fixed the bugs with having numerous tabs. Since we are using fragments, each tab is its own fragment within the main BookListActivity
![Fragments Breakdown ](https://github.com/smalik02/BookClub/blob/MVP/app/src/main/res/drawable/Fragments.png)

### To Do:
* The goodreads API is limiting our usability, and we are unable to get recommendations. Thus, we are going to use amazon products API. However, we think we need to make an associates account. Maybe it is covered in AWS account, and if so, we will make a AWS account
* We are going to improve the UI further by switching from basic listview to recyclerview as it allows for animations and customizations. This will also allow us to pull images from the web and display them for each book the user has in their list
* Get ready to push the app to the Google Store (most likely over the weekend, as we are still working on the logo and small fixes)