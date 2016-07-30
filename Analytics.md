## Migrate from Mixpanel

Start by injecting the `MixpanelTracking` into the `Presenters`

Track some events like Login, List clicked, etc...

```java
analyticsTracking.trackEvent("Login @username");
```

Add an interface for the Analytics tracking"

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

### Start by injecting the `MixpanelTracking` into the `Presenters`

    1. Start by injecting the `MixpanelTracking` into the `Presenters`
    2. Track some events like Login, List clicked, etc...
    3. Create Analytics interface
    4. Provide Analytics interface in MainModule
    5. Add Firebase Core Dependencies
    6. Create FirebaseAnalytics
    7. Replace MixPanel Analytics with FirebaseAnalytics
    8. Replace Mixpanel Analytics tracking with Analytics tracking in Presenters
    9. Run app
    10. Check logs


