# Migrate from Mixpanel

The start implementation is using Mixpanel to track basic analytics. The aim of this part is to start abstracting the implementation of the project away from a tool, using Interfaces to provide access to the service. At the end of this step we will be able to change from Mixpanel to Firebase and viceversa with one single line of code change.

## Start by injecting the `MixpanelTracking` into the `Presenters` and track some events like Login, List clicked, etc...

```java
@Inject
MixpanelTracking tracking;

private void setupLogin() {
   loginButton.setCallback(new Callback<TwitterSession>() {
       @Override
       public void success(Result<TwitterSession> result) {
           tracking.trackEvent("login successful");
           SuperHeroesActivity.open(SuperHeroesLoginActivity.this);
       }

       @Override
       public void failure(TwitterException exception) {
           tracking.trackEvent("login failure");
           Snackbar.make(loginButton, exception.getLocalizedMessage(), Snackbar.LENGTH_LONG).show();
       }
   });
}
```

## Add an interface for the Analytics tracking

```java
public interface AnalyticsTracking {
   void trackEvent(String eventName);
}

@Provides
@Singleton
public AnalyticsTracking provideAnalytics(Context context) {
   return new MixpanelAnalytics(context);
}
```

## Create a Firebase project

Visit the [Firebase Console](https://console.firebase.google.com) and follow the instructions to create a new project. Import the Core dependencies

## Create FirebaseAnalytics

```java
public class FirebaseTracking implements AnalyticsTracking{

    private FirebaseAnalytics firebaseAnalytics;

    @Inject
    public FirebaseTracking(Context context) {
        this.firebaseAnalytics = FirebaseAnalytics.getInstance(context);
    }

    @Override
    public void trackEvent(String eventName) {
        firebaseAnalytics.logEvent(eventName, null);
    }

}
```

## Inject the new Firebase Analytics, for example:

```java
@Inject
AnalyticsTracking tracking;

private void setupLogin() {
   loginButton.setCallback(new Callback<TwitterSession>() {
       @Override
       public void success(Result<TwitterSession> result) {
           tracking.trackEvent("login successful");
           SuperHeroesActivity.open(SuperHeroesLoginActivity.this);
       }

       @Override
       public void failure(TwitterException exception) {
           tracking.trackEvent("login failure");
           Snackbar.make(loginButton, exception.getLocalizedMessage(), Snackbar.LENGTH_LONG).show();
       }
   });
}
```

## Run the application and enable the logs before tracking events:

```bash
adb shell setprop log.tag.FA VERBOSE
adb shell setprop log.tag.FA-SVC VERBOSE
adb logcat -v time -s FA FA-SVC
```



