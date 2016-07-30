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

![MainActivityScreenhot][mainActivityScreenshot]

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
