# Screen check: family.plenty.calendar.debug

## Problems

- CRASH on the main screens (dark)
```
 AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:205)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: Caused by: java.lang.IllegalStateException: Cannot access database on the main thread since it may potentially lock the UI for a long period of time.
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at androidx.room.RoomDatabase.assertNotMainThread(RoomDatabase.android.kt:592)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at androidx.room.util.DBUtil__DBUtil_androidKt.performBlocking(DBUtil.android.kt:68)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at androidx.room.util.DBUtil.performBlocking(Unknown Source:1)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at org.fossify.calendar.interfaces.CalendarsDao_Impl.getCalendars(CalendarsDao_Impl.kt:78)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at org.fossify.calendar.helpers.EventsHelper.getCalendarsSync(EventsHelper.kt:62)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at family.plenty.calendar.HouseholdCalendars.sharedCount(HouseholdCalendars.kt:90)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at family.plenty.calendar.CalendarSettingsActivity.main$lambda$1(CalendarSettingsActivity.kt:130)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at family.plenty.calendar.CalendarSettingsActivity$$ExternalSyntheticLambda44.invoke(D8$$SyntheticClass:0)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at family.plenty.settings.PlentySettingsScreen.row(PlentySettingsScreen.kt:336)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at family.plenty.settings.PlentySettingsScreen.card(PlentySettingsScreen.kt:270)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at family.plenty.settings.PlentySettingsScreen.draw(PlentySettingsScreen.kt:104)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at family.plenty.settings.PlentySettingsScreen.onResume(PlentySettingsScreen.kt:82)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at family.plenty.calendar.CalendarSettingsActivity.onResume(CalendarSettingsActivity.kt:68)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at android.app.Instrumentation.callActivityOnResume(Instrumentation.java:1603)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at android.app.Activity.performResume(Activity.java:8743)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	at android.app.ActivityThread.performResumeActivity(ActivityThread.java:4952)
12-03 03:02:38.722  3241  3241 E AndroidRuntime: 	... 13 more

```

## light


![light: first open 1](shots/001-light-first-open-1.png)  
light: first open 1

![light: first open 2](shots/002-light-first-open-2.png)  
light: first open 2

![light: first open 3](shots/003-light-first-open-3.png)  
light: first open 3

![light: first open 4](shots/004-light-first-open-4.png)  
light: first open 4

![light: main screen](shots/005-light-main-screen.png)  
light: main screen

![light: settings](shots/006-light-settings.png)  
light: settings


## dark


![dark: first open 1](shots/007-dark-first-open-1.png)  
dark: first open 1

![dark: first open 2](shots/008-dark-first-open-2.png)  
dark: first open 2

![dark: first open 3](shots/009-dark-first-open-3.png)  
dark: first open 3

![dark: first open 4](shots/010-dark-first-open-4.png)  
dark: first open 4

![dark: main screen](shots/011-dark-main-screen.png)  
dark: main screen

![dark: settings](shots/012-dark-settings.png)  
dark: settings


## The icon on the home screen


![app drawer](shots/013-app-drawer.png)  
app drawer
