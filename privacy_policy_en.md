# BMSViewer Privacy Policy

App: BMSViewer, listed on Google Play as "BMS Battery Monitor: LiFePO4" (package local.bmsviewer.app).

Developer: Alan Spohr Perius

Effective date: 2026-12-23

Contact: alan.perius.mv@gmail.com

BMSViewer is an Android app that connects over Bluetooth Low Energy (BLE) to the BMS (battery management system) of JK, LiTime, JBD and Daly batteries (read-only; LiTime, JBD and Daly are experimental), and reads Victron devices (experimental) from their Bluetooth advertisement, without connecting and without sending anything to the device; for this it needs the device's encryption key, obtained from VictronConnect. The app shows the data on screen. Optionally, you can turn on remote monitoring to send your readings, end-to-end encrypted, to another phone of yours or of someone you authorized (section 5). The app only sends read requests (for a JK BMS: device information and cell information; for a LiTime battery: one status request; for JBD and Daly BMSs: read requests only; for Victron devices: nothing is sent) and enables notifications. It never changes any BMS setting and never asks for Bluetooth pairing; if Android asks to pair, decline.

Optionally, you can also accept usage statistics (section 6). They are off by default, carry no name, MAC address or readings, and they are sent only after you accept. Separately, if the app finds no battery after two searches, it offers a form where you can tell us the brand of your battery and of its BMS and, optionally, the name of the app you use. Nothing in that form is sent unless you tap Send (section 5A). In versions with device identification, you can also send a report about a Bluetooth device the app did not recognize, only when you tap Send (section 5B).


## 1. Summary

- Remote monitoring and usage statistics are optional and off by default. The brand form is optional and sends something only when you tap Send. In versions with device identification, the Bluetooth device report is also optional (section 5B). Outside these optional features, the app does not send data to the developer's servers or to any third party. Your readings stay on your phone unless you export them or turn on remote monitoring. Reading your battery over Bluetooth works offline.
- If you turn remote monitoring on, your readings are sent end-to-end encrypted to the developer's server. The encryption keys exist only on your phone and on the phones you authorize, so the developer cannot read your readings.
- The app declares the INTERNET and ACCESS_NETWORK_STATE permissions only for remote monitoring, for the optional usage statistics and for the optional reports (sections 5A and 5B). They are not used for anything else.
- No crash-reporting SDK. The only measurement tool is the optional Google Analytics for Firebase usage statistics (section 6), which you can decline or turn off at any time.
- No account, sign-up or login. No purchases.
- Usage statistics, if you accept them, carry no name, no MAC or Bluetooth address and no battery readings, and use no advertising ID (section 6).

## 2. Data the app reads

When connected to your BMS (JK, LiTime, JBD or Daly) or when reading a Victron device, the app reads:

- Battery reading: state of charge (SOC), voltage, current, power and remaining capacity.
- Voltage of each cell and the difference between cells.
- Temperatures (several sensors). In the history, the app stores the maximum temperature.
- Diagnostics: permission and Bluetooth state, signal strength, firmware variant and a connection log with fixed texts. This screen is not saved on the device.
- Victron devices: the app reads the device's Bluetooth advertisement, without connecting and without sending anything to it. To decode the advertisement it uses the device's encryption key, which you get from VictronConnect and enter in the app.
- An opaque battery identifier, which may be the Bluetooth address of the BMS. It is used to recognize your saved battery and is never shown in the app.

The app does not use your location, contacts, photos, microphone, camera or advertising identifier. Only the optional usage statistics, if you accept them, carry the approximate region Google derives from the IP address (section 6). The time zone and the language region are read on the phone for the European rule (section 6); the app does not send them. If you accept the statistics, the Google SDK sends the phone's language by itself and may send the time zone (section 6). It creates a file only when you export history as CSV (section 5). If remote monitoring is on, the app also uses a random channel token and encryption keys (section 5).


## 3. Permissions and why

