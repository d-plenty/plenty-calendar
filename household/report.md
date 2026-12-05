# Household check: org.plentysoftware.calendar.debug

## Problems

None found.
Screen: normal, 1080x2400


## Plenty Connect app first


![Plenty Connect app: joined](shots/001-plenty-connect-app-joined.png)  
Plenty Connect app: joined

- the Plenty Connect app joined the test household


## light


![light: first open 1](shots/002-light-first-open-1.png)  
light: first open 1

![light: first open 2](shots/003-light-first-open-2.png)  
light: first open 2

![light: first open 3](shots/004-light-first-open-3.png)  
light: first open 3

![light: main screen](shots/005-light-main-screen.png)  
light: main screen

![light: main screen: 29 November](shots/006-light-main-screen-29-november.png)  
light: main screen: 29 November

- light: main screen: opened 29 November

![light: main screen: 29 November > Settings](shots/007-light-main-screen-29-november-settings.png)  
light: main screen: 29 November > Settings

![light: main screen: 29 November > November 29 (Sun) (changed)](shots/008-light-main-screen-29-november-november-29-sun-changed.png)  
light: main screen: 29 November > November 29 (Sun) (changed)

![light: main screen: 29 November > Go to next day (changed)](shots/009-light-main-screen-29-november-go-to-next-day-changed.png)  
light: main screen: 29 November > Go to next day (changed)

![light: main screen: 30 November](shots/010-light-main-screen-30-november.png)  
light: main screen: 30 November

- light: main screen: opened 30 November

![light: main screen: 30 November > Settings](shots/011-light-main-screen-30-november-settings.png)  
light: main screen: 30 November > Settings

![light: main screen: 30 November > November 30 (Mon) (changed)](shots/012-light-main-screen-30-november-november-30-mon-changed.png)  
light: main screen: 30 November > November 30 (Mon) (changed)

![light: main screen: 30 November > Go to next day (changed)](shots/013-light-main-screen-30-november-go-to-next-day-changed.png)  
light: main screen: 30 November > Go to next day (changed)

![light: tab Show a smaller month, with the day's events under it](shots/014-light-tab-show-a-smaller-month-with-the-day-s-events-under-i.png)  
light: tab Show a smaller month, with the day's events under it

![light: tab Calendars](shots/015-light-tab-calendars.png)  
light: tab Calendars

![light: tab Calendars: From your other phone (calendar) · your other phone. Yours, from another of your phones. Shown](shots/016-light-tab-calendars-from-your-other-phone-calendar-your-othe.png)  
light: tab Calendars: From your other phone (calendar) · your other phone. Yours, from another of your phones. Shown

- light: tab Calendars: opened From your other phone (calendar) · your other phone. Yours, from another of your phones. Shown

![light: tab Month](shots/017-light-tab-month.png)  
light: tab Month

![light: tab Month: Where it's kept: On your account. Tap to change](shots/018-light-tab-month-where-it-s-kept-on-your-account-tap-to-chang.png)  
light: tab Month: Where it's kept: On your account. Tap to change

- light: tab Month: opened Where it's kept: On your account. Tap to change

![light: tab Add](shots/019-light-tab-add.png)  
light: tab Add

![light: tab Today](shots/020-light-tab-today.png)  
light: tab Today

![light: tab Menu](shots/021-light-tab-menu.png)  
light: tab Menu

![light: settings](shots/022-light-settings.png)  
light: settings

![Settings > Plenty Connect, Connected](shots/023-settings-plenty-connect-connected.png)  
Settings > Plenty Connect, Connected

- Settings > Plenty Connect, Connected: opened a new screen or dialog

![Settings > Plenty Connect, Connected > Sync now](shots/024-settings-plenty-connect-connected-sync-now.png)  
Settings > Plenty Connect, Connected > Sync now

- Settings > Plenty Connect, Connected > Sync now: opened a new screen or dialog


## Scenarios (checked on the server)


- first install, after the Plenty Connect app: {"devices": [["Old Pixel", "dev_ARJ1Jnr3.", "removed", null], ["Work phone", "dev_XkHNMyCG.", "on", null], ["Google sdk_gphone64_x86_64", "dev_zLjMGe7P.", "on", null]], "records": {"calendars": {"dev_XkHNMyCG.": 1, "dev_zLjMGe7P.": 2}, "events": {"dev_XkHNMyCG.": 1, "dev_zLjMGe7P.": 1}}}

![reinstalled: first open 1](shots/025-reinstalled-first-open-1.png)  
reinstalled: first open 1

![reinstalled: first open 2](shots/026-reinstalled-first-open-2.png)  
reinstalled: first open 2

![reinstalled: first open 3](shots/027-reinstalled-first-open-3.png)  
reinstalled: first open 3

![reinstalled: after Use Plenty Connect](shots/028-reinstalled-after-use-plenty-connect.png)  
reinstalled: after Use Plenty Connect

- uninstalled and installed again: {"devices": [["Old Pixel", "dev_ARJ1Jnr3.", "removed", null], ["Work phone", "dev_XkHNMyCG.", "on", null], ["Google sdk_gphone64_x86_64", "dev_zLjMGe7P.", "removed", "dev_I_nWynRccgGq"], ["Google sdk_gphone64_x86_64", "dev_I_nWynRc.", "on", null]], "records": {"calendars": {"dev_I_nWynRc.": 2, "dev_XkHNMyCG.": 1}, "events": {"dev_I_nWynRc.": 1, "dev_XkHNMyCG.": 1}}}

![reinstalled: main screen](shots/029-reinstalled-main-screen.png)  
reinstalled: main screen

![Plenty Connect page](shots/030-plenty-connect-page.png)  
Plenty Connect page

![left Plenty Connect](shots/031-left-plenty-connect.png)  
left Plenty Connect

- left and joined again: {"devices": [["Old Pixel", "dev_ARJ1Jnr3.", "removed", null], ["Work phone", "dev_XkHNMyCG.", "on", null], ["Google sdk_gphone64_x86_64", "dev_zLjMGe7P.", "removed", "dev_I_nWynRccgGq"], ["Google sdk_gphone64_x86_64", "dev_I_nWynRc.", "on", null]], "records": {"calendars": {"dev_I_nWynRc.": 2, "dev_XkHNMyCG.": 1}, "events": {"dev_I_nWynRc.": 1, "dev_XkHNMyCG.": 1}}}
# The test household

- Declan (admin): the app on the emulator joins as him.
- Sam: shares a calendar (Sam's footy), a note (Holiday ideas) and a list (Camping gear) with Declan, can edit;
  keeps a diary note and a text to himself (Declan must not see them).
- The household: Family calendar (with Dinner at Nan's), School terms (a calendar link, from the server),
  Groceries list, a Wi-Fi note (view only), Aunty May (a family contact), a library card in Wallet.
- Declan's old phone (removed from the server): one of each thing for every app, "From your old phone (…)". They must come back.
- Declan's work phone (still on the server): one of each, "From your other phone (…)". They stay that phone's.
- Recordings (with their audio): one from the old phone, one from the work phone, and "Sam's voice memo" shared with Declan, view only.
- Recipes: a meal on the plan with each recipe. Warranty: a warranty. Plants: a home with a plant in it. Files: Declan's settings with two clouds, from the old phone.
- Talk: a contact, a call and a text from each phone (and the same for Contacts, Phone and Messages on their own).

## Server log
```
plenty-connect: not set up yet. Open the web page and use this setup code: TEST-HOUS-EHLD
Plenty Connect 0.16.0 on port 8787, data in /tmp/household-SmG9N1
```
