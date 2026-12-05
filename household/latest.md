# household: success

- commit: d058a78c537a8770940327c45957cb9bf916c1c7
- ref: main
- run: https://github.com/plentysoftware/plenty-calendar/actions/runs/47514555863
- time: 2026-12-05T11:49:17Z

## Errors
```
```
## End of the log
```
w: file:///home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-connect/android/plenty-apps/commons/src/main/kotlin/org/plentysoftware/settings/ColourDialog.kt:55:13 'lateinit' is unnecessary: definitely initialized in constructors.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-connect/android/plenty-apps/commons/src/main/kotlin/org/plentysoftware/settings/ColourDialog.kt:56:13 'lateinit' is unnecessary: definitely initialized in constructors.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-connect/android/plenty-apps/commons/src/main/kotlin/org/plentysoftware/settings/ColourDialog.kt:57:13 'lateinit' is unnecessary: definitely initialized in constructors.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-connect/android/plenty-apps/commons/src/main/kotlin/org/plentysoftware/settings/PlentySettingsScreen.kt:433:30 'var isChecked: Boolean' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-connect/android/plenty-apps/commons/src/main/kotlin/org/plentysoftware/ui/PlentyUi.kt:356:30 'var isChecked: Boolean' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-connect/android/plenty-apps/commons/src/main/kotlin/org/plentysoftware/welcome/PlentyWelcome.kt:155:16 'var statusBarColor: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-connect/android/plenty-apps/commons/src/main/kotlin/org/plentysoftware/welcome/PlentyWelcome.kt:156:16 'var navigationBarColor: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-connect/android/plenty-apps/commons/src/main/kotlin/org/plentysoftware/welcome/PlentyWelcome.kt:344:20 'fun announceForAccessibility(p0: CharSequence!): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-connect/android/plenty-apps/commons/src/main/kotlin/org/plentysoftware/welcome/PlentyWelcome.kt:366:32 'fun announceForAccessibility(p0: CharSequence!): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-connect/android/plenty-apps/commons/src/main/kotlin/org/plentysoftware/welcome/PlentyWelcome.kt:426:32 'fun announceForAccessibility(p0: CharSequence!): Unit' is deprecated. Deprecated in Java.

> Task :plenty-apps:commons:compileDebugJavaWithJavac
> Task :plenty-apps:commons:compressDebugJavaRes
> Task :plenty-apps:commons:bundleLibCompileToJarDebug
> Task :plenty-apps:commons:bundleLibRuntimeToDirDebug

> Task :app:compileFossDebugKotlin
w: file:///home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-connect/android/app/src/main/kotlin/org/plentysoftware/connect/app/SignInActivity.kt:35:50 Unnecessary non-null assertion (!!) on a non-null receiver of type 'String'.

> Task :app:compileFossDebugJavaWithJavac
> Task :app:compressFossDebugJavaRes
> Task :app:mergeFossDebugJavaResource
> Task :app:dexBuilderFossDebug
> Task :app:mergeProjectDexFossDebug
> Task :app:mergeLibDexFossDebug
> Task :app:packageFossDebug
> Task :app:createFossDebugApkListingFileRedirect
> Task :app:assembleFossDebug
gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run_3-1796470268333.json

[Incubating] Problems report is available at: file:///home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-connect/android/build/reports/problems/problems-report.html

Deprecated Gradle features were used in this build, making it incompatible with Gradle 10.

You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.

For more on this, please refer to https://docs.gradle.org/9.8.2/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.

BUILD SUCCESSFUL in 2m 23s
62 actionable tasks: 62 executed
Consider enabling configuration cache to speed up this build: https://docs.gradle.org/9.8.2/userguide/configuration_cache_enabling.html
/home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-apps/tools/screens.py:505: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  n = find(name, clickable_only=True) or n
/home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-apps/tools/screens.py:505: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  n = find(name, clickable_only=True) or n
/home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-apps/tools/screens.py:505: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  n = find(name, clickable_only=True) or n
/home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
/home/runner/work/plenty-calendar/plenty-calendar/.household/plenty-apps/tools/screens.py:349: DeprecationWarning: Testing an element's truth value will always return True in future versions.  Use specific 'len(elem)' or 'elem is not None' test instead.
  tap(find(name) or n)          # change it back
Screen: normal, 1080x2400

## Plenty Connect app first

- the Plenty Connect app joined the test household

## light

- light: main screen: opened 29 November
- light: main screen: opened 30 November
- light: tab Calendars: opened From your other phone (calendar) · your other phone. Yours, from another of your phones. Shown
- light: tab Month: opened Where it's kept: On your account. Tap to change
- Settings > Accounts and sync, Connected: opened a new screen or dialog
- Settings > Accounts and sync, Connected > Plenty Connect, Connected to The Testers: opened a new screen or dialog
- Settings > Accounts and sync, Connected > Show calendars from phone accounts: opened a new screen or dialog
- Settings > Accounts and sync, Connected > About Show calendars from phone accounts: opened a new screen or dialog
- Settings > Accounts and sync, Connected > Get DAVx⁵ (free on F-Droid): opened another app (com.android.chrome)
- Settings > Accounts and sync, Connected > Add an account: opened another app (com.android.settings)
- Settings > Calendars, 6 calendars: opened a new screen or dialog
- Settings > Calendars, 6 calendars > From your old phone (calendar). Synced: opened a new screen or dialog
- Settings > New events and lists: opened a new screen or dialog
- Settings > New events and lists > Calendar for new events, Last used one: opened a new screen or dialog
- Settings > New events and lists > Starts at, Next full hour: opened a new screen or dialog
- Settings > New events and lists > Lasts, 0 minutes: opened a new screen or dialog
- Settings > New events and lists > Dim ticked tasks: changed something on the page
- Settings > New events and lists > Show descriptions: changed something on the page
- Settings > New events and lists > Description instead of place: changed something on the page
- Settings > New events and lists > About Description instead of place: opened a new screen or dialog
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
- Settings > Widgets > Widget colours > 6 Sunday: **nothing happened**
- Settings > Widgets > Widget colours > Workout: **nothing happened**
- Settings > Widgets > Widget colours > Meeting with John: **nothing happened**
- Settings > Widgets > Widget colours > 7 Monday: **nothing happened**
- Settings > Widgets > Widget colours > Library: **nothing happened**
- Settings > Widgets > Widget colours > Lunch with Mary: **nothing happened**
- Settings > Widgets > Widget colours > Coffee time: **nothing happened**
- Settings > Widgets > Widget colours > OK: opened a new screen or dialog

## Scenarios (checked on the server)

- first install, after the Plenty Connect app: {"devices": [["Old Pixel", "dev_phbXY3at.", "removed", null], ["Work phone", "dev_vj4qrd-m.", "on", null], ["Google sdk_gphone64_x86_64", "dev_dlhqUkAE.", "on", null]], "records": {"calendars": {"dev_dlhqUkAE.": 2, "dev_vj4qrd-m.": 1}, "events": {"dev_dlhqUkAE.": 1, "dev_vj4qrd-m.": 1}}}
- uninstalled and installed again: {"devices": [["Old Pixel", "dev_phbXY3at.", "removed", null], ["Work phone", "dev_vj4qrd-m.", "on", null], ["Google sdk_gphone64_x86_64", "dev_dlhqUkAE.", "removed", "dev_bUoi3pg3yIXR"], ["Google sdk_gphone64_x86_64", "dev_bUoi3pg3.", "on", null]], "records": {"calendars": {"dev_bUoi3pg3.": 2, "dev_vj4qrd-m.": 1}, "events": {"dev_bUoi3pg3.": 1, "dev_vj4qrd-m.": 1}}}
8 problems
```
