## Migrate from Mixpanel

Start by **injecting** the `MixpanelTracking` into the `Presenters` and track some events like Login, List clicked, etc...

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

Add an **interface** for the Analytics tracking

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

Create a **Firebase** project

Visit the [Firebase Console](https://console.firebase.google.com) and follow the instructions to create a new project. Import the Core dependencies

Create FirebaseAnalytics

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

**Inject** the new Firebase Analytics, for example:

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

Run the application and **enable the logs** before tracking events:

```bash
adb shell setprop log.tag.FA VERBOSE
adb shell setprop log.tag.FA-SVC VERBOSE
adb logcat -v time -s FA FA-SVC
```



