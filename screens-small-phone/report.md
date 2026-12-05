# Screen check: org.plentysoftware.calendar.debug

## Problems

- Nothing happened after tapping **Settings > Your data > Export everything**
- CRASH after tapping **Settings > Privacy and security > App lock, Off**
```
ContextKt.isBiometricAuthSupported(Context.kt:205)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at org.fossify.commons.dialogs.SecurityDialog.<init>(SecurityDialog.kt:37)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at org.plentysoftware.settings.SharedPages.toggleAppLock(SharedPages.kt:605)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at org.plentysoftware.settings.SharedPages.privacyRows$lambda$1(SharedPages.kt:578)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at org.plentysoftware.settings.SharedPages$$ExternalSyntheticLambda99.invoke(D8$$SyntheticClass:0)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at org.plentysoftware.settings.PlentySettingsScreen.row$lambda$15(PlentySettingsScreen.kt:469)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at org.plentysoftware.settings.PlentySettingsScreen$$ExternalSyntheticLambda5.onClick(D8$$SyntheticClass:0)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at android.view.View.performClick(View.java:7659)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at android.view.View.performClickInternal(View.java:7636)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at android.view.View.-$$Nest$mperformClickInternal(Unknown Source:0)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at android.view.View$PerformClick.run(View.java:30156)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at android.os.Handler.handleCallback(Handler.java:958)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at android.os.Handler.dispatchMessage(Handler.java:99)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:205)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: Caused by: android.os.RemoteException: Remote stack trace:
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at android.app.ContextImpl.enforce(ContextImpl.java:2332)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at android.app.ContextImpl.enforceCallingOrSelfPermission(ContextImpl.java:2360)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at com.android.server.biometrics.AuthService.checkPermission(AuthService.java:782)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at com.android.server.biometrics.AuthService.-$$Nest$mcheckPermission(AuthService.java:0)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 	at com.android.server.biometrics.AuthService$AuthServiceImpl.canAuthenticate(AuthService.java:317)
12-05 12:48:50.031  4570  4570 E AndroidRuntime: 

```
Screen: small-phone, 720x1280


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

![light: tab Calendars](shots/006-light-tab-calendars.png)  
light: tab Calendars

![light: tab Month](shots/007-light-tab-month.png)  
light: tab Month

![light: tab Add](shots/008-light-tab-add.png)  
light: tab Add

![light: tab Today](shots/009-light-tab-today.png)  
light: tab Today

![light: tab Menu](shots/010-light-tab-menu.png)  
light: tab Menu

![light: settings](shots/011-light-settings.png)  
light: settings

![Settings > Plenty Connect, Not set up](shots/012-settings-plenty-connect-not-set-up.png)  
Settings > Plenty Connect, Not set up

- Settings > Plenty Connect, Not set up: opened a new screen or dialog

![Settings > Plenty Connect, Not set up > Scan the QR code](shots/013-settings-plenty-connect-not-set-up-scan-the-qr-code.png)  
Settings > Plenty Connect, Not set up > Scan the QR code

- Settings > Plenty Connect, Not set up > Scan the QR code: opened a new screen or dialog

![Settings > Plenty Connect, Not set up > About Scan the QR code](shots/014-settings-plenty-connect-not-set-up-about-scan-the-qr-code.png)  
Settings > Plenty Connect, Not set up > About Scan the QR code

- Settings > Plenty Connect, Not set up > About Scan the QR code: opened a new screen or dialog

![Settings > Plenty Connect, Not set up > Paste a join link](shots/015-settings-plenty-connect-not-set-up-paste-a-join-link.png)  
Settings > Plenty Connect, Not set up > Paste a join link

- Settings > Plenty Connect, Not set up > Paste a join link: opened a new screen or dialog

![Settings > Phone accounts, Off](shots/016-settings-phone-accounts-off.png)  
Settings > Phone accounts, Off

- Settings > Phone accounts, Off: opened a new screen or dialog

![Settings > Phone accounts, Off > Show calendars from phone accounts](shots/017-settings-phone-accounts-off-show-calendars-from-phone-accoun.png)  
Settings > Phone accounts, Off > Show calendars from phone accounts