- Nearby devices, scan (BLUETOOTH_SCAN, Android 12+): find your BMS. Declared with "neverForLocation", so the scan is not used to infer your location.
- Nearby devices, connect (BLUETOOTH_CONNECT, Android 12+): connect to the BMS you choose.
- Bluetooth and Bluetooth admin (BLUETOOTH, BLUETOOTH_ADMIN), Android 11 and older only: older equivalents of the two above.
- Approximate and precise location (ACCESS_COARSE_LOCATION, ACCESS_FINE_LOCATION), Android 11 and older only: Android requires it to scan for Bluetooth devices on those versions. The app does not read or store your location.
- Foreground service (FOREGROUND_SERVICE, FOREGROUND_SERVICE_CONNECTED_DEVICE): keeps the Bluetooth connection to the BMS while the app is in the background, in two cases (and, if you turn on remote monitoring, it also keeps the app running so encrypted readings can be uploaded at the interval you chose). (1) By default ("Always connected" off): if a live reading is running when you leave the app, the connection is kept for a grace period of about 60 seconds, then the app closes the connection and the service stops. (2) With "Always connected" on: the connection is kept until you turn the setting off, tap Disconnect in the notification, or tap Stop in the app. When this phone starts sending, the app turns this setting on and locks it in Settings while it is sending. If you pause sending it stays on, but you can turn it off in Settings; when you stop and delete the sending, it goes back to what it was before.
- Notifications (POST_NOTIFICATIONS): used only for the notification of that foreground service. It shows the battery charge percentage and power, and can be visible on the lock screen. If you deny the notification permission, the connection is still kept, but without a visible notice. The app sends no other notifications; alerts appear only inside the app.
- Internet (INTERNET) and network state (ACCESS_NETWORK_STATE): used only if you turn on remote monitoring (to send and receive encrypted readings and to check whether the phone is online), if you accept the usage statistics (section 6), when you tap Send in the brand form (section 5A), or when you tap Send in the Bluetooth device report (section 5B). Not used otherwise. The app does not request the advertising ID permission (AD_ID).
- Wake lock (WAKE_LOCK): one partial wake lock, held for at most 75 seconds. It covers the 60-second background grace period, releasing the Bluetooth link and one reconnect cycle. It is held even when "Always connected" is off.

The app registers no link in Android: no link opens the app. It only opens the system settings page of the app, through the standard Android feature.


## 4. What is stored on your device

Everything the app keeps on the phone is stored in the app's private storage:

- Saved batteries (up to 10), each with an opaque identifier (which may be the Bluetooth address, never shown) and a nickname you choose; the pinned battery.
- Language, theme (auto, dark or light), alert thresholds and the "Always connected" setting.
- The last reading of each battery.
- Reading history per battery: SOC, voltage, current, power, cell difference, minimum and maximum cell voltage and maximum temperature. Kept per minute, then grouped into 15-minute intervals after 48 hours, for up to 30 days, capped at about 2.5 MB.
- The Victron encryption key: stored in Android's Keystore-backed secret store, on your phone only, and never sent anywhere.
- Saved Victron devices: nickname and capacity, stored on the phone.
- On the viewing phone: a local, already decrypted copy of the readings received in the last 7 days, so the last reading can be shown offline.
- If you use remote monitoring: its on/off setting, the list of authorized viewer phones, the random channel and viewer tokens, and the encryption keys. Android backup stays disabled, so these are not copied to the cloud.
- Your choice about the usage statistics (on, off or not chosen yet). While they are on, the Google Analytics SDK also keeps its own identifier of this installation (the app instance ID) in the app's private storage.
- The day on which you last sent the brand form, as a number of days, and nothing else: it is used only to keep the brand-form offer hidden for 30 days. What you type in the form is kept only in memory while the app is open and is dropped when you close the app or after a successful send.
- If you use the Bluetooth device report (section 5B): up to three day numbers (UTC) of your latest attempts to send a report, and nothing else. They are used only to limit this phone to 3 reports in 30 days. An attempt stays counted if the network or the server fails; it is not counted if the server rejects the report as invalid or because of a request limit. Older numbers are dropped at a later attempt.

Apart from the Victron key (in the Keystore), the app does not encrypt data at rest; it relies on Android's app-private storage. Automatic Android backup (cloud and device-to-device transfer) is disabled for the app.


## 5. Export, sharing and remote monitoring

