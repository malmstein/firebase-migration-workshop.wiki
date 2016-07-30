## What do we want to achieve?

* Learn about Firebase and it's benefits
* Practice the migration of services to the new Firebase platform
* See the data coming through Firebase

---

## Getting started

This repository contains an Android application to show Super Heroes information:

![ApplicationScreencast][applicationScreencast]

This Application is based on three Activities:

* ``SuperHeroesLoginActivity`` logs the user into the application using a Twitter account

* ``SuperHeroesActivity`` showing a list of super heroes with name, photo and a special badge if is part of the Avengers Team.

![MainActivityScreenhot](https://github.com/malmstein/firebase-migration-workshop

* ``SuperHeroDetailActivity`` showing detailed information about a super hero like his or her name, photo and description.

![SuperHeroDetailActivityScreenshot][superHeroDetailActivityScreenshot]


The application architecture, dependencies and configuration is ready to just start writing tests. In this project you'll find  ``Dagger2`` configured to be able to replace production code with test doubles easily and Espresso to be able to interact with the application user interface.


## Tasks

Your task as Android Developer is to **migrate all third party services to the Firebase platform**.

**This repository is ready to build the application, pass the checkstyle and your tests in Travis-CI environments.**


Our recommendation for this exercise is:

  * Before starting
    1. Fork this repository.
    2. Checkout `migration-start` branch.
    3. Execute the application, explore it manually and make yourself familiar with the code.

  * To help you get started, these is the recommended order to migrate services:

    1. Analytics
    2. Authentication
    3. Crash Reporting
    4. Push notifications
    5. A / B Testing
    6. Cloud Test Lab

[karumilogo]: https://cloud.githubusercontent.com/assets/858090/11626547/e5a1dc66-9ce3-11e5-908d-537e07e82090.png
[espresso]: https://google.github.io/android-testing-support-library/docs/
[dagger2]: http://google.github.io/dagger/
[testDoubles]: http://www.martinfowler.com/bliki/TestDouble.html
[applicationScreencast]: https://github.com/malmstein/KataSuperHeroesAndroid/blob/master/art/ApplicationScreencast.gif
[mainActivityScreenshot]: https://github.com/malmstein/KataSuperHeroesAndroid/blob/master/art/MainActivityScreenshot.png
[superHeroDetailActivityScreenshot]: https://github.com/malmstein/KataSuperHeroesAndroid/blob/master/art/SuperHeroDetailActivityScreenshot.png
[androidTestingDocumentation]: https://google.github.io/android-testing-support-library
[espressoCheatSheet]: https://google.github.io/android-testing-support-library/docs/espresso/cheatsheet/index.html
[espressoIdlingResources]: http://dev.jimdo.com/2014/05/09/wait-for-it-a-deep-dive-into-espresso-s-idling-resources/
[espressoCustomMatchers]: http://blog.xebia.com/android-custom-matchers-in-espresso/
[findingUIViews]: http://www.adavis.info/2015/12/testing-tricks-2-finding-ui-views.html?utm_source=Android+Weekly&utm_campaign=9ed0cecaff-Android_Weekly_186&utm_medium=email&utm_term=0_4eb677ad19-9ed0cecaff-337845529
[toolbarMatcher]: http://blog.sqisland.com/2015/05/espresso-match-toolbar-title.html
[daggermock]: https://github.com/fabioCollini/DaggerMock