- Settings > Phone accounts, Off > Show calendars from phone accounts: opened a new screen or dialog

![Settings > Phone accounts, Off > About Show calendars from phone accounts](shots/018-settings-phone-accounts-off-about-show-calendars-from-phone-.png)  
Settings > Phone accounts, Off > About Show calendars from phone accounts

- Settings > Phone accounts, Off > About Show calendars from phone accounts: opened a new screen or dialog

- Settings > Phone accounts, Off > Get DAVx⁵ (free on F-Droid): opened another app (com.android.chrome)

- Settings > Phone accounts, Off > Add an account: opened another app (com.android.settings)

![Settings > Calendars, 1 calendar](shots/019-settings-calendars-1-calendar.png)  
Settings > Calendars, 1 calendar

- Settings > Calendars, 1 calendar: opened a new screen or dialog

![Settings > Calendars, 1 calendar > Phone accounts](shots/020-settings-calendars-1-calendar-phone-accounts.png)  
Settings > Calendars, 1 calendar > Phone accounts

- Settings > Calendars, 1 calendar > Phone accounts: opened a new screen or dialog

![Settings > Calendars, 1 calendar > How sharing works](shots/021-settings-calendars-1-calendar-how-sharing-works.png)  
Settings > Calendars, 1 calendar > How sharing works

- Settings > Calendars, 1 calendar > How sharing works: opened a new screen or dialog

![Settings > Calendars, 1 calendar > Plenty Connect](shots/022-settings-calendars-1-calendar-plenty-connect.png)  
Settings > Calendars, 1 calendar > Plenty Connect

- Settings > Calendars, 1 calendar > Plenty Connect: opened a new screen or dialog

![Settings > Calendars, 1 calendar > Add a linked calendar](shots/023-settings-calendars-1-calendar-add-a-linked-calendar.png)  
Settings > Calendars, 1 calendar > Add a linked calendar

- Settings > Calendars, 1 calendar > Add a linked calendar: opened a new screen or dialog

![Settings > Calendars, 1 calendar > Local calendar. On this phone · not connected to a server](shots/024-settings-calendars-1-calendar-local-calendar-on-this-phone-n.png)  
Settings > Calendars, 1 calendar > Local calendar. On this phone · not connected to a server

- Settings > Calendars, 1 calendar > Local calendar. On this phone · not connected to a server: opened a new screen or dialog

![Settings > Calendars, 1 calendar > New calendar](shots/025-settings-calendars-1-calendar-new-calendar.png)  
Settings > Calendars, 1 calendar > New calendar

- Settings > Calendars, 1 calendar > New calendar: opened a new screen or dialog

![Settings > New events and lists](shots/026-settings-new-events-and-lists.png)  
Settings > New events and lists

- Settings > New events and lists: opened a new screen or dialog

![Settings > New events and lists > Calendar for new events, Last used one](shots/027-settings-new-events-and-lists-calendar-for-new-events-last-u.png)  
Settings > New events and lists > Calendar for new events, Last used one

- Settings > New events and lists > Calendar for new events, Last used one: opened a new screen or dialog

![Settings > New events and lists > Starts at, Next full hour](shots/028-settings-new-events-and-lists-starts-at-next-full-hour.png)  
Settings > New events and lists > Starts at, Next full hour

- Settings > New events and lists > Starts at, Next full hour: opened a new screen or dialog

![Settings > New events and lists > Lasts, 0 minutes](shots/029-settings-new-events-and-lists-lasts-0-minutes.png)  
Settings > New events and lists > Lasts, 0 minutes

- Settings > New events and lists > Lasts, 0 minutes: opened a new screen or dialog

![Settings > Views](shots/030-settings-views.png)  
Settings > Views

- Settings > Views: opened a new screen or dialog

![Settings > Views > Calendars](shots/031-settings-views-calendars.png)  
Settings > Views > Calendars

- Settings > Views > Calendars: opened a new screen or dialog

