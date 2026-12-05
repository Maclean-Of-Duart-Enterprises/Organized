Organized

Developed by Maclean Of Duart Enterprises

Organized is a free, open-source, offline-first Android application for personal organization, planning, time management, everyday calculations and digital focus. It combines daily schedules, alarms, a calendar, notes, shopping lists, world clocks, scientific calculations, device utilities and configurable home-screen widgets in one native Android interface.

Organized uses local storage and device capabilities instead of requiring an online account, cloud service or remote processing system. Its appearance, navigation, language, notifications and optional access controls can be customized independently.

1. Home and Daily Insights

- Live device date and clock, with independent visibility controls, optional seconds, full/short/numeric date formats and system, 12-hour or 24-hour time formats.
- Today's calendar events, including recurring and multi-day events, with times, description previews and completion status. Cancelled events are omitted from the Home agenda.
- Planned notes appear automatically on their individually assigned dates, independently of pinning or creation dates. Create a note already planned for today directly from Home.
- Optional read-only Daily Schedule panel: displays today's tasks from the main alarm profile in chronological order, including tasks whose alarms are disabled. Browsing another schedule does not change this panel.
- Compact pinned page shortcuts with customizable labels, emojis and ordering. Page pins are independent of pinned notes, calendar events and shopping lists.
- Pinned records provide quick access to important information. Protected notes display locked placeholders rather than private previews.
- Optional Daily Insights panel combines calendar events, main-schedule tasks and planned notes into a single daily plan. All-day events appear first, timed activities follow chronologically, and date-only notes appear last. Completed events are identified; cancelled events and expired or protected notes are excluded.
- Daily Insights is disabled by default and, when enabled, appears at the bottom of Home, below the entire Pinned section. Its switch is under Settings → Pages → Home. It is also available as an independent launcher widget.
- The date and agenda refresh in response to navigation, relevant local changes and device time changes. Custom Home background photographs and colors are supported.

2. Daily Schedule and Alarms

Create multiple independently named routine profiles, such as workdays, weekends or holidays. Profiles can be added, renamed, selected and deleted using the profile control beside Home. Exactly one profile is designated as the main alarm schedule; viewing or editing another profile does not activate its alarms.

Each task supports an editable title, description, time, repeating weekdays and independent alarm configuration:

- Enable or disable its alarm without deleting the task.
- Set an advance reminder from 0 to 1,440 minutes before the task.
- Select the default alarm tone, an installed tone or silent operation.
- Enable or disable vibration.
- Choose any whole-second ringing duration from 1 to 600 seconds; the default is 60 seconds.

The schedule uses compact single-line task rows with time, task information and 🔔/🔕 alarm indicators. The pencil opens editing controls. Daily date navigation and read-only Home schedule visibility are available without changing the main alarm profile.

Task alarms use Android AlarmManager and a foreground media-playback service during ringing. The full-screen alarm activity can wake the screen and display the task name, scheduled time, notes and current time over the lock screen without unlocking the device. Dismiss, Snooze 5 minutes, Snooze 10 minutes and queued-alarm management are supported. Simultaneous alarms are queued rather than mixed together. Future regular alarms are rescheduled after reboot, application replacement and relevant clock/time-zone changes.

Daily and weekly schedule exports are scoped to the viewed profile. PDF uses a single A4 portrait page; PNG uses a continuous image; TXT uses compact task lines. Visual exports use the configured colors and font, preserve task titles/details, and include weekdays in weekly exports. Dense schedules scale down to fit one PDF page; detailed alarm metadata is intentionally omitted from the compact layout.

3. Calendar and Event Management

Five calendar views are available: Day, Week, 2 weeks, Month and Year. Previous, Today and Next controls navigate the displayed period. Tapping a date in a grid selects its inline daily agenda without automatically changing the calendar view. The selected date's events appear below the calendar and Add event control, above World clocks. Go To Day View ➡️ explicitly opens the selected day; Back restores the previous grid. Tapping an event opens its management menu.

Event features:

- Timed, all-day and multi-day events with titles, start/end dates and times, descriptions and status (scheduled, completed or cancelled).
- Daily, weekly, biweekly, monthly, quarterly, semiannual and annual recurrence, including monthly/quarterly/semiannual ordinal-weekday recurrence such as the first or last Sunday.
- User-selected recurrence end dates within the five-year recurrence horizon. Missing fifth weekdays are skipped for ordinal rules.
- Multiple independently enabled reminders per event, with configurable reminder dates/times.
- Edit a single occurrence or an entire series; delete individual occurrences or entire series. Individually edited occurrences can be detached from a series, while excluded occurrences remain excluded.
- Individual event pinning to Home and individual or bulk export.

