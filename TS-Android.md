### Things to Search
- Multi Module
  * https://github.com/sahinkaradeniz/AnimeApp
  * https://github.com/skydoves/Pokedex
  * https://developer.android.com/topic/modularization
- CI/CD (Github Actions CI, Firebase CD)
- Unit Test/Integration Test etc.
- Foldable Screens and Tablet support
- Deeplinking and Notification Redirection

### Things to read/watch
- https://youtu.be/tOejplwuw3M
- https://www.youtube.com/shorts/ZL8QZdo4bPY
- https://www.youtube.com/shorts/ZL8QZdo4bPY
- https://www.youtube.com/watch?v=ufq3LJ-5P6s&ab_channel=PhilippLackner
- https://www.youtube.com/watch?v=t8VTLxMsufU&t=196s&ab_channel=PhilippLackner
- https://www.youtube.com/watch?v=O7rPeWnCvhc&ab_channel=PhilippLackner
- https://www.youtube.com/watch?v=d3YfoIDS46E&ab_channel=PhilippLackner
- https://www.youtube.com/watch?v=4L3-DW-z7iI&ab_channel=CodinginFlow
- https://www.youtube.com/watch?v=OM4nA9Zykwk&ab_channel=CodingWithMitch
- https://www.youtube.com/watch?v=p7-AffMucBw&ab_channel=PhilippLackner
- https://www.youtube.com/watch?v=16SwTvzDO0A&ab_channel=AndroidDevelopers
- https://www.techyourchance.com/preliminary-over-modularization-of-android-projects/
- https://developer.android.com/topic/modularization
- https://github.com/bufferapp/android-clean-architecture-boilerplate?utm_content=buffer05daf&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

### Rules
- Documentation in code.
- Naming rule for String, layout, file, function etc.

---

**Design Architecture:** MVVM

**Language:** Kotlin

### Package Structure
```
├── model
│   ├── data
│   └── interfaces
├── adapters
├── service
│   ├── auth
│   └── main
├── di
├── repository
├── viewmodel
│   └── shared
├── utils
│   ├── Extensions.kt
│   ├── Utils.kt
│   ├── Constants.kt
│   └── Response.kt # Network Wrapper Class
└── ui
    ├── auth
    └── main
```

### Libraries
- savedStateHandle - Process Death Handling
- ViewBinding
- Onboarding library for introduction.
- Livedata, ViewModel, Coroutines and Flows.
- Okhttp - Interceptors and Authenticator. For JWT Login.
- Hilt - Dependency Injection
- Picasso or Glide - For image processing
- Retrofit, GSON - For API Requests
- Room - Caching
- DataStore - Local token, dark theme, authentication etc.
- Material 3/2 Depending on design needs.
- Shimmer - Loading effect.
- Lottie - Better animations.
- Leakcanary - Memory Leak detection.
- FCM - Firebase Cloud Messaging Notification.
- Firebase Crashlytics and Analytics
- RevenueCat or native in-app purchase.
- Jetpack Compose - For some UI implementations.
- Google Signin and/or Facebook Signin.
- Optional Libraries
    - CircleImageView, BlurImageView, Baseflow/PhotoView
    - zetbaitsu/Compressor.
    - ToggleButtonLayout
    - HideKeyboard
    - ShowcaseView
    - permissions-dispatcher/PermissionsDispatcher
    - FinestWebView-Android
    - fraggjkee/sms-confirmation-view, mukeshsolanki/android-otpview-pinview