- With remote monitoring off, no brand form sent and no device report sent, the developer's server receives no data. The device report is optional and is sent only when you tap Send (section 5B). With remote monitoring off and nothing sent, the developer sees only the optional usage statistics, in Google Analytics, if you accepted them (section 6).
- With remote monitoring on, the sending phone encrypts each reading on the phone before it is sent. Authorized viewer phones download and decrypt it. The keys are only on those phones; the developer cannot read the readings.
- What is sent, all end-to-end encrypted: charge, voltage, current and power; capacity, remaining charge and the time estimate; number of cells, the lowest and highest voltage and the difference; temperatures; BMS alarms and brand; for a bank, how many batteries it has, how many were read and the lowest charge. From this phone: whether it is plugged in, its charge and temperature, kind of internet, whether Bluetooth is reading the battery or was stopped, the upload interval, battery saving, whether notifications are allowed, last restart, the phone's restart count (an Android counter, used only to know whether the phone restarted; on its own it does not identify the device), time since it started, number of stored readings, app version and whether it is sending. And the name each authorized phone chooses. Not sent: GPS location, name, email, the battery's Bluetooth address, the battery password, the battery nickname and the Victron key.
- What the server stores: the encrypted readings; the channel and viewer tokens, stored only as hashes; and pairing and usage metadata (which viewer phones are linked to a channel, viewer entries, and the times, sequence numbers, key epoch and sizes of uploads). For remote monitoring, the server has no account, email address, name, device identifier, advertising identifier or location. For the brand form, see section 5A; for the Bluetooth device report, see section 5B.
- IP address: our database and our application logs keep no IP address; our hosting provider's (Railway, USA) network logs may. To limit abuse, the server uses only a short-lived, daily-salted hash of the IP address prefix, kept in memory for rate limiting. The brand form uses the same limiter. The Bluetooth device report also uses a temporary hash of the IP address prefix, only to limit report requests; it is not stored in the report (section 5B).
- The server is hosted on Railway, which processes data on the developer's behalf. Nothing on it is sold or used for advertising. The brand-form records are used only to decide which battery brands to support next. The device reports are used as described in section 5B. The optional usage statistics (section 6) do not go through this server; they go to Google.
- Pairing is only by a code you type, confirmed with a verification number on both phones. You choose who can view: only people you authorize. Removing a viewer revokes its access when the server confirms; if it does not confirm, the app tells you.
- On the History screen you can export a CSV file through the Android share sheet. This happens only when you tap export. The app creates a temporary file for sharing. The file contains UTC timestamps and the readings only, with no battery identifier, nickname or Bluetooth address.
- By itself, the app sends the CSV nowhere. You choose the destination app, and from then on that app's own privacy policy applies.
- The app does not sell data. Apart from the optional usage statistics sent to Google (section 6), it does not share data with third parties by itself.

## 5A. Optional brand form

If two searches in a row find no battery, the app shows a card that offers a form for the brand of your battery and of its BMS, so we learn which brands are missing. From app version 0.0.7.9, the form also has one optional field for the name of the app you use with this battery ("Which app do you use with this battery?"): free text, up to 40 characters, with the same rule as the brands. Sending is your choice: nothing leaves the phone unless you tap Send, and you can close the form with "Back".

What is sent when you tap Send: the two brands and the app name exactly as you typed them (free text, up to 40 characters each, and at least one of the three); the app version; the platform (Android or iOS); the app language; and, if a search finished in this session, a range for how many unknown Bluetooth devices were nearby ("0", "1 to 3", "4 to 10" or "11 or more"). The server also records the day, without a time of day. Not sent: names, MAC or Bluetooth addresses or any other identifier of a device you scanned, your name, e-mail, phone number, location, phone model, or any code that identifies your phone or this installation. Please do not type personal information in the form.

How it is stored: in the developer's database on Railway (USA), in a table of its own, over an encrypted connection. The record has no account, no installation code and no link to your readings, your usage statistics or remote monitoring. Our database and our application logs keep no IP address; our hosting provider's network logs may (section 5). The record carries no identifier, so a particular submission cannot be found by who sent it. Records are deleted automatically after about a year (365 days). If you typed something you regret, write to the contact e-mail with the exact text and the approximate day, and the developer will try to find it by that text and delete it.

What it is used for: to decide which battery and BMS brands to add. It is not sold, not shared with third parties, not used for advertising and not combined with other data.

Legal basis: your consent, given by tapping Send (LGPD art. 7, I; GDPR art. 6(1)(a)). If you do not send, nothing is collected.


## 5B. Optional Bluetooth device report

During a search, the app keeps advertisement data from nearby unrecognized devices in the phone’s memory for up to 10 minutes to build the list of devices available for identification. The app sends a report only if you select a device and tap **Send**. The app does not connect to the device during identification.

The server receives the fields shown in the report preview. Depending on the device and the identification result, they can include the report format and identification list versions, app version and platform, the battery brand, BMS brand or manufacturer app you enter, the partially hidden name and its length, service and manufacturer codes, the size and shape of advertised data, whether the device advertises that it accepts connections, rounded signal strength, and comparison results for known device families. The report also includes the identification result: whether the advertisement looks like a family the app reads, looks like a family the app does not read, or was not identified, together with the known families it partly or fully matched and which checks matched. The report sends the shape of manufacturer and service data instead of their original contents. If you leave out the name, the report can still contain the result of the comparison using the full name. The report does not include phone location, information about other nearby devices, or a phone or installation identifier.

