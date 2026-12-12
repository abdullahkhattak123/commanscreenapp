# Common Screens Android Application

A Java and XML Android application demonstrating common mobile-app screens and navigation.

## Screens
1. Splash screen
2. Login screen
3. Registration screen
4. Forgot Password screen
5. Reset Password screen
6. Dashboard / Landing screen
7. Profile screen

## Features
- Input validation for name, email, and passwords.
- Explicit Android Intents for moving between activities.
- Local demonstration authentication using Android `SharedPreferences`.
- Password recovery and reset flow (simulated locally; no email or server is used).
- Dashboard quick-access grid built with `GridLayout`.
- Layout examples using `ConstraintLayout`, `LinearLayout`, `ScrollView`, and `GridLayout`.
- Day/night color resources.

## Run the project
1. Open this folder in Android Studio.
2. Allow Gradle Sync to finish.
3. Select **Build > Assemble Project** or **Build > Generate APKs**.
4. To test, run on an Android emulator or connect an Android phone with USB debugging enabled.
5. Register an account first, then log in using the same email and password.

## Demo authentication note
This is an academic front-end demonstration. Registration details are stored locally with `SharedPreferences`. Password recovery changes the locally stored password after the registered email is entered. It does not send a real recovery email and is not suitable for production authentication.

## Technology
- Java
- XML layouts
- Android SDK
- AndroidX ConstraintLayout
- Material 3 DayNight theme
