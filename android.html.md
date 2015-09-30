# Android
## Tools
* [Android SDK/Studio](https://developer.android.com/sdk/index.html)
* [Android Reference](https://developer.android.com/reference/packages.html)
* [Android Guide](https://developer.android.com/guide/index.html)
* [Android Tutorial](https://developer.android.com/training/index.html)

## Android Application
### Components
* Activities ([Activity](https://developer.android.com/reference/android/app/Activity.html) subclass)

  The single screen with a user interface.

* Services ([Service](https://developer.android.com/reference/android/app/Service.html) subclass)

  The component that runs in background to perform long-running operations or to perform work for remote processes.

* Content providers ([ContentProvider](https://developer.android.com/reference/android/content/ContentProvider.html) subclass)

  Manages a shared set of app data, such as store the data in FS, SQLite database, on the web, or any other persistent storage location your app can access.

* Broadcast receivers ([BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver.html) subclass, delivered as an [Intent](https://developer.android.com/reference/android/content/Intent.html))

  The component that responds to system-wide broadcast announcements. 

## Android Studio
* manifests/AndroidManafest.xml:

  define Activity and Resource Access Permissions
* java/package/MainActivity:[Activity](https://developer.android.com/guide/components/activities.html):

  Main window, UI components and handlers. The resources are from res/* (layout/activity_main.xml: UI), and accessible via R.id*.

* [Timer](https://developer.android.com/reference/java/util/Timer.html) [schedule(TimerTask task)]  and [TimerTask](https://developer.android.com/reference/java/util/TimerTask.html) [run()/cancel()]