Calendar import and export

Import local ICS files using Android's document picker, review an import summary and confirm the merge. The importer handles supported VEVENT records, folded and escaped text, date-only events, UTC/local times and recognized time-zone IDs, descriptions, locations, URLs, durations, supported recurrence rules, EXDATE exclusions, individual recurrence overrides and supported absolute/relative VALARM reminders. Deterministic identifiers prevent duplicate imports from overwriting existing records.

Export events to ICS, PDF or TXT, individually, by selection, by displayed period or in bulk. ICS export writes discrete occurrences, preserving edited and excluded instances, with local floating event times and UTC alarm timestamps. Imports are one-time merges, not synchronization with an online calendar. ICS files are limited to 8 MB and 10,000 VEVENT records. Unsupported complex recurrence or time-zone rules are reported; RDATE, RANGE overrides and repeated VALARM repetitions are not fully supported.

Calendar preferences and insights

Settings → Pages → Calendar provides default calendar view (Month by default), time format, week-start day, week-number display, all-day/multi-day grouping, cancelled-event visibility, event emojis, default event duration (1–1,440 minutes; default 60), calendar notifications and an optional Calendar Insights panel.

Calendar Insights summarizes the displayed period: total, scheduled, completed, cancelled, all-day and recurring occurrences, plus enabled reminders. The independent Calendar Insights launcher widget summarizes the current month.

4. World Clocks

The World clocks section below the calendar supports multiple independently configured clocks. Search the device's local time-zone database, add a clock, customize its name, reorder, edit or delete it. Each clock displays its local date, time and zone abbreviation.

Daylight-saving changes, fractional-hour offsets and international date changes follow the device's time-zone database. No cities are preconfigured, and no location permission or Internet time service is needed. Clock accuracy depends on the device's system time and time-zone data.

5. Notes

Notes uses vertically arranged, searchable previews and a dedicated reading view. Tap a note to read it; use the pencil to edit. Titles are optional. New notes include creation timestamps; older notes without stored creation dates are not assigned fabricated dates.

- Compose text, attach multiple photographs and add freehand sketches with ink-color selection, undo and clear controls.
- Customize the background of each note or use the application's theme.
- Pin notes within the Notes list and/or to Home independently. Unpinning from one location does not alter the other.
- Assign an optional planned date for Home agenda and Daily Insights inclusion.
- Assign an optional expiration date. The note and its inline attachments are removed at the start of that date in device-local time; clear the date to retain the note indefinitely. Existing and new notes do not expire by default.
- Long-press to enter selection mode, tap additional notes to toggle selection, or use Select all at the top. Bulk actions include export, independent pinning/unpinning and confirmed deletion.
- Export individual or selected notes to TXT or PDF. PDF includes image attachments; TXT includes text and an attachment count.
- Protect the entire Notes page or individual notes with optional independent PINs (see Security).

TXT and ZIP import

Import single TXT files, multiple TXT files, multiple ZIP archives or mixed selections using the document picker. TXT files in ZIP subfolders are recognized; each becomes a separate editable note using the filename as its title. Text line breaks are retained (normalized to LF).

UTF-8, UTF-16 with BOM and selectable Windows-1251/Windows-1252 legacy decoding are supported. Exact title/body duplicates are skipped. Confirm the import summary before records are saved.

ZIP entries are read locally in memory, not extracted into device directories. Limits include 1 MiB per TXT file, 16 MiB per ZIP, 32 MiB input and expanded data per batch, 8 MiB accepted text, 500 notes/selected files and 2,000 ZIP entries. Encrypted ZIPs, nested ZIP archives and non-TXT members are not imported. Exported multi-note TXT documents are imported as one note rather than split by guessed boundaries.

6. Shopping Lists

Manage multiple independent lists with editable names, notes, currency labels, colors and Home pinning. Each product has a name, quantity or volume, custom unit, supplier/store, optional unit price, details and purchase status.

- Decimal arithmetic calculates item costs, estimated priced totals and purchased totals. Unpriced products are omitted from monetary totals; currency labels do not perform currency conversion.
- Check a product to move it to the end of the Purchased group; uncheck it to move it to the top of To purchase. Purchase status and ordering persist locally.
- Reorder products within their groups, duplicate or delete products, reorder or duplicate lists, reset all purchase checkboxes and delete lists with confirmation.
- Export lists in TXT or PDF, following the visible product order. Lists and individual-list products can also be displayed in launcher widgets.