The app tries to hide parts of the name and the Bluetooth address it can recognize. The masking may miss a personal name, vehicle plate, serial number or address written in another format. A 128-bit service code can be sent in full and may be unique to a device. iPhone does not expose the Bluetooth address for this scan. An advertised code on iPhone may match part of that address even with the allowlist. On Android the app may send a manufacturer code outside that list if its address check does not withhold it. A randomized Bluetooth address or one split into parts may limit detection. A serial or unit number in the name may remain. For some battery families, the comparison result itself can indicate which range a serial number falls in, even if you leave out the name. Families that can be recognized only by the Bluetooth address are not named in the result. On iPhone, the name and the service codes may also contain part of the address, and a manufacturer code that is not on the app's list of known codes is not sent. Review the preview before sending.

The report stores the day only; the hosting provider's access logs may keep the IP address and the time. They may also keep technical data of the request, such as the user agent, which can show the system version. The server temporarily uses an IP address prefix to limit report requests. This information is not stored in the report. Reports are kept separate from access logs. We do not use them to locate the phone.

We use the reports to compare advertisements submitted on different days and check the identification list across app versions. Reports are eligible for removal on the first cleanup after their UTC reporting day becomes more than 365 days old. A deleted record may remain in a provider backup until that backup expires. A report contains no account, email address or installation identifier. Names, other free-text fields and some codes can identify a device or contain personal data. We cannot confirm that a report belongs to you.


## 6. Optional usage statistics (Google Analytics for Firebase)

Usage statistics are optional and off by default. The app asks when you first open it, and also asks people who update from a version that did not have them. You can change your choice at any time in Settings > Usage statistics. Nothing is sent before you accept.


### What is sent, only after you accept

- Which screens and features you use, for example the screens you open, the result of a Bluetooth scan, exporting or erasing history, changing an alert, and changing the language, theme or "Always connected" setting. Each one is an event with fixed values from a closed list; there is no free text. Also fixed codes about the search: how many unknown Bluetooth devices were nearby (a range such as "1 to 3"), which try a search was, whether or not it found a battery ("first", "second", "third or later"), whether the Bluetooth prompt was accepted or declined, whether the brand form was shown, opened, closed or sent (never what you typed), and the result of a failed search (Bluetooth off, Location off, permission, other).
- The brand and family of the batteries you add, verify or remove (for example JK, LiTime, JBD, Daly, Victron); how many batteries you have saved, in ranges; whether you use a battery bank, how many batteries it has, its wiring type and whether brands are mixed; and whether you use remote monitoring (role, upload interval and the result of pairing, as fixed codes).
- Result and error codes from a fixed list (for example Bluetooth off, battery not found, key saved or not). Never an error message or any text produced by the phone or the battery.
- A few app settings and counts, as user properties with fixed values: battery brands, number of batteries and of alerts in ranges, whether you use a battery bank or Victron, remote monitoring role, "Always connected", language and theme.
- What Google Analytics for Firebase collects by itself: the app instance ID (a random code of this installation of the app on this phone), the Firebase installation ID, the app version, the phone model and Android version, the phone's language (with its region, for example pt-BR), the time zone, the approximate region that Google derives from the IP address of the connection, and automatic events such as first open, session start, engagement time, app or Android update, and app removal.

### What is never sent

Never sent: your name or email; the Bluetooth or MAC address of any battery or device; battery readings (charge, voltage, current, power, temperature, cell voltages) and the contents of exported CSV files; battery nicknames; passwords and keys, including the Victron key; remote monitoring codes, links, channel identifiers and server address; GPS location, contacts or phone number; and the Android advertising ID.


### How statistics are used

The statistics are used only to understand which features and battery brands are used, so the app can be improved. The advertising ID permission (AD_ID) was removed from the app, Google signals are off, ad personalization is off, collection of granular location and device data is off, and the property is not linked to Google Ads. There is no profiling for advertising.


### Who receives them, and legal basis

The data goes to Google Analytics for Firebase, a service of Google, which processes it on behalf of the developer. Google may process it in countries other than yours, including the United States. Because the data is linked to a random code of your installation, the developer treats it as personal data. The legal basis is your consent (LGPD, art. 7, I; GDPR, art. 6(1)(a)), which you can withdraw at any time without affecting what was done before.


### Turning it off

In Settings > Usage statistics, turn the switch off. The app then stops collecting at once and replaces the app instance ID with a new one. Turning it off does not erase what was already sent: that data stays in Google Analytics until the retention period below ends. After the code is replaced, the developer can no longer find the old data. If you want what was already sent deleted, use Request deletion (below) first.


### Retention

In Google Analytics, user-level and event-level data linked to the code is kept for 14 months, then deleted. Aggregated reports, with overall counts and without the code, may be kept longer.