- Settings > Views > Highlight weekends: changed something on the page

![Settings > Views > Highlight weekends (changed)](shots/032-settings-views-highlight-weekends-changed.png)  
Settings > Views > Highlight weekends (changed)

- Settings > Views > Start the day at, 7 AM: opened another app (com.google.android.apps.nexuslauncher)

- Settings > Views > Start the week with today: changed something on the page

![Settings > Views > Start the week with today (changed)](shots/033-settings-views-start-the-week-with-today-changed.png)  
Settings > Views > Start the week with today (changed)

- Settings > Views > Change how many days show: changed something on the page

![Settings > Views > Change how many days show (changed)](shots/034-settings-views-change-how-many-days-show-changed.png)  
Settings > Views > Change how many days show (changed)

![Settings > Views > About Change how many days show](shots/035-settings-views-about-change-how-many-days-show.png)  
Settings > Views > About Change how many days show

- Settings > Views > About Change how many days show: opened a new screen or dialog

- Settings > Views > All-night events at the top: changed something on the page

![Settings > Views > All-night events at the top (changed)](shots/036-settings-views-all-night-events-at-the-top-changed.png)  
Settings > Views > All-night events at the top (changed)

![Settings > Views > About All-night events at the top](shots/037-settings-views-about-all-night-events-at-the-top.png)  
Settings > Views > About All-night events at the top

- Settings > Views > About All-night events at the top: opened a new screen or dialog

- Settings > Views > Week numbers: changed something on the page

![Settings > Views > Week numbers (changed)](shots/038-settings-views-week-numbers-changed.png)  
Settings > Views > Week numbers (changed)

- Settings > Views > Grid lines: changed something on the page

![Settings > Views > Grid lines (changed)](shots/039-settings-views-grid-lines-changed.png)  
Settings > Views > Grid lines (changed)

![Settings > Widgets](shots/040-settings-widgets.png)  
Settings > Widgets

- Settings > Widgets: opened a new screen or dialog

![Settings > Widgets > Widget colours](shots/041-settings-widgets-widget-colours.png)  
Settings > Widgets > Widget colours

- Settings > Widgets > Widget colours: opened a new screen or dialog

![Settings > Widgets > About Widget colours](shots/042-settings-widgets-about-widget-colours.png)  
Settings > Widgets > About Widget colours

- Settings > Widgets > About Widget colours: opened a new screen or dialog

![Settings > Widgets > The list widget opens, Daily view](shots/043-settings-widgets-the-list-widget-opens-daily-view.png)  
Settings > Widgets > The list widget opens, Daily view

- Settings > Widgets > The list widget opens, Daily view: opened a new screen or dialog

![Settings > Make it yours](shots/044-settings-make-it-yours.png)  
Settings > Make it yours

- Settings > Make it yours: opened a new screen or dialog

![Settings > Make it yours > Light or dark, Follow phone](shots/045-settings-make-it-yours-light-or-dark-follow-phone.png)  
Settings > Make it yours > Light or dark, Follow phone

- Settings > Make it yours > Light or dark, Follow phone: opened a new screen or dialog

![Settings > Make it yours > About Light or dark](shots/046-settings-make-it-yours-about-light-or-dark.png)  
Settings > Make it yours > About Light or dark

- Settings > Make it yours > About Light or dark: opened a new screen or dialog

![Settings > Make it yours > Style, Plenty](shots/047-settings-make-it-yours-style-plenty.png)  
Settings > Make it yours > Style, Plenty

- Settings > Make it yours > Style, Plenty: opened a new screen or dialog

![Settings > Make it yours > About Style](shots/048-settings-make-it-yours-about-style.png)  
Settings > Make it yours > About Style

- Settings > Make it yours > About Style: opened a new screen or dialog

- Settings > Make it yours > True black in dark mode: changed something on the page

![Settings > Make it yours > True black in dark mode (changed)](shots/049-settings-make-it-yours-true-black-in-dark-mode-changed.png)  
Settings > Make it yours > True black in dark mode (changed)

