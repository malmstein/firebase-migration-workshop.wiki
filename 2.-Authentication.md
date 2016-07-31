# Add Firebase Authentication

The 'migration-start' branch is using Twitter to handle authentication. We are going to extend that and provide authentication with Twitter via Firebase

twitter picture

## Import Firebase Auth Dependencies
 
You either use [Firebase UI Auth](https://github.com/firebase/FirebaseUI-Android) or handle the Twitter login [manually](https://firebase.google.com/docs/auth/android/twitter-login)

SuperHeroLoginPresenter
```java
   @Inject
    AnalyticsTracking analyticsTracking;

    private FirebaseAuth firebaseAuth;
    private FirebaseAuth.AuthStateListener authStateListener;

    @Inject
    public SuperHeroLoginPresenter() {
        this.firebaseAuth = FirebaseAuth.getInstance();
        authStateListener = new FirebaseAuth.AuthStateListener() {
            @Override
            public void onAuthStateChanged(@NonNull FirebaseAuth firebaseAuth) {
                FirebaseUser user = firebaseAuth.getCurrentUser();
                if (user != null) {
                    // User is signed in
                } else {
                    // User is signed out
                }
            }
        };
    }
```

The `View` needs to tell the `Presenter that the Twitter session needs to be handled. This is a good place to track successful / failed logins

```java
    public void handleTwitterSession(TwitterSession session) {
        AuthCredential credential = TwitterAuthProvider.getCredential(
                session.getAuthToken().token,
                session.getAuthToken().secret);

        firebaseAuth.signInWithCredential(credential)
                .addOnCompleteListener(new OnCompleteListener<AuthResult>() {
                    @Override
                    public void onComplete(@NonNull Task<AuthResult> task) {
                        if (task.isSuccessful()) {
                            analyticsTracking.trackEvent("login succesful");
                            getView().openSuperHeroesScreen();
                        } else {
                            analyticsTracking.trackEvent("login failure");
                            getView().showWrongCredentials();
                        }
                    }
                });
    }
```

As per Firebase documentation, don't forget to add the `AuthStateListener`

```java
    public void onStart() {
        firebaseAuth.addAuthStateListener(authStateListener);
    }
```

Start the application now and login with Twitter again
