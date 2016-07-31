# Run UI tests in Firebase

Until October 1st we can use virtual devices for free in Firebase Cloud Test Lab!

[Documentation](https://firebase.google.com/docs/test-lab/)

In order to run your UI tests look at the `androidTest` folder and choose the `SuperHeroesActivityTest`. 
Click on run tests and you'll see this dialog

![cloud_test_lab_1](https://github.com/malmstein/firebase-migration-workshop/blob/migration_finish/art/cloud_test_lab_1.png)

We are going to use virtual devices

![cloud_test_lab_2](https://github.com/malmstein/firebase-migration-workshop/blob/migration_finish/art/cloud_test_lab_2.png)

Select the ones you want

![cloud_test_lab_3](https://github.com/malmstein/firebase-migration-workshop/blob/migration_finish/art/cloud_test_lab_3.png)

And then run the tests!

![testing_started](https://github.com/malmstein/firebase-migration-workshop/blob/migration_finish/art/testing_started.png)

![testing_completed](https://github.com/malmstein/firebase-migration-workshop/blob/migration_finish/art/testing_completed.png)

## Take screenshots of your tests

You can take screenshots of your tests, download the [Screenshot library](https://github.com/malmstein/KataSuperHeroesAndroid/releases/tag/screenshot) and copy the .aar file to the `./aars` folder.

```groovy
allprojects {
   repositories {
       jcenter()
       flatDir {
           dirs '../aars'
       }
       maven { url "https://jitpack.io" }
   }
```

Remove espresso intents and add the new dependency

```groovy
// Cloud testing
androidTestCompile (name:'cloudtestingscreenshotter_lib', ext:'aar')
```

Add permission to the Manifest

```groovy
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.INTERNET"/>
```

Take some screenshots from your tests

```java
ScreenShotter.takeScreenshot("screenshot_name", getActivity());
```

View the results

![test_screenshot_cta](https://github.com/malmstein/firebase-migration-workshop/blob/migration_finish/art/test_screenshot_cta.png)

![test_screenshots](https://github.com/malmstein/firebase-migration-workshop/blob/migration_finish/art/test_screenshots.png)