![Settings > Make it yours > About True black in dark mode](shots/050-settings-make-it-yours-about-true-black-in-dark-mode.png)  
Settings > Make it yours > About True black in dark mode

- Settings > Make it yours > About True black in dark mode: opened a new screen or dialog

![Settings > Make it yours > Home Assistant colour, Teal #18BCF2](shots/051-settings-make-it-yours-home-assistant-colour-teal-18bcf2.png)  
Settings > Make it yours > Home Assistant colour, Teal #18BCF2

- Settings > Make it yours > Home Assistant colour, Teal #18BCF2: opened a new screen or dialog

![Settings > Make it yours > About Home Assistant colour](shots/052-settings-make-it-yours-about-home-assistant-colour.png)  
Settings > Make it yours > About Home Assistant colour

- Settings > Make it yours > About Home Assistant colour: opened a new screen or dialog

- Settings > Make it yours > Use the Plenty Apps colours: changed something on the page

![Settings > Make it yours > Use the Plenty Apps colours (changed)](shots/053-settings-make-it-yours-use-the-plenty-apps-colours-changed.png)  
Settings > Make it yours > Use the Plenty Apps colours (changed)

![Settings > Make it yours > About Use the Plenty Apps colours](shots/054-settings-make-it-yours-about-use-the-plenty-apps-colours.png)  
Settings > Make it yours > About Use the Plenty Apps colours

- Settings > Make it yours > About Use the Plenty Apps colours: opened a new screen or dialog

![Settings > Make it yours > Accent colour, Red #FF6B5B](shots/055-settings-make-it-yours-accent-colour-red-ff6b5b.png)  
Settings > Make it yours > Accent colour, Red #FF6B5B

- Settings > Make it yours > Accent colour, Red #FF6B5B: opened a new screen or dialog

![Settings > Make it yours > About Accent colour](shots/056-settings-make-it-yours-about-accent-colour.png)  
Settings > Make it yours > About Accent colour

- Settings > Make it yours > About Accent colour: opened a new screen or dialog

![Settings > Make it yours > Theme colour, Blue #2E2A6B](shots/057-settings-make-it-yours-theme-colour-blue-2e2a6b.png)  
Settings > Make it yours > Theme colour, Blue #2E2A6B

- Settings > Make it yours > Theme colour, Blue #2E2A6B: opened a new screen or dialog

![Settings > Make it yours > About Theme colour](shots/058-settings-make-it-yours-about-theme-colour.png)  
Settings > Make it yours > About Theme colour

- Settings > Make it yours > About Theme colour: opened a new screen or dialog

![Settings > Make it yours > Corners, Round](shots/059-settings-make-it-yours-corners-round.png)  
Settings > Make it yours > Corners, Round

- Settings > Make it yours > Corners, Round: opened a new screen or dialog

![Settings > Make it yours > About Corners](shots/060-settings-make-it-yours-about-corners.png)  
Settings > Make it yours > About Corners

- Settings > Make it yours > About Corners: opened a new screen or dialog

![Settings > Make it yours > Spacing, Normal](shots/061-settings-make-it-yours-spacing-normal.png)  
Settings > Make it yours > Spacing, Normal

- Settings > Make it yours > Spacing, Normal: opened a new screen or dialog

![Settings > Make it yours > About Spacing](shots/062-settings-make-it-yours-about-spacing.png)  
Settings > Make it yours > About Spacing

- Settings > Make it yours > About Spacing: opened a new screen or dialog

![Settings > Make it yours > Names under the tabs, Always](shots/063-settings-make-it-yours-names-under-the-tabs-always.png)  
Settings > Make it yours > Names under the tabs, Always

- Settings > Make it yours > Names under the tabs, Always: opened a new screen or dialog

![Settings > Make it yours > About Names under the tabs](shots/064-settings-make-it-yours-about-names-under-the-tabs.png)  
Settings > Make it yours > About Names under the tabs

- Settings > Make it yours > About Names under the tabs: opened a new screen or dialog

![Settings > Accessibility](shots/065-settings-accessibility.png)  
Settings > Accessibility

- Settings > Accessibility: opened a new screen or dialog

- Settings > Accessibility > Bold text: changed something on the page

![Settings > Accessibility > Bold text (changed)](shots/066-settings-accessibility-bold-text-changed.png)  
Settings > Accessibility > Bold text (changed)

![Settings > Accessibility > About Bold text](shots/067-settings-accessibility-about-bold-text.png)  
Settings > Accessibility > About Bold text

- Settings > Accessibility > About Bold text: opened a new screen or dialog

- Settings > Accessibility > High contrast: changed something on the page

![Settings > Accessibility > High contrast (changed)](shots/068-settings-accessibility-high-contrast-changed.png)  
Settings > Accessibility > High contrast (changed)

![Settings > Accessibility > About High contrast](shots/069-settings-accessibility-about-high-contrast.png)  
Settings > Accessibility > About High contrast

- Settings > Accessibility > About High contrast: opened a new screen or dialog

- Settings > Accessibility > Easier reading spacing: changed something on the page

![Settings > Accessibility > Easier reading spacing (changed)](shots/070-settings-accessibility-easier-reading-spacing-changed.png)  
Settings > Accessibility > Easier reading spacing (changed)

![Settings > Accessibility > About Easier reading spacing](shots/071-settings-accessibility-about-easier-reading-spacing.png)  
Settings > Accessibility > About Easier reading spacing

- Settings > Accessibility > About Easier reading spacing: opened a new screen or dialog

- Settings > Accessibility > Show ticks on switches: changed something on the page

![Settings > Accessibility > Show ticks on switches (changed)](shots/072-settings-accessibility-show-ticks-on-switches-changed.png)  
Settings > Accessibility > Show ticks on switches (changed)

![Settings > Accessibility > About Show ticks on switches](shots/073-settings-accessibility-about-show-ticks-on-switches.png)  
Settings > Accessibility > About Show ticks on switches

- Settings > Accessibility > About Show ticks on switches: opened a new screen or dialog

- Settings > Accessibility > Bigger buttons: changed something on the page

![Settings > Accessibility > Bigger buttons (changed)](shots/074-settings-accessibility-bigger-buttons-changed.png)  
Settings > Accessibility > Bigger buttons (changed)

![Settings > Accessibility > About Bigger buttons](shots/075-settings-accessibility-about-bigger-buttons.png)  
Settings > Accessibility > About Bigger buttons

- Settings > Accessibility > About Bigger buttons: opened a new screen or dialog

- Settings > Accessibility > No swiping: changed something on the page

![Settings > Accessibility > No swiping (changed)](shots/076-settings-accessibility-no-swiping-changed.png)  
Settings > Accessibility > No swiping (changed)

![Settings > Accessibility > About No swiping](shots/077-settings-accessibility-about-no-swiping.png)  
Settings > Accessibility > About No swiping

- Settings > Accessibility > About No swiping: opened a new screen or dialog

- Settings > Accessibility > Less motion: changed something on the page

![Settings > Accessibility > Less motion (changed)](shots/078-settings-accessibility-less-motion-changed.png)  
Settings > Accessibility > Less motion (changed)

![Settings > Accessibility > About Less motion](shots/079-settings-accessibility-about-less-motion.png)  
Settings > Accessibility > About Less motion

- Settings > Accessibility > About Less motion: opened a new screen or dialog

- Settings > Accessibility > Messages stay longer: changed something on the page

![Settings > Accessibility > Messages stay longer (changed)](shots/080-settings-accessibility-messages-stay-longer-changed.png)  
Settings > Accessibility > Messages stay longer (changed)

![Settings > Accessibility > About Messages stay longer](shots/081-settings-accessibility-about-messages-stay-longer.png)  
Settings > Accessibility > About Messages stay longer

- Settings > Accessibility > About Messages stay longer: opened a new screen or dialog

- Settings > Accessibility > Phone's accessibility settings: opened another app (com.android.settings)

![Settings > Language and region](shots/082-settings-language-and-region.png)  
Settings > Language and region

- Settings > Language and region: opened a new screen or dialog

![Settings > Language and region > Language, English](shots/083-settings-language-and-region-language-english.png)  
Settings > Language and region > Language, English

- Settings > Language and region > Language, English: opened a new screen or dialog

![Settings > Language and region > About Language](shots/084-settings-language-and-region-about-language.png)  
Settings > Language and region > About Language

- Settings > Language and region > About Language: opened a new screen or dialog

![Settings > Language and region > Date format, As the phone: 12/05/2026](shots/085-settings-language-and-region-date-format-as-the-phone-12-05-.png)  
Settings > Language and region > Date format, As the phone: 12/05/2026

- Settings > Language and region > Date format, As the phone: 12/05/2026: opened a new screen or dialog

![Settings > Language and region > About Date format](shots/086-settings-language-and-region-about-date-format.png)  
Settings > Language and region > About Date format

- Settings > Language and region > About Date format: opened a new screen or dialog

![Settings > Language and region > Time format, As the phone: 12-hour](shots/087-settings-language-and-region-time-format-as-the-phone-12-hou.png)  
Settings > Language and region > Time format, As the phone: 12-hour

- Settings > Language and region > Time format, As the phone: 12-hour: opened a new screen or dialog

![Settings > Language and region > About Time format](shots/088-settings-language-and-region-about-time-format.png)  
Settings > Language and region > About Time format

- Settings > Language and region > About Time format: opened a new screen or dialog

![Settings > Language and region > First day of the week, As the phone: Sunday](shots/089-settings-language-and-region-first-day-of-the-week-as-the-ph.png)  
Settings > Language and region > First day of the week, As the phone: Sunday

- Settings > Language and region > First day of the week, As the phone: Sunday: opened a new screen or dialog

![Settings > Language and region > About First day of the week](shots/090-settings-language-and-region-about-first-day-of-the-week.png)  
Settings > Language and region > About First day of the week

- Settings > Language and region > About First day of the week: opened a new screen or dialog

![Settings > Reminders](shots/091-settings-reminders.png)  
Settings > Reminders

- Settings > Reminders: opened a new screen or dialog

- Settings > Reminders > Same as the last event: changed something on the page

![Settings > Reminders > Same as the last event (changed)](shots/092-settings-reminders-same-as-the-last-event-changed.png)  
Settings > Reminders > Same as the last event (changed)

![Settings > Reminders > About Same as the last event](shots/093-settings-reminders-about-same-as-the-last-event.png)  
Settings > Reminders > About Same as the last event

- Settings > Reminders > About Same as the last event: opened a new screen or dialog

- Settings > Reminders > Notification sound and style: opened another app (com.android.settings)

![Settings > Reminders > About Notification sound and style](shots/094-settings-reminders-about-notification-sound-and-style.png)  
Settings > Reminders > About Notification sound and style

- Settings > Reminders > About Notification sound and style: opened a new screen or dialog

![Settings > Reminders > Plays as, Notification](shots/095-settings-reminders-plays-as-notification.png)  
Settings > Reminders > Plays as, Notification

- Settings > Reminders > Plays as, Notification: opened a new screen or dialog

![Settings > Reminders > About Plays as](shots/096-settings-reminders-about-plays-as.png)  
Settings > Reminders > About Plays as

- Settings > Reminders > About Plays as: opened a new screen or dialog

- Settings > Reminders > Vibrate: changed something on the page

![Settings > Reminders > Vibrate (changed)](shots/097-settings-reminders-vibrate-changed.png)  
Settings > Reminders > Vibrate (changed)

- Settings > Reminders > Keep ringing: changed something on the page

![Settings > Reminders > Keep ringing (changed)](shots/098-settings-reminders-keep-ringing-changed.png)  
Settings > Reminders > Keep ringing (changed)

![Settings > Reminders > About Keep ringing](shots/099-settings-reminders-about-keep-ringing.png)  
Settings > Reminders > About Keep ringing

- Settings > Reminders > About Keep ringing: opened a new screen or dialog

- Settings > Reminders > Always snooze the same time: changed something on the page

![Settings > Reminders > Always snooze the same time (changed)](shots/100-settings-reminders-always-snooze-the-same-time-changed.png)  
Settings > Reminders > Always snooze the same time (changed)

![Settings > Reminders > About Always snooze the same time](shots/101-settings-reminders-about-always-snooze-the-same-time.png)  
Settings > Reminders > About Always snooze the same time

- Settings > Reminders > About Always snooze the same time: opened a new screen or dialog

![Settings > Reminders > Snooze for, 10 minutes](shots/102-settings-reminders-snooze-for-10-minutes.png)  
Settings > Reminders > Snooze for, 10 minutes

- Settings > Reminders > Snooze for, 10 minutes: opened a new screen or dialog

- Settings > Notification settings: opened another app (com.android.settings)

![Settings > About Notification settings](shots/103-settings-about-notification-settings.png)  
Settings > About Notification settings

- Settings > About Notification settings: opened a new screen or dialog

![Settings > Your data](shots/104-settings-your-data.png)  
Settings > Your data

- Settings > Your data: opened a new screen or dialog

- Settings > Your data > Export everything: **nothing happened**

![Settings > Your data > About Export everything](shots/105-settings-your-data-about-export-everything.png)  
Settings > Your data > About Export everything

- Settings > Your data > About Export everything: opened a new screen or dialog

![Settings > Your data > Export a selection](shots/106-settings-your-data-export-a-selection.png)  
Settings > Your data > Export a selection

- Settings > Your data > Export a selection: opened a new screen or dialog

- Settings > Your data > Import: opened another app (com.google.android.documentsui)

![Settings > Your data > About Import](shots/107-settings-your-data-about-import.png)  
Settings > Your data > About Import

- Settings > Your data > About Import: opened a new screen or dialog

![Settings > Your data > Move your data](shots/108-settings-your-data-move-your-data.png)  
Settings > Your data > Move your data

- Settings > Your data > Move your data: opened a new screen or dialog

![Settings > Your data > About Move your data](shots/109-settings-your-data-about-move-your-data.png)  
Settings > Your data > About Move your data

- Settings > Your data > About Move your data: opened a new screen or dialog

![Settings > Your data > Save events to a file](shots/110-settings-your-data-save-events-to-a-file.png)  
Settings > Your data > Save events to a file

- Settings > Your data > Save events to a file: opened a new screen or dialog

![Settings > Your data > About Save events to a file](shots/111-settings-your-data-about-save-events-to-a-file.png)  
Settings > Your data > About Save events to a file

- Settings > Your data > About Save events to a file: opened a new screen or dialog

- Settings > Your data > Bring in calendar files: opened another app (com.google.android.documentsui)

![Settings > Your data > About Bring in calendar files](shots/112-settings-your-data-about-bring-in-calendar-files.png)  
Settings > Your data > About Bring in calendar files

- Settings > Your data > About Bring in calendar files: opened a new screen or dialog

![Settings > Your data > Back up events automatically](shots/113-settings-your-data-back-up-events-automatically.png)  
Settings > Your data > Back up events automatically

- Settings > Your data > Back up events automatically: opened a new screen or dialog

![Settings > Your data > About Back up events automatically](shots/114-settings-your-data-about-back-up-events-automatically.png)  
Settings > Your data > About Back up events automatically

- Settings > Your data > About Back up events automatically: opened a new screen or dialog

![Settings > Recycle bin](shots/115-settings-recycle-bin.png)  
Settings > Recycle bin

- Settings > Recycle bin: opened a new screen or dialog

![Settings > About Recycle bin](shots/116-settings-about-recycle-bin.png)  
Settings > About Recycle bin

- Settings > About Recycle bin: opened a new screen or dialog

![Settings > Privacy and security](shots/117-settings-privacy-and-security.png)  
Settings > Privacy and security

- Settings > Privacy and security: opened a new screen or dialog

- Settings > Privacy and security > App lock, Off: **crashed**


## dark (true black)


![dark (true black): first open 1](shots/118-dark-true-black-first-open-1.png)  
dark (true black): first open 1

![dark (true black): first open 2](shots/119-dark-true-black-first-open-2.png)  
dark (true black): first open 2

![dark (true black): first open 3](shots/120-dark-true-black-first-open-3.png)  
dark (true black): first open 3

![dark (true black): first open 4](shots/121-dark-true-black-first-open-4.png)  
dark (true black): first open 4

![dark (true black): main screen](shots/122-dark-true-black-main-screen.png)  
dark (true black): main screen

![dark (true black): tab Calendars](shots/123-dark-true-black-tab-calendars.png)  
dark (true black): tab Calendars

![dark (true black): tab Month](shots/124-dark-true-black-tab-month.png)  
dark (true black): tab Month

![dark (true black): tab Add](shots/125-dark-true-black-tab-add.png)  
dark (true black): tab Add

![dark (true black): tab Today](shots/126-dark-true-black-tab-today.png)  
dark (true black): tab Today

![dark (true black): tab Menu](shots/127-dark-true-black-tab-menu.png)  
dark (true black): tab Menu

![dark (true black): settings](shots/128-dark-true-black-settings.png)  
dark (true black): settings

![Settings > Plenty Connect, Not set up](shots/129-settings-plenty-connect-not-set-up.png)  
Settings > Plenty Connect, Not set up

- Settings > Plenty Connect, Not set up: opened a new screen or dialog

![Settings > Phone accounts, Off](shots/130-settings-phone-accounts-off.png)  
Settings > Phone accounts, Off

- Settings > Phone accounts, Off: opened a new screen or dialog

![Settings > Calendars, 1 calendar](shots/131-settings-calendars-1-calendar.png)  
Settings > Calendars, 1 calendar

- Settings > Calendars, 1 calendar: opened a new screen or dialog

![Settings > New events and lists](shots/132-settings-new-events-and-lists.png)  
Settings > New events and lists

- Settings > New events and lists: opened a new screen or dialog

![Settings > Views](shots/133-settings-views.png)  
Settings > Views

- Settings > Views: opened a new screen or dialog

![Settings > Widgets](shots/134-settings-widgets.png)  
Settings > Widgets

- Settings > Widgets: opened a new screen or dialog

![Settings > Make it yours](shots/135-settings-make-it-yours.png)  
Settings > Make it yours

- Settings > Make it yours: opened a new screen or dialog

![Settings > Accessibility](shots/136-settings-accessibility.png)  
Settings > Accessibility

- Settings > Accessibility: opened a new screen or dialog

![Settings > Language and region](shots/137-settings-language-and-region.png)  
Settings > Language and region

- Settings > Language and region: opened a new screen or dialog

![Settings > Reminders](shots/138-settings-reminders.png)  
Settings > Reminders

- Settings > Reminders: opened a new screen or dialog

- Settings > Notification settings: opened another app (com.android.settings)

![Settings > About Notification settings](shots/139-settings-about-notification-settings.png)  
Settings > About Notification settings

- Settings > About Notification settings: opened a new screen or dialog

![Settings > Your data](shots/140-settings-your-data.png)  
Settings > Your data

- Settings > Your data: opened a new screen or dialog

![Settings > Recycle bin](shots/141-settings-recycle-bin.png)  
Settings > Recycle bin

- Settings > Recycle bin: opened a new screen or dialog

![Settings > About Recycle bin](shots/142-settings-about-recycle-bin.png)  
Settings > About Recycle bin

- Settings > About Recycle bin: opened a new screen or dialog

![Settings > Privacy and security](shots/143-settings-privacy-and-security.png)  
Settings > Privacy and security

- Settings > Privacy and security: opened a new screen or dialog

![Settings > Advanced](shots/144-settings-advanced.png)  
Settings > Advanced

- Settings > Advanced: opened a new screen or dialog

- Settings > Help: opened another app (com.android.chrome)

![Settings > About](shots/145-settings-about.png)  
Settings > About

- Settings > About: opened a new screen or dialog


## The icon on the home screen


![app drawer](shots/146-app-drawer.png)  
app drawer