7. Scientific Calculator and Conversion Tools

The Calculator page is accessible from Tabs and the calculator header shortcut. It opens the scientific keypad by default, with DEG/RAD selection, basic arithmetic, parentheses, percentage, powers, square roots, trigonometric functions, logarithms, π and e. Calculations use a local expression parser; percent is postfix division by 100.

Its dropdown provides ten entries:

- Calculator — scientific calculations.
- Unit Converter — length, mass, volume, temperature, area, speed, time, pressure, energy and digital data; metric, imperial and other included units.
- Percentage — percentage of a value, percentage ratio and percentage change.
- Tip Calculator — tip, bill total and cost per person.
- Number Base — integer conversion between bases 2–36.
- Date/Age — calendar date differences and age.
- Aspect Ratio — calculate proportional width or height.
- Loan/EMI — fixed-rate monthly payments, total repayment and interest; excludes fees.
- Formulas — rectangle, circle and triangle area, Pythagorean theorem, Ohm's law, speed and simple interest.
- Unit Circle — interactive angle, sine, cosine and tangent.

8. Tools and Device Utilities

The Tools page includes ten native utilities:

- Sound Meter — live relative microphone RMS level in dBFS, not calibrated sound-pressure level.
- Metal Detector — magnetic field strength in µT using the phone's magnetometer, not a dedicated metal detector.
- Flashlight — control an available device torch.
- Stopwatch — stopwatch with start, pause, reset and laps, plus countdown timer mode.
- Color Picker — live rear-camera preview with a central crosshair, averaged center sample and HEX/RGB/HSV readings. Hold or resume sampling, copy HEX, restart camera or switch to the manual color wheel with brightness adjustment.
- Morse Code — text-to-Morse and Morse-to-text conversion.
- Metronome — adjustable beats per minute and beats per bar.
- Pitch Tuner — microphone-based frequency, musical note and tuning deviation.
- Tone Generator — integer frequencies from 20–16,000 Hz with sine, square, triangle and sawtooth waveforms.
- Vibration Patterns — six selectable patterns.

Utilities operate locally using Android APIs. Microphone and camera access is requested when relevant tools are used. Samples are processed in memory; the microphone tools do not save recordings and camera color sampling does not save photos or videos.

Active sessions are cleaned up when leaving the utility or backgrounding the app. Hardware availability and device behavior determine functionality. Camera colors depend on lighting, exposure and white balance; Morse audio/light playback and individual tool favorites are not included. The stopwatch/timer is foreground-only.

9. Focus Mode

Settings → Focus contains optional, locally enforced digital focus controls. The master switch defaults to off. Create multiple named profiles with independent enabled states, weekdays, fixed time windows, all-day or overnight schedules, and selected restrictions.

- App blocking: optional accessibility access detects foreground app package names and returns to Home when a restricted application is opened.
- Screen-time limits: configure 1–1,440 minutes per app. Optional usage access estimates daily foreground usage since local midnight; enforcement applies during active Focus windows.
- Notification quieting: optional notification-listener access snoozes eligible posted notifications from selected apps. Calls, alarms, ongoing/non-clearable notifications and protected packages are exempt.
- Task-linked windows: choose a Daily Schedule profile and start/end tasks. Focus follows their scheduled times and compatible repeating weekdays, including overnight intervals. Editing task times adjusts the window. Missing tasks, identical times or incompatible weekdays make that linked rule inactive until corrected.
- Overlapping profiles: combine restrictions and apply the smallest relevant screen-time limit.
- Compatible Ubuntu Launcher integration: scheduled dumb-phone mode via a signature-protected local bridge. The launcher's manual mode remains independent, and scheduled mode expires automatically. Both apps must be signed with the same certificate and have compatible bridge implementations (introduced in Ubuntu Launcher 1.1.5).

Focus is a voluntary productivity aid, not device-owner management or tamper-resistant OS-level suspension. Notification snoozing occurs after delivery and may not prevent the initial sound. Android permissions, power restrictions, alternate launch routes and multi-window behavior can affect enforcement.

Organized does not store usage history or notification text or transmit Focus information externally.

10. Native Android Widgets

Settings → General → Widgets configures independent, resizable launcher widgets with a selectable section, row limit (1–20) and shopping-list target when applicable. There are 18 predefined content types:

Home

1. Clock and date.
2. Daily insights.
3. Home agenda.
4. Pinned records.
5. Pinned pages.

