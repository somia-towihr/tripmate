# Accounts – Firebase setup

TripMate accounts use **Firebase Authentication** (email + password) and **Cloud Firestore** (profile, saved trips, favourites). Both are free on the Spark plan. No paid API.

## Data model
```
users/{uid}                 full_name, home_city, lang, consent_at
users/{uid}/trips/{tripId}  title, params, plan (JSON string), lang, created_at
users/{uid}/favs/{kind_ref} kind, ref, created_at
```

## Firestore security rules
Each signed-in user can read and write only their own data:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

## Config
The web config in `index.html` (`FB_CFG`) is public by design. Security comes from the rules above.
Consent: users tick a consent box when they create an account, and can delete their saved data from the account page.
