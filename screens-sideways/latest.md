# screens-sideways: success

- commit: cf8cffd85fd8480c66483a8c8e8cf87eb6c78a27
- ref: main
- run: https://github.com/plentysoftware/plenty-calendar/actions/runs/47523257553
- time: 2026-12-05T13:26:51Z

## Errors
```
```
## End of the log
```
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/fragments/WeekFragment.kt:291:45 'fun getColor(p0: Int): Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/fragments/WeekFragment.kt:842:38 'fun startDrag(p0: ClipData!, p1: View.DragShadowBuilder!, p2: Any!, p3: Int): Boolean' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/fragments/WeekFragmentsHolder.kt:284:40 'fun getColor(p0: Int): Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/fragments/WeekFragmentsHolder.kt:295:13 'constructor(): Handler' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/fragments/WeekFragmentsHolder.kt:298:17 'constructor(): Handler' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/fragments/YearFragment.kt:102:45 'fun getColor(p0: Int): Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/helpers/Config.kt:323:74 'fun getColor(p0: Int): Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/helpers/EventsHelper.kt:571:39 'fun getColor(p0: Int): Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/helpers/IcsImporter.kt:547:36 'fun getColor(p0: Int): Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/helpers/MyWidgetDateProvider.kt:30:30 'fun notifyAppWidgetViewDataChanged(p0: Int, p1: Int): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/helpers/MyWidgetListProvider.kt:74:27 'fun setRemoteAdapter(p0: Int, p1: Intent!): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/helpers/MyWidgetListProvider.kt:84:34 'fun notifyAppWidgetViewDataChanged(p0: Int, p1: Int): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/helpers/MyWidgetListProvider.kt:145:27 'fun setRemoteAdapter(p0: Int, p1: Intent!): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/jobs/CalDAVUpdateListener.kt:22:28 'constructor(): Handler' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/models/Event.kt:204:55 Redundant call of conversion method.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/models/Event.kt:211:80 Redundant call of conversion method.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/services/MarkCompletedService.kt:12:30 'constructor(p0: String!): IntentService' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/services/MarkCompletedService.kt:12:30 'class IntentService : Service' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/services/SnoozeService.kt:10:23 'constructor(p0: String!): IntentService' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/services/SnoozeService.kt:10:23 'class IntentService : Service' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/app/src/main/kotlin/org/fossify/calendar/services/SnoozeService.kt:11:18 This declaration overrides a deprecated member but is not marked as deprecated itself. Add the '@Deprecated' annotation or suppress the diagnostic.

> Task :app:compileFossDebugJavaWithJavac
> Task :app:compressFossDebugJavaRes
> Task :app:mergeFossDebugJavaResource
> Task :app:dexBuilderFossDebug
> Task :app:mergeProjectDexFossDebug
> Task :app:packageFossDebug
> Task :app:createFossDebugApkListingFileRedirect
> Task :app:assembleFossDebug
gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run-1796476117588.json

[Incubating] Problems report is available at: file:///home/runner/work/plenty-calendar/plenty-calendar/build/reports/problems/problems-report.html

Deprecated Gradle features were used in this build, making it incompatible with Gradle 10.

You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.

For more on this, please refer to https://docs.gradle.org/9.8.2/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.

BUILD SUCCESSFUL in 2m 7s
66 actionable tasks: 66 executed
Consider enabling configuration cache to speed up this build: https://docs.gradle.org/9.8.2/userguide/configuration_cache_enabling.html
/home/runner/work/plenty-calendar/plenty-calendar/.screens/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calendar/plenty-calendar/.screens/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calendar/plenty-calendar/.screens/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calendar/plenty-calendar/.screens/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calendar/plenty-calendar/.screens/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calendar/plenty-calendar/.screens/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
Screen: sideways, 2400x1080

## light

- Settings > Plenty Connect, Not set up: opened a new screen or dialog
- Settings > Plenty Connect, Not set up > Scan the QR code: opened a new screen or dialog
- Settings > Plenty Connect, Not set up > About Scan the QR code: opened a new screen or dialog
- Settings > Plenty Connect, Not set up > Paste a join link: opened a new screen or dialog
- Settings > Phone accounts, Off: opened a new screen or dialog
- Settings > Phone accounts, Off > Show calendars from phone accounts: opened a new screen or dialog
- Settings > Phone accounts, Off > About Show calendars from phone accounts: opened a new screen or dialog
- Settings > Phone accounts, Off > Get DAVx⁵ (free on F-Droid): opened another app (com.android.chrome)
- Settings > Phone accounts, Off > Add an account: opened another app (com.android.settings)
- Settings > Calendars, 1 calendar: opened a new screen or dialog
- Settings > Calendars, 1 calendar > Phone accounts: opened a new screen or dialog
- Settings > Calendars, 1 calendar > How sharing works: opened a new screen or dialog
- Settings > Calendars, 1 calendar > Plenty Connect: opened a new screen or dialog
- Settings > Calendars, 1 calendar > Add a linked calendar: opened a new screen or dialog
- Settings > Calendars, 1 calendar > Local calendar. On this phone · not connected to a server: opened a new screen or dialog
- Settings > Calendars, 1 calendar > New calendar: opened a new screen or dialog
- Settings > New events and lists: opened a new screen or dialog
- Settings > New events and lists > Calendar for new events, Last used one: opened a new screen or dialog
- Settings > New events and lists > Starts at, Next full hour: opened a new screen or dialog
- Settings > New events and lists > Lasts, 0 minutes: opened a new screen or dialog
- Settings > Views: opened a new screen or dialog
- Settings > Views > Calendars: opened a new screen or dialog
- Settings > Views > Highlight weekends: changed something on the page
- Settings > Views > Start the day at, 7 AM: opened a new screen or dialog
- Settings > Views > Start the week with today: changed something on the page
- Settings > Views > Change how many days show: changed something on the page
- Settings > Views > About Change how many days show: opened a new screen or dialog
- Settings > Views > All-night events at the top: changed something on the page
- Settings > Views > About All-night events at the top: opened a new screen or dialog
- Settings > Views > Week numbers: changed something on the page
- Settings > Views > Grid lines: changed something on the page
- Settings > Widgets: opened a new screen or dialog
- Settings > Widgets > Widget colours: opened a new screen or dialog
- Settings > Widgets > About Widget colours: opened a new screen or dialog
- Settings > Widgets > The list widget opens, Daily view: opened a new screen or dialog

## dark (true black)

- Settings > Plenty Connect, Not set up: opened a new screen or dialog
- Settings > Phone accounts, Off: opened a new screen or dialog
- Settings > Calendars, 1 calendar: opened a new screen or dialog
- Settings > New events and lists: opened a new screen or dialog
- Settings > Views: opened a new screen or dialog
- Settings > Widgets: opened a new screen or dialog
- Settings > Make it yours: opened a new screen or dialog
- Settings > Accessibility: opened a new screen or dialog
- Settings > Language and region: opened a new screen or dialog
- Settings > Reminders: opened a new screen or dialog
- Settings > Notification settings: opened another app (com.android.settings)
- Settings > About Notification settings: opened a new screen or dialog
- Settings > Your data: opened a new screen or dialog
- Settings > Recycle bin: opened a new screen or dialog
- Settings > About Recycle bin: opened a new screen or dialog
- Settings > Privacy and security: opened a new screen or dialog
- Settings > Advanced: opened a new screen or dialog
- Settings > Help: opened another app (com.android.chrome)
- Settings > About: opened a new screen or dialog

## The icon on the home screen

0 problems
```