Daily Schedule

6. Today's main schedule.

Calendar

7. Calendar events.
8. Upcoming events.
9. Calendar insights.
10. World clocks.

Notes

11. Notes.
12. Pinned in Notes.
13. Planned notes.

Shopping Lists

14. Shopping lists.
15. Shopping list products.

Application shortcuts

16. Calculator.
17. Tools.
18. Settings.

Widget taps open the corresponding app page. Widgets use the configured palette and refresh following local saves, credential changes and supported system/provider updates.

Periodic refresh is requested every 30 minutes; actual timing depends on Android. A native clock widget uses TextClock; world-clock lists refresh periodically.

A compatible widget host is required, and in-app pinning depends on launcher support. Widgets are read-only, with predefined sections rather than arbitrary screen replicas. Calculator and Tools widgets are shortcuts, not embedded interactive calculators.

Configured app locks mask widget data; configured Notes or individual-note locks exclude protected notes even if unlocked inside Organized. Other selected widget content is intentionally shared with the launcher, so avoid placing sensitive records on a publicly visible home screen.

11. Security and Clickable Links

Settings → Security manages the optional whole-app PIN/password lock, manual Lock now, automatic inactivity locking and timeout. Settings → Pages → Notes manages the independent Notes-page PIN and individual-note PINs; individual locks are also available from note actions.

- PINs: 4–12 digits. Whole-app passwords: 6–128 characters.
- Credentials use separate salted PBKDF2-HMAC-SHA256 hashes with 210,000 iterations; no plaintext PIN/password storage.
- Five unsuccessful attempts impose a 60-second retry delay. Changing/removing a credential requires its current value. No forgotten-credential recovery is provided.
- Optional inactivity lock defaults to five minutes when configured and accepts 1–1,440 minutes. Cold launch requires authentication again; leaving protected Notes scopes clears their unlock grants.
- Locked note titles, previews and attachments are hidden; protected notes are excluded from content search, bulk selection and export until authorized. Android FLAG_SECURE protects application windows when locks are configured.
- Credentials are kept separately from ordinary settings backups. Importing appearance settings cannot disable locks. Alarms continue independently and may display task information on the lock screen.

These are in-app access controls, not encryption of stored records. Existing exports remain outside the lock system. Automatic locking can discard unsaved edits and pending import/export callbacks. Expiration is not forensic secure erasure and does not delete external copies.

Clickable contact information

Displayed record text recognizes web URLs, email addresses, phone numbers and explicit geo links locally.

Tapping opens an appropriate external browser, mail app, dialer or map handler. No automatic calling, messaging or network requests are performed by Organized.

Calendar grid previews remain date selectors; editable text remains editable and links are disabled during note multi-selection.

12. Settings, Appearance and Navigation

General

- Application theme (light/dark/system).
- Default opening page.
- Display.
- Widgets.
- Permission controls.
- JSON settings export/import.

General → Display

Ten independently editable palette roles:

1. Primary buttons.
2. Secondary buttons.
3. Highlight.
4. Warm accent.
5. Light theme background.
6. Dark theme background.
7. Light theme cards and panels.
8. Dark theme cards and panels.
9. Light theme header.
10. Dark theme header.

Additional appearance controls include color wheels, brightness controls and restoration of the original palette; custom Home image/color; sans-serif, serif or monospace fonts, 12–30 sp text size, bold and italic options.

Pages

Individual settings entries for Home, Daily Schedule, Notes, Calendar, Shopping lists, Calculator, Tools and Settings, including page-specific controls and shortcut pinning where applicable.

Additional settings sections

- Focus.
- Language.
- Security.
- License.

Navigation and dropdown menus

The 📋 Tabs menu provides page navigation and pinning. The shared anchored dropdown system uses the configured colors and fonts, opens beside its initiating control without dimming the whole screen, scrolls long lists, supports selection checkmarks and multi-select choices, and closes on outside taps, Back or locking.

Actual forms, credential prompts, date/time pickers, color wheels, import summaries and deletion confirmations remain dialogs.

Settings backup and restoration

Settings JSON backups include appearance, Home photo, shortcut labels/order/pins, language, world clocks and Home/calendar preferences.

They are not complete personal-data backups: notes, tasks, events, shopping lists, credentials, Focus profiles and widget instances are not included in ordinary settings exports.

13. Languages and Accessibility

Native Android resources support:

- English.
- Spanish (Español).
- Russian (Русский).
- Kazakh (Қазақша).
- Ukrainian (Українська).
- German (Deutsch).
- Automatic system-language selection.