### Asking for deletion and your rights

To ask for deletion of what was already sent, open Settings > Usage statistics > Request deletion. This works only while the statistics are on. It opens your email app with a ready message to the contact email below, with the code of this installation (the app instance ID); you send it yourself. With that code the developer can find and delete the data using the deletion tools of Google Analytics. Use it before turning the statistics off: once the code is replaced, that data can no longer be found, and it is deleted when the 14 months end.

Because the statistics carry no name or email, the developer cannot find them from your name or email address alone. You may also, under the LGPD (art. 18) and, where it applies, the GDPR, ask for confirmation, access, correction, deletion, portability or objection, and withdraw your consent, by writing to the contact email below; and you may complain to the data protection authority (in Brazil, the ANPD).


### Remote monitoring and the statistics

- Outside the European Economic Area (EEA), the United Kingdom and Switzerland: creating a new remote monitoring channel requires accepting the usage statistics. The app asks again each time you open the remote monitoring screen; declining blocks only new channels. A remote monitoring channel that already works is not stopped by an app update. If you turn the statistics off in Settings, remote monitoring stops on that phone (sending or viewing), with a notice, until you turn them on again. Turning them off does not delete the remote monitoring data on the server (section 7).
- Inside the EEA, the United Kingdom and Switzerland: remote monitoring does not require the usage statistics, and turning the statistics off does not affect remote monitoring. The app decides this on the phone itself, without sending anything: it treats the phone as European when its time zone is European, when its language region is one of those countries, or when it can read neither. So the European rule also applies in some neighbouring countries that use a European time zone.

## 7. Retention and deletion

- Usage statistics sent to Google: see section 6 (14 months for data linked to the code of the installation; how to ask for deletion).
- History is kept for at most 30 days and capped at about 2.5 MB.
- "Erase history of this battery" deletes only the history of that battery.
- The app removes a saved battery from the list only when its brand is not recognised (Remove button on the error screen). On the key screen of a Victron device, "Delete the key" deletes the key and the saved Victron device. To remove the other saved batteries, identifiers, nicknames, last readings and settings, clear the app data in Android settings or uninstall the app.
- Local data: you delete it as described above; the developer has no access to it.
- Remote data, encrypted readings: deleted from the server automatically after 7 days.
- Remote data, channel record and metadata (links between phones, viewer entries, upload times, sequence numbers, key epoch and sizes): kept until 180 days without receiving uploads, then deleted (7 days if the channel never received any upload and no viewer was authorized). Viewers unused for 180 days are also deleted. Expired pairings and pending viewers are deleted after 1 hour.
- "Stop and delete the server data" in the app deletes the server copy as follows: if the server accepts the request, it is deleted right away; with no network, the request stays pending and the app retries; if access is refused (the phone lost access), the app erases the data on the phone but cannot confirm it on the server, and the server copy expires by itself at the end of the retention period. Removing a viewer revokes its access when the server confirms; if it does not confirm, the app tells you. For remote monitoring, the server keeps no email, name or other identification of you, so the developer cannot find your data from an email address: delete from the app or wait for automatic expiry.
- No scheduled database backups and no point-in-time recovery are configured. The hosting provider (Railway) may make a backup, for example before a security update of the database, and may keep it for about 30 days. Data already deleted from the server, including encrypted readings, can still exist in such a backup until it expires.
- Brand-form records: deleted automatically after about a year (365 days). A record that was deleted can still exist in a backup made by the hosting provider until that backup expires (about 30 days, as checked on 2026-12-18).
- Bluetooth device reports: eligible for removal on the first cleanup after their UTC reporting day becomes more than 365 days old. A removed record may remain in a hosting-provider backup until that backup expires. The IP address prefix used to limit requests is not stored in the report (section 5B).
- A CSV you exported is a separate file outside the app; delete it yourself where you saved or sent it.

## 8. Children

The app is not directed at children and does not knowingly process children's data.


## 9. Changes

Changes to this policy will be published on this page with a new effective date. Effective date 2026-12-18: added the optional brand form (section 5A) and the search codes of section 6. Effective date 2026-11-27: added the optional usage statistics (Google Analytics for Firebase), section 6, and how they relate to remote monitoring. Effective date 2026-11-22: added optional remote monitoring and reading of Victron devices.

2026-12-21: described the optional Bluetooth device report (section 5B).

2026-12-22: made the introduction and sections 3, 4, 5 and 7 consistent with the optional Bluetooth device report, added details to section 5B and renamed a heading in section 6.

2026-12-23: added the optional app name field to the brand form (section 5A), from app version 0.0.7.9.


## 10. Contact

alan.perius.mv@gmail.com

---

