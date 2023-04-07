### Things to Search
- Multi Module
  * https://github.com/sahinkaradeniz/AnimeApp
  * https://github.com/skydoves/Pokedex
- CI/CD (Github Actions CI, Firebase CD)
- Unit Test/Integration Test etc.
- Foldable Screens and Tablet support
- Deeplinking and Notification Redirection

### TODO
- Caching https://www.youtube.com/watch?v=h9XKb4iGM-4&ab_channel=CodinginFlow
- Implement https://github.com/MrNtlu/Mobillium-Case/tree/master/app/src/main/java/com/example/mobilliumcase
- Dark Theme https://www.youtube.com/watch?v=94gvVpGsap8&ab_channel=AndroidKnowledge
  * https://github.com/MrNtlu/BiSU-Task/blob/main/app/src/main/java/com/mrntlu/bisu/MainActivityViewModel.kt
  * https://github.com/MrNtlu/BiSU-Task/tree/main/app/src/main/java/com/mrntlu/bisu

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