Android 13+ uses LocaleManager; earlier supported releases use localized resource contexts. The six resource catalogs each contain 742 strings and five plural resources.

Date and numeric formatting use the selected locale where implemented; time display follows system or configured preferences. Mathematical notation and some utility number outputs remain invariant. User content is not translated.

Platform-managed screens, external apps, installed tone names and the license text may retain their own language. Resource parity does not establish perfect runtime coverage, translation quality or absence of visual clipping.

14. Privacy, Data Storage and Permissions

Organized has no declared INTERNET or ACCESS_NETWORK_STATE permission, no explicit third-party runtime dependency declarations, and no advertising, analytics or telemetry SDK identified in the supplied source.

Personal records and inline image attachments are stored in an app-private atomic JSON file; separate private preferences hold security, Focus and widget configuration. Automatic Android backup is disabled.

The source uses local Android/Kotlin APIs; external apps or document providers chosen by the user have their own privacy behavior.

Permissions and special access

Permissions and special access serve specific functions:

- Notifications for reminders and alarms.
- Exact alarms for scheduled delivery.
- Full-screen alarm intents for lock-screen controls.
- Boot restoration for regular alarms.
- Foreground alarm playback.
- Vibration and wake locks.
- Optional camera and microphone for tools.
- Optional usage/accessibility/notification-listener access for Focus.
- Signature-protected launcher communication.

No location permission is declared. Camera, microphone and flash hardware are optional. Android's document picker avoids broad storage permissions.

15. Technical Specifications and Building

Property| Configuration
Application| Organized
Version name| 1.1.6
Android versionCode| 17
Application ID / namespace| com.macleanofduartenterprises.com
Minimum Android| 11 (API 30)
Target and compile SDK| 36 (Android 16)
Programming language| Kotlin
Interface| Native Android views
Gradle| 8.13
Android Gradle Plugin| 8.9.1
Kotlin| 2.1.20
JDK/JVM target| 17
License| AGPL-3.0-only

Building from source

Install JDK 17 and Android SDK platform 36, extract the source and use the bundled Gradle wrapper:

Debug build:

"./gradlew :app:assembleDebug"

Release build:

"./gradlew :app:assembleRelease --no-daemon"

Localization verification:

"./gradlew :app:verifyLocalization"

The release must be signed separately. Preserve the existing signing certificate to install an update over an existing copy.

Build-time downloads may be required; the application itself does not require Internet access. AGP 8.9.1 may warn about compile SDK 36.

Source includes the Gradle wrapper, AGPL license, native resources, tests and verification scripts under tools/.

Release verification

The supplied APK's binary manifest confirms the version, package, SDK levels and permission configuration above. Its build metadata matches the stated toolchain.

APK SHA-256:

"b0a62f2fc2d2443fbe44cee827b02defdaddb336975163334287d46541e5af0a"

16. Operational Notes and Verification

Grant the relevant Android permissions for reliable alarm delivery and Focus controls.

On Android 14+, full-screen alarm access must be allowed; when unavailable, Android may present a notification instead. Exact-alarm denial, force-stop, power restrictions and shutdown can delay or prevent reminders or expiry.

Missed reminders while powered off are not replayed. Snoozes are not restored after reboot or force-stop; queued alarms can ring later than their scheduled times. The app does not bypass secure keyguard, DND or alarm volume.

Included tests and audits

The supplied source includes JVM tests for:

- Core data and recurrence logic.
- Note imports.
- Focus.
- Schedule exports.
- Utility mathematics.
- Camera color sampling.
- Credential checks.
- Dropdown geometry.

Additional source-level audits cover localization, alarm-window initialization and Home section ordering.

For this README, the localization, dropdown, alarm-window and Home ordering audits were rerun successfully, and the supplied APK's JAR signature verified.

This is not a fresh Android build, APK-to-source reproducibility proof, full Android signing-scheme verification or physical-device test. Hardware utilities, widget hosting, lock-screen behavior, security and translations should be verified on the intended device before relying on them.

License and Source Provenance

Organized is licensed under the GNU Affero General Public License version 3 (AGPL-3.0-only).

The full license is included in the source, APK assets and in-app License section. Users may study, modify and redistribute the software according to the license's terms.

The calendar logic was adapted from MODE Handyman 2.3.2; the Toolbox project was used as a functional/UI reference for the calculator and utility pages, without incorporating its source or framework dependencies.

Maclean Of Duart Enterprises
