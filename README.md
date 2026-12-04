# Organized
A fully offline and customizable daily life organization assistant with  daily schedule, notes, shopping lists, calendar, and daily agendas
Organized

Developed by Maclean Of Duart Enterprises

Organized is an open-source, offline-first Android application designed for personal organization, time management, productivity and digital discipline. It combines daily schedules, alarms, calendars, notes, shopping lists, world clocks and Focus Mode into one fully customizable application.

🏠 Home

- Live date and clock synchronized with the device's system time.
- Automatic display of today's calendar events and planned notes.
- Optional read-only daily schedule displaying the selected main schedule.
- Individually pinned notes, calendar events and shopping lists.
- Customizable page shortcuts with editable names, emojis and ordering.
- Custom background photographs and colors.
- Quick navigation through the Tabs menu.

⏰ Daily Schedule and Alarms

- Create and manage multiple independent schedule profiles.
- Designate one profile as the main schedule for automatic alarms.
- Create recurring tasks with customizable times, descriptions and weekdays.
- Compact, single-line task layout with alarm status indicators.
- Individually configurable alarm settings, including:
  - Enable or disable alarms.
  - Alarm duration from 1–600 seconds.
  - Custom alarm tones and vibration.
  - Advance alarms up to 24 hours before a task.
- Full-screen lock-screen alarm interface with dismissal and 5- or 10-minute snooze controls.
- Automatic rescheduling following device restarts and system time changes.
- Export daily or weekly schedules as single-page PDF documents, PNG images or TXT files.

📅 Calendar

- Day, week, two-week, month and year views.
- Select dates to display their events beneath the calendar without changing views.
- Dedicated Day View navigation.
- Individual, all-day and multi-day events.
- Configurable event dates, times, descriptions and completion status.
- Weekly, biweekly, monthly, quarterly, semiannual and annual recurrence.
- Support for imported ordinal weekday recurrence, such as the first or last Sunday of each month.
- Multiple independently configurable event reminders.
- Edit or delete individual occurrences or entire recurring series.
- ICS calendar import with duplicate detection and import summaries.
- Individual and bulk event export to ICS, PDF and TXT.
- Pin individual calendar events to Home.

🌍 World Clocks

- Integrated directly beneath the Calendar agenda.
- Add multiple clocks using the device's time-zone database.
- Search available cities and time zones.
- Customize clock names and display order.
- Display local times, dates and time-zone abbreviations.
- Automatic daylight-saving adjustments.
- Fully offline operation.

📝 Notes

- Readable, searchable note previews and dedicated full-page reading mode.
- Optional note titles and creation timestamps.
- Separate editing interface accessible through the pencil button.
- Text, multiple photographs and freehand drawings.
- Drawing tools with customizable ink colors, undo and clear controls.
- Individual background color customization.
- Independent pinning within Notes and on Home.
- Optional planned dates for displaying notes in the Home agenda.
- Optional individual expiration dates for automatic deletion.
- Long-press selection, multiple-note selection and Select All.
- Bulk pinning, unpinning, exporting and deletion.
- Import individual or multiple TXT files and ZIP archives containing TXT files.
- Unicode and supported legacy text encodings.
- Duplicate note detection.
- Individual and bulk TXT/PDF exports, including images in PDF documents.

🛒 Shopping Lists

- Create and manage multiple independent shopping lists.
- Customize list names, colors, currency labels and notes.
- Individually editable product information:
  - Product name.
  - Quantity or volume.
  - Measurement unit.
  - Store or supplier.
  - Unit price.
  - Additional notes.
- Automatic product and shopping-list cost calculations.
- Separate estimated and purchased totals.
- Purchase checkboxes that automatically move purchased items to the bottom.
- Unchecking products returns them to the top of the list.
- Product and list duplication, reordering and deletion.
- Reset purchased-item selections.
- Pin individual lists to Home.
- Export shopping lists to TXT and PDF.

🎯 Focus Mode

Accessible exclusively through Settings → Focus.

- Multiple independently customizable Focus profiles.
- Master switch for enabling or disabling application controls.
- Custom weekdays, fixed timeframes, all-day and overnight schedules.
- Task-linked scheduling between selected Daily Schedule tasks.
- Automatic adjustment when linked task times change.
- Accessibility-based blocking of selected applications.
- Individual application screen-time limits from 1–1,440 minutes.
- Notification quieting through local notification snoozing.
- Scheduled integration with compatible versions of Ubuntu Launcher to activate dumb-phone mode.
- Combined restrictions when multiple Focus profiles overlap.

Focus controls require appropriate Android permissions. Launcher integration requires compatible applications signed with the same certificate. Focus Mode is a voluntary productivity system rather than a tamper-resistant device-management solution.

🎨 Appearance and Customization

- Light, dark and automatic system themes.
- Ten independently customizable color palette settings.
- Separate background, header, panel, button and accent colors.
- Color wheels and original palette restoration.
- Sans-serif, serif and monospace font families.
- Adjustable text size from 12–30 sp.
- Bold and italic text options.
- Custom default opening page.
- JSON settings backup and import.

🌐 Language Support

Native Android localization with offline language selection:

- English
- Spanish — Español
- Russian — Русский
- Kazakh — Қазақша
- Ukrainian — Українська
- German — Deutsch
- Automatic system language

The localization system includes translated interface resources, grammatical plural forms and regional date and number formatting. Personal content remains in its original language.

🔒 Privacy and Permissions

Organized is designed to operate locally without external servers or unnecessary third-party services.

- No Internet permission.
- No advertising, analytics, telemetry or tracking SDKs.
- No automatic cloud backups.
- No runtime third-party libraries.
- Application-private local storage.
- Local document importing and exporting through Android's file picker.
- Optional accessibility, usage and notification access for Focus controls.
- No collection or external transmission of application usage history or notification contents.

Technical Information

Property| Specification
Application| Organized
Version| 1.1.2
Version code| 13
Package| "com.macleanofduartenterprises.com"
Minimum Android| Android 11 — API 30
Target Android| Android 16 — API 36
Programming language| Kotlin
Interface| Native Android
Gradle| 8.13
Android Gradle Plugin| 8.9.1
Kotlin version| 2.1.20
JDK| 17
License| AGPL-3.0-only

Building from Source

Install JDK 17 and Android SDK platform 36, then build using the included Gradle wrapper:

Debug build:

"./gradlew :app:assembleDebug"

Release build:

"./gradlew :app:assembleRelease"

Localization verification:

"./gradlew :app:verifyLocalization"

Release signing must be configured separately. Existing installations require the original signing certificate for compatible updates.

Operational Limitations

Alarm reliability and Focus enforcement depend on Android permissions, battery restrictions and device behavior. Complex unsupported ICS recurrence rules are reported during import. Recurring calendar events are subject to a five-year recurrence horizon. Settings backups do not constitute complete backups of personal records or Focus profiles.

License

Organized is free and open-source software licensed under the GNU Affero General Public License v3.0 (AGPL-3.0-only).

Users may study, modify and redistribute the source code in accordance with the license.

Copyright © 2026 Maclean Of Duart Enterprises.
